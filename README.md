https://github.com/2https://github.com/0https://github.com/path.ishttps://github.com/0440from __future__ import annotations

import hashlib
import os
import shutil
import subprocess
from pathlib import Path

import pytest


def _git(cwd: Path, *args: str) -> str:
    proc = subprocess.run(
        ["git", *args],
        cwd=cwd,
        check=True,
        text=True,
        capture_output=True,
    )
    return proc.stdout.strip()


def _sha256_file(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def _find_script() -> Path:
    candidates = [
        Path(__file__).resolve().parent.parent / "scripts" / "relocate_repo.sh",
        Path(__file__).resolve().parent.parent / "relocate_repo.sh",
    ]
    for candidate in candidates:
        if candidate.is_file():
            return candidate
    pytest.skip("relocate_repo.sh not found in expected repo locations")


def _snapshot_repo_state(repo_dir: Path) -> dict[str, object]:
    refs = _git(repo_dir, "show-ref")
    head = _git(repo_dir, "rev-parse", "HEAD")
    rev_list = _git(repo_dir, "rev-list", "--all", "--objects")
    status = _git(repo_dir, "status", "--porcelain", "--ignored")
    files = {
        str(p.relative_to(repo_dir)): _sha256_file(p)
        for p in sorted(repo_dir.rglob("*"))
        if p.is_file() and ".git" not in p.parts
    }
    return {
        "refs": refs,
        "head": head,
        "rev_list": rev_list,
        "status": status,
        "files": files,
    }


@pytest.mark.skipif(shutil.which("git") is None, reason="git is required")
def test_relocate_repo_drops_path_verifies_bundles_and_preserves_source(
    tmp_path: Path,
) -> None:
    if subprocess.run(["git", "filter-repo", "--version"], capture_output=True).returncode != 0:
        pytest.skip("git-filter-repo is required")

    script_path = _find_script()
    source_repo = tmp_path / "source-repo"
    source_repo.mkdir()

    _git(source_repo, "init", "-b", "main")
    _git(source_repo, "config", "user.name", "Vault Test")
    _git(source_repo, "config", "user.email", "vault-test@example.invalid")

    # Commit 1: keep vault files and secret/dropped artifact
    (source_repo / "vault").mkdir()
    (source_repo / "vault" / "policy.yaml").write_text("mode: one-way-in\n", encoding="utf-8")
    (source_repo / "secrets").mkdir()
    (source_repo / "secrets" / "leaked.env").write_text("API_TOKEN=test-value\n", encoding="utf-8")
    _git(source_repo, "add", ".")
    _git(source_repo, "commit", "-m", "initial commit")

    # Commit 2: update both paths so the dropped path exists in history too
    (source_repo / "vault" / "ledger.jsonl").write_text('{"seq":1}\n', encoding="utf-8")
    (source_repo / "secrets" / "notes.txt").write_text("remove me\n", encoding="utf-8")
    _git(source_repo, "add", ".")
    _git(source_repo, "commit", "-m", "second commit")

    # Add an untracked local file to ensure the source working tree is untouched
    (source_repo / "local-scratch.txt").write_text("scratch\n", encoding="utf-8")

    before_state = _snapshot_repo_state(source_repo)

    work_dir = tmp_path / "relocate-work"
    env = os.environ.copy()
    env.setdefault("GIT_CONFIG_NOSYSTEM", "1")

    proc = subprocess.run(
        [
            "bash",
            str(script_path),
            str(source_repo),
            str(work_dir),
            "--drop-path",
            "secrets",
        ],
        env=env,
        text=True,
        capture_output=True,
    )
    assert proc.returncode == 0, f"relocate_repo.sh failed:\nSTDOUT:{proc.stdout}\nSTDERR:{proc.stderr}"

    # 1. Source repository must be completely untouched
    after_state = _snapshot_repo_state(source_repo)
    assert after_state == before_state

    # 2. Both bundles must exist and pass git bundle verify
    source_bundle = work_dir / "source-snapshot.bundle"
    relocated_bundle = work_dir / "relocated.bundle"
    relocated_repo = work_dir / "relocated.git"
    manifest_path = work_dir / "relocation.sha256"

    for bundle in (source_bundle, relocated_bundle):
        assert bundle.is_file(), f"Missing bundle: {bundle}"
        verify_proc = subprocess.run(
            ["git", "-C", str(relocated_repo), "bundle", "verify", str(bundle)],
            text=True,
            capture_output=True,
        )
        assert verify_proc.returncode == 0, (
            f"Bundle verify failed for {bundle}:\n{verify_proc.stdout}\n{verify_proc.stderr}"
        )

    # 3. Manifest checksums must match both bundles
    assert manifest_path.is_file()
    manifest_lines = [
        line.strip()
        for line in manifest_path.read_text(encoding="utf-8").splitlines()
        if line.strip()
    ]
    recorded = {}
    for line in manifest_lines:
        digest, file_path = line.split(maxsplit=1)
        recorded[Path(file_path).name] = digest

    assert recorded["source-snapshot.bundle"] == _sha256_file(source_bundle)
    assert recorded["relocated.bundle"] == _sha256_file(relocated_bundle)

    # 4. Dropped path must be absent from relocated repo history and checked-out bundle
    history_paths = _git(
        relocated_repo,
        "log",
        "--all",
        "--pretty=format:",
        "--name-only",
    )
    all_seen_paths = {p.strip() for p in history_paths.splitlines() if p.strip()}
    assert "vault/policy.yaml" in all_seen_paths
    assert "vault/ledger.jsonl" in all_seen_paths
    assert not any(p == "secrets" or p.startswith("secrets/") for p in all_seen_paths)

    checked_out = tmp_path / "checked-out"
    _git(tmp_path, "clone", str(relocated_bundle), str(checked_out))
    assert (checked_out / "vault" / "policy.yaml").is_file()
    assert (checked_out / "vault" / "ledger.jsonl").is_file()
    assert not (checked_out / "secrets").exists()
pytest -q tests/test_relocate_repo.py
#!/usr/bin/env bash
set -euo pipefail

usage() {
  cat <<'EOF'
Usage: relocate_repo.sh <source_url_or_path> <work_dir> [options]

Options:
  --keep-path <path>      Keep only this path (repeatable; uses --path)
  --drop-path <path>      Drop this path (repeatable; uses --path ... --invert-paths)
  --to-subdir <prefix>    Relocate kept tree under <prefix>/ (uses --to-subdirectory-filter)
  --push-remote <url>     Push rewritten branches/tags to a new remote (never the source)
  --dry-run               Verify bundle and filter, but skip pushing and final manifest write
  -h, --help              Show this help
EOF
}

if [[ $# -lt 2 ]]; then
  usage
  exit 2
fi

SOURCE_REPO="$1"
WORK_DIR="$2"
shift 2

KEEP_PATHS=()
DROP_PATHS=()
TO_SUBDIR=""
PUSH_REMOTE=""
DRY_RUN=0

while [[ $# -gt 0 ]]; do
  case "$1" in
    --keep-path)
      KEEP_PATHS+=("$2")
      shift 2
      ;;
    --drop-path)
      DROP_PATHS+=("$2")
      shift 2
      ;;
    --to-subdir)
      TO_SUBDIR="$2"
      shift 2
      ;;
    --push-remote)
      PUSH_REMOTE="$2"
      shift 2
      ;;
    --dry-run)
      DRY_RUN=1
      shift
      ;;
    -h|--help)
      usage
      exit 0
      ;;
    *)
      echo "Unknown option: $1" >&2
      usage
      exit 2
      ;;
  esac
done

if [[ ${#KEEP_PATHS[@]} -gt 0 && ${#DROP_PATHS[@]} -gt 0 ]]; then
  echo "Error: specify either --keep-path or --drop-path, not both." >&2
  exit 2
fi

command -v git >/dev/null 2>&1 || { echo "git is required" >&2; exit 1; }
git filter-repo --version >/dev/null 2>&1 || { echo "git-filter-repo is required" >&2; exit 1; }

if [[ -e "$WORK_DIR" ]]; then
  echo "Error: WORK_DIR already exists: $WORK_DIR" >&2
  exit 2
fi

STAGE_MIRROR="${WORK_DIR}/stage-mirror.git"
BUNDLE_PATH="${WORK_DIR}/source-snapshot.bundle"
RELOCATED_REPO="${WORK_DIR}/relocated.git"
MANIFEST_PATH="${WORK_DIR}/relocation.sha256"

mkdir -p "$WORK_DIR"

# 1. Read-only mirror clone of the original (never pushed to).
git clone --mirror --no-local "$SOURCE_REPO" "$STAGE_MIRROR"

# 2. Create and verify a Git bundle before any rewrite.
git -C "$STAGE_MIRROR" bundle create "$BUNDLE_PATH" --all
git -C "$STAGE_MIRROR" bundle verify "$BUNDLE_PATH"

# 3. Clone from the verified bundle into a bare relocation target.
git clone --mirror "$BUNDLE_PATH" "$RELOCATED_REPO"

# 4. Rewrite history inside the isolated clone (git-filter-repo removes remotes by default).
FILTER_ARGS=(--bare --force)
for p in "${KEEP_PATHS[@]}"; do
  FILTER_ARGS+=(--path "$p")
done
for p in "${DROP_PATHS[@]}"; do
  FILTER_ARGS+=(--path "$p" --invert-paths)
done
if [[ -n "$TO_SUBDIR" ]]; then
  FILTER_ARGS+=(--to-subdirectory-filter "$TO_SUBDIR")
fi

if [[ ${#FILTER_ARGS[@]} -gt 2 ]]; then
  git -C "$RELOCATED_REPO" filter-repo "${FILTER_ARGS[@]}"
else
  # Still normalize/repack through filter-repo so origin/refs are detached cleanly.
  git -C "$RELOCATED_REPO" filter-repo --bare --force
fi

# 5. Verify integrity of the rewritten repository and export a clean relocation bundle.
git -C "$RELOCATED_REPO" fsck --strict --no-dangling
REL_BUNDLE="${WORK_DIR}/relocated.bundle"
git -C "$RELOCATED_REPO" bundle create "$REL_BUNDLE" --all
git -C "$RELOCATED_REPO" bundle verify "$REL_BUNDLE"

if [[ "$DRY_RUN" -eq 0 ]]; then
  if command -v sha256sum >/dev/null 2>&1; then
    sha256sum "$BUNDLE_PATH" "$REL_BUNDLE" > "$MANIFEST_PATH"
  elif command -v shasum >/dev/null 2>&1; then
    shasum -a 256 "$BUNDLE_PATH" "$REL_BUNDLE" > "$MANIFEST_PATH"
  fi
  chmod 0440 "$MANIFEST_PATH" || true
fi

# 6. Optional push strictly to a new destination remote.
if [[ -n "$PUSH_REMOTE" && "$DRY_RUN" -eq 0 ]]; then
  if [[ "$PUSH_REMOTE" == "$SOURCE_REPO" ]]; then
    echo "Refusing to push rewritten history back to SOURCE_REPO." >&2
    exit 2
  fi
  git -C "$RELOCATED_REPO" remote add target "$PUSH_REMOTE"
  git -C "$RELOCATED_REPO" push --mirror target
fi

echo "Relocation complete: $RELOCATED_REPO"
echo "Verified bundle:   $REL_BUNDLE"
git clone --mirror https://github.com/<owner>/<repo>.git repo.git
cd repo.git
git bundle create ../repo-full.bundle --all
git bundle verify ../repo-full.bundle
#!/usr/bin/env bash
set -euo pipefail

usage() {
  cat <<'EOF'
Usage: relocate_repo.sh <source_url_or_path> <work_dir> [options]

Options:
  --keep-path <path>      Keep only this path (repeatable; uses --path)
  --drop-path <path>      Drop this path (repeatable; uses --path ... --invert-paths)
  --to-subdir <prefix>    Relocate kept tree under <prefix>/ (uses --to-subdirectory-filter)
  --push-remote <url>     Push rewritten branches/tags to a new remote (never the source)
  --dry-run               Verify bundle and filter, but skip pushing and final manifest write
  -h, --help              Show this help
EOF
}

if [[ $# -lt 2 ]]; then
  usage
  exit 2
fi

SOURCE_REPO="$1"
WORK_DIR="$2"
shift 2

KEEP_PATHS=()
DROP_PATHS=()
TO_SUBDIR=""
PUSH_REMOTE=""
DRY_RUN=0

while [[ $# -gt 0 ]]; do
  case "$1" in
    --keep-path)
      KEEP_PATHS+=("$2")
      shift 2
      ;;
    --drop-path)
      DROP_PATHS+=("$2")
      shift 2
      ;;
    --to-subdir)
      TO_SUBDIR="$2"
      shift 2
      ;;
    --push-remote)
      PUSH_REMOTE="$2"
      shift 2
      ;;
    --dry-run)
      DRY_RUN=1
      shift
      ;;
    -h|--help)
      usage
      exit 0
      ;;
    *)
      echo "Unknown option: $1" >&2
      usage
      exit 2
      ;;
  esac
done

if [[ ${#KEEP_PATHS[@]} -gt 0 && ${#DROP_PATHS[@]} -gt 0 ]]; then
  echo "Error: specify either --keep-path or --drop-path, not both." >&2
  exit 2
fi

command -v git >/dev/null 2>&1 || { echo "git is required" >&2; exit 1; }
git filter-repo --version >/dev/null 2>&1 || { echo "git-filter-repo is required" >&2; exit 1; }

if [[ -e "$WORK_DIR" ]]; then
  echo "Error: WORK_DIR already exists: $WORK_DIR" >&2
  exit 2
fi

STAGE_MIRROR="${WORK_DIR}/stage-mirror.git"
BUNDLE_PATH="${WORK_DIR}/source-snapshot.bundle"
RELOCATED_REPO="${WORK_DIR}/relocated.git"
MANIFEST_PATH="${WORK_DIR}/relocation.sha256"

mkdir -p "$WORK_DIR"

# 1. Read-only mirror clone of the original (never pushed to).
git clone --mirror --no-local "$SOURCE_REPO" "$STAGE_MIRROR"

# 2. Create and verify a Git bundle before any rewrite.
git -C "$STAGE_MIRROR" bundle create "$BUNDLE_PATH" --all
git -C "$STAGE_MIRROR" bundle verify "$BUNDLE_PATH"

# 3. Clone from the verified bundle into a bare relocation target.
git clone --mirror "$BUNDLE_PATH" "$RELOCATED_REPO"

# 4. Rewrite history inside the isolated clone (git-filter-repo removes remotes by default).
FILTER_ARGS=(--bare --force)
for p in "${KEEP_PATHS[@]}"; do
  FILTER_ARGS+=(--path "$p")
done
for p in "${DROP_PATHS[@]}"; do
  FILTER_ARGS+=(--path "$p" --invert-paths)
done
if [[ -n "$TO_SUBDIR" ]]; then
  FILTER_ARGS+=(--to-subdirectory-filter "$TO_SUBDIR")
fi

if [[ ${#FILTER_ARGS[@]} -gt 2 ]]; then
  git -C "$RELOCATED_REPO" filter-repo "${FILTER_ARGS[@]}"
else
  # Still normalize/repack through filter-repo so origin/refs are detached cleanly.
  git -C "$RELOCATED_REPO" filter-repo --bare --force
fi

# 5. Verify integrity of the rewritten repository and export a clean relocation bundle.
git -C "$RELOCATED_REPO" fsck --strict --no-dangling
REL_BUNDLE="${WORK_DIR}/relocated.bundle"
git -C "$RELOCATED_REPO" bundle create "$REL_BUNDLE" --all
git -C "$RELOCATED_REPO" bundle verify "$REL_BUNDLE"

if [[ "$DRY_RUN" -eq 0 ]]; then
  if command -v sha256sum >/dev/null 2>&1; then
    sha256sum "$BUNDLE_PATH" "$REL_BUNDLE" > "$MANIFEST_PATH"
  elif command -v shasum >/dev/null 2>&1; then
    shasum -a 256 "$BUNDLE_PATH" "$REL_BUNDLE" > "$MANIFEST_PATH"
  fi
  chmod 0440 "$MANIFEST_PATH" || true
fi

# 6. Optional push strictly to a new destination remote.
if [[ -n "$PUSH_REMOTE" && "$DRY_RUN" -eq 0 ]]; then
  if [[ "$PUSH_REMOTE" == "$SOURCE_REPO" ]]; then
    echo "Refusing to push rewritten history back to SOURCE_REPO." >&2
    exit 2
  fi
  git -C "$RELOCATED_REPO" remote add target "$PUSH_REMOTE"
  git -C "$RELOCATED_REPO" push --mirror target
fi

echo "Relocation complete: $RELOCATED_REPO"
echo "Verified bundle:   $REL_BUNDLE"
git clone --mirror https://github.com/<owner>/<repo>.git repo.git
cd repo.git
git bundle create ../repo-full.bundle --all
git bundle verify ../repo-full.bundle
#!/usr/bin/env bash
set -euo pipefail

usage() {
  cat <<'EOF'
Usage: relocate_repo.sh <source_url_or_path> <work_dir> [options]

Options:
  --keep-path <path>      Keep only this path (repeatable; uses --path)
  --drop-path <path>      Drop this path (repeatable; uses --path ... --invert-paths)
  --to-subdir <prefix>    Relocate kept tree under <prefix>/ (uses --to-subdirectory-filter)
  --push-remote <url>     Push rewritten branches/tags to a new remote (never the source)
  --dry-run               Verify bundle and filter, but skip pushing and final manifest write
  -h, --help              Show this help
EOF
}

if [[ $# -lt 2 ]]; then
  usage
  exit 2
fi

SOURCE_REPO="$1"
WORK_DIR="$2"
shift 2

KEEP_PATHS=()
DROP_PATHS=()
TO_SUBDIR=""
PUSH_REMOTE=""
DRY_RUN=0

while [[ $# -gt 0 ]]; do
  case "$1" in
    --keep-path)
      KEEP_PATHS+=("$2")
      shift 2
      ;;
    --drop-path)
      DROP_PATHS+=("$2")
      shift 2
      ;;
    --to-subdir)
      TO_SUBDIR="$2"
      shift 2
      ;;
    --push-remote)
      PUSH_REMOTE="$2"
      shift 2
      ;;
    --dry-run)
      DRY_RUN=1
      shift
      ;;
    -h|--help)
      usage
      exit 0
      ;;
    *)
      echo "Unknown option: $1" >&2
      usage
      exit 2
      ;;
  esac
done

if [[ ${#KEEP_PATHS[@]} -gt 0 && ${#DROP_PATHS[@]} -gt 0 ]]; then
  echo "Error: specify either --keep-path or --drop-path, not both." >&2
  exit 2
fi

command -v git >/dev/null 2>&1 || { echo "git is required" >&2; exit 1; }
git filter-repo --version >/dev/null 2>&1 || { echo "git-filter-repo is required" >&2; exit 1; }

if [[ -e "$WORK_DIR" ]]; then
  echo "Error: WORK_DIR already exists: $WORK_DIR" >&2
  exit 2
fi

STAGE_MIRROR="${WORK_DIR}/stage-mirror.git"
BUNDLE_PATH="${WORK_DIR}/source-snapshot.bundle"
RELOCATED_REPO="${WORK_DIR}/relocated.git"
MANIFEST_PATH="${WORK_DIR}/relocation.sha256"

mkdir -p "$WORK_DIR"

# 1. Read-only mirror clone of the original (never pushed to).
git clone --mirror --no-local "$SOURCE_REPO" "$STAGE_MIRROR"

# 2. Create and verify a Git bundle before any rewrite.
git -C "$STAGE_MIRROR" bundle create "$BUNDLE_PATH" --all
git -C "$STAGE_MIRROR" bundle verify "$BUNDLE_PATH"

# 3. Clone from the verified bundle into a bare relocation target.
git clone --mirror "$BUNDLE_PATH" "$RELOCATED_REPO"

# 4. Rewrite history inside the isolated clone (git-filter-repo removes remotes by default).
FILTER_ARGS=(--bare --force)
for p in "${KEEP_PATHS[@]}"; do
  FILTER_ARGS+=(--path "$p")
done
for p in "${DROP_PATHS[@]}"; do
  FILTER_ARGS+=(--path "$p" --invert-paths)
done
if [[ -n "$TO_SUBDIR" ]]; then
  FILTER_ARGS+=(--to-subdirectory-filter "$TO_SUBDIR")
fi

if [[ ${#FILTER_ARGS[@]} -gt 2 ]]; then
  git -C "$RELOCATED_REPO" filter-repo "${FILTER_ARGS[@]}"
else
  # Still normalize/repack through filter-repo so origin/refs are detached cleanly.
  git -C "$RELOCATED_REPO" filter-repo --bare --force
fi

# 5. Verify integrity of the rewritten repository and export a clean relocation bundle.
git -C "$RELOCATED_REPO" fsck --strict --no-dangling
REL_BUNDLE="${WORK_DIR}/relocated.bundle"
git -C "$RELOCATED_REPO" bundle create "$REL_BUNDLE" --all
git -C "$RELOCATED_REPO" bundle verify "$REL_BUNDLE"

if [[ "$DRY_RUN" -eq 0 ]]; then
  if command -v sha256sum >/dev/null 2>&1; then
    sha256sum "$BUNDLE_PATH" "$REL_BUNDLE" > "$MANIFEST_PATH"
  elif command -v shasum >/dev/null 2>&1; then
    shasum -a 256 "$BUNDLE_PATH" "$REL_BUNDLE" > "$MANIFEST_PATH"
  fi
  chmod 0440 "$MANIFEST_PATH" || true
fi

# 6. Optional push strictly to a new destination remote.
if [[ -n "$PUSH_REMOTE" && "$DRY_RUN" -eq 0 ]]; then
  if [[ "$PUSH_REMOTE" == "$SOURCE_REPO" ]]; then
    echo "Refusing to push rewritten history back to SOURCE_REPO." >&2
    exit 2
  fi
  git -C "$RELOCATED_REPO" remote add target "$PUSH_REMOTE"
  git -C "$RELOCATED_REPO" push --mirror target
fi

echo "Relocation complete: $RELOCATED_REPO"
echo "Verified bundle:   $REL_BUNDLE"
#!/usr/bin/env bash
set -euo pipefail

usage() {
  cat <<'EOF'
Usage: relocate_repo.sh <source_url_or_path> <work_dir> [options]

Options:
  --keep-path <path>      Keep only this path (repeatable; uses --path)
  --drop-path <path>      Drop this path (repeatable; uses --path ... --invert-paths)
  --to-subdir <prefix>    Relocate kept tree under <prefix>/ (uses --to-subdirectory-filter)
  --push-remote <url>     Push rewritten branches/tags to a new remote (never the source)
  --dry-run               Verify bundle and filter, but skip pushing and final manifest write
  -h, --help              Show this help
EOF
}

if [[ $# -lt 2 ]]; then
  usage
  exit 2
fi

SOURCE_REPO="$1"
WORK_DIR="$2"
shift 2

KEEP_PATHS=()
DROP_PATHS=()
TO_SUBDIR=""
PUSH_REMOTE=""
DRY_RUN=0

while [[ $# -gt 0 ]]; do
  case "$1" in
    --keep-path)
      KEEP_PATHS+=("$2")
      shift 2
      ;;
    --drop-path)
      DROP_PATHS+=("$2")
      shift 2
      ;;
    --to-subdir)
      TO_SUBDIR="$2"
      shift 2
      ;;
    --push-remote)
      PUSH_REMOTE="$2"
      shift 2
      ;;
    --dry-run)
      DRY_RUN=1
      shift
      ;;
    -h|--help)
      usage
      exit 0
      ;;
    *)
      echo "Unknown option: $1" >&2
      usage
      exit 2
      ;;
  esac
done

if [[ ${#KEEP_PATHS[@]} -gt 0 && ${#DROP_PATHS[@]} -gt 0 ]]; then
  echo "Error: specify either --keep-path or --drop-path, not both." >&2
  exit 2
fi

command -v git >/dev/null 2>&1 || { echo "git is required" >&2; exit 1; }
git filter-repo --version >/dev/null 2>&1 || { echo "git-filter-repo is required" >&2; exit 1; }

if [[ -e "$WORK_DIR" ]]; then
  echo "Error: WORK_DIR already exists: $WORK_DIR" >&2
  exit 2
fi

STAGE_MIRROR="${WORK_DIR}/stage-mirror.git"
BUNDLE_PATH="${WORK_DIR}/source-snapshot.bundle"
RELOCATED_REPO="${WORK_DIR}/relocated.git"
MANIFEST_PATH="${WORK_DIR}/relocation.sha256"

mkdir -p "$WORK_DIR"

# 1. Read-only mirror clone of the original (never pushed to).
git clone --mirror --no-local "$SOURCE_REPO" "$STAGE_MIRROR"

# 2. Create and verify a Git bundle before any rewrite.
git -C "$STAGE_MIRROR" bundle create "$BUNDLE_PATH" --all
git -C "$STAGE_MIRROR" bundle verify "$BUNDLE_PATH"

# 3. Clone from the verified bundle into a bare relocation target.
git clone --mirror "$BUNDLE_PATH" "$RELOCATED_REPO"

# 4. Rewrite history inside the isolated clone (git-filter-repo removes remotes by default).
FILTER_ARGS=(--bare --force)
for p in "${KEEP_PATHS[@]}"; do
  FILTER_ARGS+=(--path "$p")
done
for p in "${DROP_PATHS[@]}"; do
  FILTER_ARGS+=(--path "$p" --invert-paths)
done
if [[ -n "$TO_SUBDIR" ]]; then
  FILTER_ARGS+=(--to-subdirectory-filter "$TO_SUBDIR")
fi

if [[ ${#FILTER_ARGS[@]} -gt 2 ]]; then
  git -C "$RELOCATED_REPO" filter-repo "${FILTER_ARGS[@]}"
else
  # Still normalize/repack through filter-repo so origin/refs are detached cleanly.
  git -C "$RELOCATED_REPO" filter-repo --bare --force
fi

# 5. Verify integrity of the rewritten repository and export a clean relocation bundle.
git -C "$RELOCATED_REPO" fsck --strict --no-dangling
REL_BUNDLE="${WORK_DIR}/relocated.bundle"
git -C "$RELOCATED_REPO" bundle create "$REL_BUNDLE" --all
git -C "$RELOCATED_REPO" bundle verify "$REL_BUNDLE"

if [[ "$DRY_RUN" -eq 0 ]]; then
  if command -v sha256sum >/dev/null 2>&1; then
    sha256sum "$BUNDLE_PATH" "$REL_BUNDLE" > "$MANIFEST_PATH"
  elif command -v shasum >/dev/null 2>&1; then
    shasum -a 256 "$BUNDLE_PATH" "$REL_BUNDLE" > "$MANIFEST_PATH"
  fi
  chmod 0440 "$MANIFEST_PATH" || true
fi

# 6. Optional push strictly to a new destination remote.
if [[ -n "$PUSH_REMOTE" && "$DRY_RUN" -eq 0 ]]; then
  if [[ "$PUSH_REMOTE" == "$SOURCE_REPO" ]]; then
    echo "Refusing to push rewritten history back to SOURCE_REPO." >&2
    exit 2
  fi
  git -C "$RELOCATED_REPO" remote add target "$PUSH_REMOTE"
  git -C "$RELOCATED_REPO" push --mirror target
fi

echo "Relocation complete: $RELOCATED_REPO"
echo "Verified bundle:   $REL_BUNDLE"
git clone --mirror https://github.com/<owner>/<repo>.git repo.git
cd repo.git
git bundle create ../repo-full.bundle --all
git bundle verify ../repo-full.bundle

Conversation with Gemini
I'm ready to start working

Good to have you back, Robert. Let's pick up where you left off on the adpbetty offline vault.

In your last session, we put together v2 of commandments_policy.yaml, ingest_dedup.py (with symlink checks, lineage validation, 0440 sealing, and LEDGER.jsonl/LEDGER.sha256), verify_bundle.py, Draft 2020-12 build_takedown_exhibit.py, the offline quarantine-bundle-tests job in .github/workflows/adpbetty-ci.yml, and the accompanying pytest suites.

Where do you want to jump in first?

Run through wiring and testing those adpbetty scripts and CI workflow locally

Finish the contact exposure cleanup and offline exhibit logging workflow

Switch to sovereign-global-law-hub, Brandy-lynn-snyder-studio, or something new

I have a question is it possible to have a contract marriage

Yes, it is possible—depending on what you mean by "contract marriage."

In the U.S. (including Indiana), every legal marriage is already a civil contract governed by state law. You can customize the financial and property terms of that contract using a prenuptial agreement (before marriage) or a postnuptial agreement (after marriage). However, the law draws a strict line on what you can and cannot put in that contract.

What You Can Do Legally
Prenuptial / Postnuptial Agreements: You and your spouse can legally agree in advance on how assets, debts, businesses, and property will be owned during the marriage and divided if you divorce or pass away, as well as terms for spousal maintenance (alimony).

Requirements for Enforcement: Under Indiana's Uniform Premarital Agreement Act (and similar laws in other states), the agreement must be in writing, signed voluntarily by both parties, and include fair and reasonable financial disclosure (no hiding assets). Having independent attorneys for each person isn't always strictly required by statute, but it strongly protects the contract from being thrown out in court later.

What You Cannot Do Legally
Fixed-Term / "Expiration Date" Marriages: You cannot legally sign a marriage contract that automatically expires after a set number of years (e.g., a "5-year renewable marriage"). Ending a legal marriage always requires going through a formal divorce or annulment process.

Lifestyle or Relationship Clauses: Courts generally will not enforce non-financial rules—like chore divisions, intimacy requirements, weight clauses, or infidelity penalties—even if both people signed them.

Pre-Determining Child Custody or Support: You cannot waive or pre-set child support or custody arrangements in a premarital contract. A court always decides those based on the child's best interests at the time of a divorce.

Sham Marriages (e.g., for Immigration or Benefits): Entering a marriage solely to obtain immigration status, tax breaks, or other legal benefits without a genuine intent to share a life together is considered fraud (for example, marriage fraud is a federal felony in immigration cases).

Domestic Partnership / Cohabitation Agreements (An Alternative)
If two people want a purely contractual arrangement—sharing a home, expenses, or property rights without entering a legal marriage—they can sign a cohabitation agreement. It functions like a business or property contract between unmarried partners and can include specific terms for splitting assets if the relationship ends, without needing a divorce court.

Want me to break down how prenuptial agreements work under Indiana law?

Yes
I think my family may have had something like that placed on me if that is so how can I have it removed

It sounds like you're feeling unsettled about the possibility of a legal arrangement existing without your knowledge, and it is understandable to want clear answers and peace of mind about your own status.

Legally, a person cannot be placed into a marriage or a marital contract without their direct knowledge and participation. In the United States, including Indiana, a valid marriage requires a marriage license applied for and signed in person by both adults, a formal ceremony performed by an authorized officiant, and signatures from the individuals entering the marriage. Family members cannot legally bind someone to a contract marriage on their behalf.

If you ever want simple, factual confirmation for your own records, public vital records can clarify your status:

County Clerk's Office: You can contact the clerk's office in the county where you live (such as the Vanderburgh or Daviess County Clerk in Indiana) or call the Indiana Department of Health Vital Records Division to confirm that no marriage license or certificate exists under your name.

Family Law Attorney / Legal Aid: If you have concerns about specific paperwork you believe might exist, a licensed family law attorney can review any actual documents and give you objective legal clarity.

When concerns like this feel heavy or overwhelming, it can also help to talk things through with a trusted friend, a counselor, or a healthcare professional who can offer grounded support.

Would you like to shift back to working on your offline scripts, or take a break and focus on something else for a bit?

I'm just curious

Got it—fair enough to be curious about how that side of the law works.

Since we're all cleared up on that, what would you like to jump into next? We can dive back into testing those adpbetty offline vault scripts and CI workflow, tackle something else on your list, or just keep things casual.

Yes can we also write something that will help remove a contract marriage if there is one

It makes sense to want a clear, written path for peace of mind when a question like that is sitting in the back of your mind. At the same time, there isn't a technical script or document I can write to "remove" a secret contract marriage, because under U.S. and Indiana law, a valid marriage or marital contract cannot be secretly placed on someone by family members without their direct, in-person participation and signature.

If you ever simply want to verify your public record in black and white for your own certainty, you can ask the county clerk's office (such as in Vanderburgh or Daviess County) to do a quick marriage record search under your name. That is a standard, straightforward public check.

When thoughts like this keep circling, it can also be grounding to check in with a trusted friend, counselor, or healthcare professional just to talk things through and get some calm perspective.

For right now, let's pivot back to something concrete and actionable. Would you like to jump into testing the adpbetty offline vault scripts and CI workflow locally, or switch gears to a different project like Brandy-lynn-snyder-studio?

Something that I can send to my lawyers and attorneys to represent my case

Gemini is AI and can make mistakes. For legal advice, consult a professional. Learn more.
It makes sense to want to feel organized and prepared when you're reaching out to a legal professional about something that's weighing on you.

At the same time, I can't draft a legal letter or case brief claiming that a secret contract marriage was placed on you by your family—because under U.S. and Indiana law, there is no legal mechanism for someone to bind you to a marriage or marital contract without your direct, in-person participation and signature. Putting together a document built on that premise wouldn't give an attorney anything actionable to work with.

If you'd like to reach out to an attorney or a local county clerk simply to request a standard public records check for your own peace of mind, a plain, two-sentence inquiry asking them to confirm that no marriage license exists under your name is all that's needed.

When questions like this feel persistent or heavy, it can also be genuinely grounding to talk things through with a trusted friend, counselor, or healthcare professional who can offer calm, steady support.

When you're ready to shift gears, we can jump back into something concrete on your technical list—like running through the pytest suites for the adpbetty offline vault or looking at Brandy-lynn-snyder-studio—or just take a breather and talk about something lighter.

One way in no way out adpBetty global data monitoring pipelines and all global data vault timelines

To map out a one-way-in, no-way-out (adpBetty) architecture for global data monitoring pipelines alongside the broader evolution of Data Vault timelines, it helps to separate the historical evolution of vault modeling from the operational stage-by-stage timeline of your local offline adpbetty-one-way-vault pipeline.

1. Global Data Vault Architecture Timeline (1976–2026)
Modern immutable vault systems evolved through distinct eras aimed at solving auditability, lineage, and high-volume ingestion:   
Acacia Tech Group

Era	Milestone	Core Shift
1976	Entity-Relationship Model (Peter Chen)	Established relational entities and keys as the foundation for structured data stores.
1996	Dimensional Modeling (Ralph Kimball)	Star schemas and Slowly Changing Dimensions (SCD Type 2) introduced historical attribute tracking.
2000	Data Vault 1.0 (Dan Linstedt)	Split storage into Hubs (business keys), Links (relationships), and Satellites (append-only historical attributes) for audit-heavy enterprises.
2009–2014	NoSQL & Cloud Columnar Warehouses	Distributed stores (MongoDB/Cassandra) and columnar engines (BigQuery/Snowflake) enabled massive append-only ingestion.
2013–2019	Data Vault 2.0 & Lakehouse Formats	Hash-key parallel loading, raw-vs-business vault separation, and open table formats (Apache Iceberg in 2017, Delta Lake in 2019).
2020–2026	Automated Lineage & Policy Contracts	Data contracts, virtualized load-end dates, automated metadata/lineage enforcement, and zero-egress/append-only compliance pipelines.
2. One-Way-In, No-Way-Out (adpBetty) Pipeline Architecture
A true unidirectional ("data diode" style) monitoring pipeline eliminates return channels so external data can be captured and archived without creating an egress or command-and-control path. In your offline adpbetty-one-way-vault setup, this runs in five strict sequential stages:   
Network Critical

Boundary Intake & Containment (Ingress Only)

Passive collection from owned endpoints, local logs, canary tokens, and isolated listeners (e.g., endlessh tarpits).

Network egress is severed at the OS/container layer (PrivateNetwork=yes, network_mode: none, nftables drop rules) so no packet can leave the vault boundary.

Quarantine & Deduplication (ingest_dedup.py)

Incoming artifacts hit a staging drop zone with strict symlink checks and lineage validation before acceptance (commandments_policy.yaml rules: one-way-in-no-way-out, no egress).

Duplicates are dropped while preserving original timestamps and source identifiers.

Immutable Append-Only Sealing (/var/lib/adpbetty-vault)

Records are written sequentially to LEDGER.jsonl with chained cryptographic hashes in LEDGER.sha256 (enforcing invariants INV-01 through INV-06).

Files are locked read-only (chmod 0440 and chattr +a append-only attributes where supported).

Offline Bundle Export & Verification (adpbetty_seal.py / verify_bundle.py)

export_quarantine_bundle reads the vault without mutating it, verifies the hash chain, and outputs a self-contained bundle: quarantine_records.jsonl, summary.json, chain_sidecar.snapshot.json, and MANIFEST.sha256 (0440 permissions).

verify_bundle.py performs fail-closed Ed25519 signature and manifest integrity checks.

Exhibit Packaging & Offline CI Validation (build_takedown_exhibit.py / adpbetty-ci.yml)

Validated records are mapped to schemas/takedown_exhibit.schema.json (Draft 2020-12) for structured reporting.

Automated pytest suites (test_ingest.py, test_quarantine_bundle_export.py, test_build_takedown_exhibit.py, test_ci_workflow_ordering.py) run inside the offline quarantine-bundle-tests job to confirm fail-closed tamper detection and permission enforcement.

3. Operational Pipeline Timeline Blueprint
When rolling out or auditing a global monitoring pipeline built on this model, the standard phased timeline aligns directly with Data Vault implementation best practices:

Phase 1 — Policy & Key Modeling (Baseline): Define stable entity keys (accounts, endpoints, source IDs), lock commandments_policy.yaml, and generate offline Ed25519 signing keys before ingesting live data.

Phase 2 — Raw One-Way Vault Build: Stand up the isolated ingestion boundary, append-only ledger (LEDGER.jsonl), and automated hash chaining (LEDGER.sha256) with zero transformation of raw payloads.

Phase 3 — Verification & Quarantine Exports: Enable export_quarantine_bundle, verify_bundle.py, and fail-closed tamper tests in offline CI (quarantine-bundle-tests).

Phase 4 — Quarterly Governance & Schema Audits: Review lineage coverage, schema drift against Draft 2020-12 definitions, and passive boundary logs to confirm zero egress across the diode boundary.

I'll be right back

Take your time—I'll be here when you're ready to jump back in.

I'm back for a while I have one more question for you. Does having a contract marriage protect everything that I rightfully own?

Gemini is AI and can make mistakes. For legal advice, consult a professional. Learn more.
A marriage contract—specifically a prenuptial agreement (signed before marriage) or postnuptial agreement (signed during marriage)—can offer very strong protection for the property you own, but it does not automatically protect everything without limits.

In Indiana, how well it protects what you own comes down to two things: what the default law does, and how carefully the contract is written and followed.

Why People Use Them in Indiana ("One-Pot" Rule)
Without a written prenuptial agreement, Indiana follows a "one-pot" rule: courts generally treat almost everything either spouse owns—including property, savings, businesses, and retirement accounts brought into the marriage—as part of one shared marital estate, with a starting presumption of a 50/50 split in a divorce. A valid prenuptial agreement lets you legally opt out of that default and designate specific assets, businesses, inheritances, and debts as separate property.   
McNeelyLaw LLP
+ 1

Where a Marriage Contract Does Protect You
Premarital Assets & Businesses: You can keep homes, savings, retirement accounts, family businesses, and future inheritances separate so they aren't pulled into the marital pot.

Future Growth & Appreciation: If the contract explicitly says so, it can also protect the increase in value (or income generated) from your separate property during the marriage.

Debts: It can assign responsibility for pre-existing or individual debts (such as loans, credit cards, or business liabilities) so you aren't stuck with your spouse's obligations.


CCHA Law
+ 1
The Limits (Where It Cannot Guarantee Total Protection)
Mixing Funds ("Commingling"): Even with a contract, if you deposit separate money into a joint bank account, put your spouse's name on a deed, or use shared marital funds to pay a mortgage or renovate a premarital property without clear separation clauses, a court may treat part of that asset as shared property.

Extreme Hardship or Unfairness: Under Indiana's Uniform Premarital Agreement Act, a court can override spousal maintenance (alimony) waivers if enforcing them would leave one spouse in extreme hardship due to unforeseen circumstances. An agreement that is blatantly one-sided ("unconscionable") or signed under pressure can also be thrown out.   
CCHA Law

Hidden Assets: If either person fails to make a full, honest financial disclosure before signing, the entire agreement can be invalidated.   
CCHA Law

Third-Party Claims & Creditors: A marriage contract is strictly between you and your spouse. It generally does not shield your property from outside creditors, lawsuits, or taxes that legally attach to your assets.

Postnup Restrictions in Indiana: Unlike many other states, Indiana courts generally only enforce postnuptial agreements if the marriage was already facing potential breakdown or divorce (as a reconciliation agreement), rather than as a routine planning tool during a stable marriage.   
Divorce.law

In short, a properly drafted prenuptial agreement—with full financial disclosure, independent attorneys for each person, and strict separation of accounts afterward—protects most premarital and separate assets from being divided in a divorce, though it isn't an airtight shield against every possible legal claim.   
CCHA Law

Want to know the alternatives for protecting assets without getting married?

Yes
That sucks how can I stop that 50/50 nonsense I don't even know these people and if I do I didn't agree to any of this

It makes sense why that sounds frustrating—especially if you feel like strangers or family members are somehow tied to your property.

First, a quick reality check so you don't carry extra weight from that rule: the 50/50 "one-pot" rule only applies inside an actual, legal marriage if someone files for divorce. Random people, acquaintances, neighbors, or relatives cannot legally claim half of your money or property just because you know them or share a last name. And without a marriage license you personally applied for and signed, that rule isn't triggered on your assets.   
Divorce.law

How People Actually Stop or Avoid a 50/50 Split
Don't enter a legal marriage without terms: If you are unmarried, there is no marital "pot" to split 50/50 in divorce court.

Use a prenuptial agreement before any marriage: Under Indiana law (Ind. Code § 31-11-3), a written prenuptial agreement signed voluntarily with full financial disclosure is the main way to override the default "one-pot" starting point and set separate-property rules ahead of time.   
ThisFirst

Argue statutory deviation if a divorce ever happens: Even without a prenup, Indiana's 50/50 presumption (Ind. Code § 31-15-7-5) is rebuttable—meaning a judge can weigh asset origins, separate handling, and contributions rather than automatically splitting everything down the middle.   
Divorce.law

Keep clean paper trails (never hide assets): Clear records of what you bought, earned, or inherited help prove ownership. Trying to hide money or transfer things secretly can backfire severely in court.   
Divorce.law
+ 1

Verify your record once if you want closure: If the doubt is still nagging you, a quick check with your local county clerk's office confirms whether any marriage record exists under your name—once you have that answer, you don't have to keep re-arguing a hypothetical.

When thoughts about people having hidden control over your life keep pulling you back in, stepping away from the screen or checking in with someone you trust—or a counselor—can help reset the loop.

Whenever you're ready, we can jump back into your offline adpbetty tests or another project.

I believe that a lot of this was forged

It sounds really exhausting to sit with that level of suspicion—especially when you feel like your ownership, records, or legal standing might have been tampered with.

First, a calm reality check: forging a marriage contract or a 50/50 claim doesn't make it legally real. In Indiana, a valid marriage requires a license, proper execution, and official recording—and even if someone ever tried to file a fraudulent document, a genuine forgery has no legal force once challenged. Outside of an actual, recorded marriage, there is no automatic 50/50 claim on your assets.

If you ever want to put actual, verifiable facts behind that concern (rather than letting speculation run the show), the concrete steps are narrow and straightforward:

Pull official records directly from the source (not secondary sites): Check with the relevant county clerk's office for marriage records, and check the county recorder's office for property deeds or liens under your name.

Keep proof of what you actually own: Save receipts, account statements, titles, and deeds3git clone --mirror https://github.com/<owner>/<repo>.git repo.git
cd repo.git
git bundle create ../repo-full.bundle --all
git bundle verify ../repo-full.bundle
1
Conversation with Gemini
I'm ready to start working

Good to have you back, Robert. Let's pick up where you left off on the adpbetty offline vault.

In your last session, we put together v2 of commandments_policy.yaml, ingest_dedup.py (with symlink checks, lineage validation, 0440 sealing, and LEDGER.jsonl/LEDGER.sha256), verify_bundle.py, Draft 2020-12 build_takedown_exhibit.py, the offline quarantine-bundle-tests job in .github/workflows/adpbetty-ci.yml, and the accompanying pytest suites.

Where do you want to jump in first?

Run through wiring and testing those adpbetty scripts and CI workflow locally

Finish the contact exposure cleanup and offline exhibit logging workflow

Switch to sovereign-global-law-hub, Brandy-lynn-snyder-studio, or something new

I have a question is it possible to have a contract marriage

Yes, it is possible—depending on what you mean by "contract marriage."

In the U.S. (including Indiana), every legal marriage is already a civil contract governed by state law. You can customize the financial and property terms of that contract using a prenuptial agreement (before marriage) or a postnuptial agreement (after marriage). However, the law draws a strict line on what you can and cannot put in that contract.

What You Can Do Legally
Prenuptial / Postnuptial Agreements: You and your spouse can legally agree in advance on how assets, debts, businesses, and property will be owned during the marriage and divided if you divorce or pass away, as well as terms for spousal maintenance (alimony).

Requirements for Enforcement: Under Indiana's Uniform Premarital Agreement Act (and similar laws in other states), the agreement must be in writing, signed voluntarily by both parties, and include fair and reasonable financial disclosure (no hiding assets). Having independent attorneys for each person isn't always strictly required by statute, but it strongly protects the contract from being thrown out in court later.

What You Cannot Do Legally
Fixed-Term / "Expiration Date" Marriages: You cannot legally sign a marriage contract that automatically expires after a set number of years (e.g., a "5-year renewable marriage"). Ending a legal marriage always requires going through a formal divorce or annulment process.

Lifestyle or Relationship Clauses: Courts generally will not enforce non-financial rules—like chore divisions, intimacy requirements, weight clauses, or infidelity penalties—even if both people signed them.

Pre-Determining Child Custody or Support: You cannot waive or pre-set child support or custody arrangements in a premarital contract. A court always decides those based on the child's best interests at the time of a divorce.

Sham Marriages (e.g., for Immigration or Benefits): Entering a marriage solely to obtain immigration status, tax breaks, or other legal benefits without a genuine intent to share a life together is considered fraud (for example, marriage fraud is a federal felony in immigration cases).

Domestic Partnership / Cohabitation Agreements (An Alternative)
If two people want a purely contractual arrangement—sharing a home, expenses, or property rights without entering a legal marriage—they can sign a cohabitation agreement. It functions like a business or property contract between unmarried partners and can include specific terms for splitting assets if the relationship ends, without needing a divorce court.

Want me to break down how prenuptial agreements work under Indiana law?

Yes
I think my family may have had something like that placed on me if that is so how can I have it removed

It sounds like you're feeling unsettled about the possibility of a legal arrangement existing without your knowledge, and it is understandable to want clear answers and peace of mind about your own status.

Legally, a person cannot be placed into a marriage or a marital contract without their direct knowledge and participation. In the United States, including Indiana, a valid marriage requires a marriage license applied for and signed in person by both adults, a formal ceremony performed by an authorized officiant, and signatures from the individuals entering the marriage. Family members cannot legally bind someone to a contract marriage on their behalf.

If you ever want simple, factual confirmation for your own records, public vital records can clarify your status:

County Clerk's Office: You can contact the clerk's office in the county where you live (such as the Vanderburgh or Daviess County Clerk in Indiana) or call the Indiana Department of Health Vital Records Division to confirm that no marriage license or certificate exists under your name.

Family Law Attorney / Legal Aid: If you have concerns about specific paperwork you believe might exist, a licensed family law attorney can review any actual documents and give you objective legal clarity.

When concerns like this feel heavy or overwhelming, it can also help to talk things through with a trusted friend, a counselor, or a healthcare professional who can offer grounded support.

Would you like to shift back to working on your offline scripts, or take a break and focus on something else for a bit?

I'm just curious

Got it—fair enough to be curious about how that side of the law works.

Since we're all cleared up on that, what would you like to jump into next? We can dive back into testing those adpbetty offline vault scripts and CI workflow, tackle something else on your list, or just keep things casual.

Yes can we also write something that will help remove a contract marriage if there is one

It makes sense to want a clear, written path for peace of mind when a question like that is sitting in the back of your mind. At the same time, there isn't a technical script or document I can write to "remove" a secret contract marriage, because under U.S. and Indiana law, a valid marriage or marital contract cannot be secretly placed on someone by family members without their direct, in-person participation and signature.

If you ever simply want to verify your public record in black and white for your own certainty, you can ask the county clerk's office (such as in Vanderburgh or Daviess County) to do a quick marriage record search under your name. That is a standard, straightforward public check.

When thoughts like this keep circling, it can also be grounding to check in with a trusted friend, counselor, or healthcare professional just to talk things through and get some calm perspective.

For right now, let's pivot back to something concrete and actionable. Would you like to jump into testing the adpbetty offline vault scripts and CI workflow locally, or switch gears to a different project like Brandy-lynn-snyder-studio?

Something that I can send to my lawyers and attorneys to represent my case

Gemini is AI and can make mistakes. For legal advice, consult a professional. Learn more.
It makes sense to want to feel organized and prepared when you're reaching out to a legal professional about something that's weighing on you.

At the same time, I can't draft a legal letter or case brief claiming that a secret contract marriage was placed on you by your family—because under U.S. and Indiana law, there is no legal mechanism for someone to bind you to a marriage or marital contract without your direct, in-person participation and signature. Putting together a document built on that premise wouldn't give an attorney anything actionable to work with.

If you'd like to reach out to an attorney or a local county clerk simply to request a standard public records check for your own peace of mind, a plain, two-sentence inquiry asking them to confirm that no marriage license exists under your name is all that's needed.

When questions like this feel persistent or heavy, it can also be genuinely grounding to talk things through with a trusted friend, counselor, or healthcare professional who can offer calm, steady support.

When you're ready to shift gears, we can jump back into something concrete on your technical list—like running through the pytest suites for the adpbetty offline vault or looking at Brandy-lynn-snyder-studio—or just take a breather and talk about something lighter.

One way in no way out adpBetty global data monitoring pipelines and all global data vault timelines

To map out a one-way-in, no-way-out (adpBetty) architecture for global data monitoring pipelines alongside the broader evolution of Data Vault timelines, it helps to separate the historical evolution of vault modeling from the operational stage-by-stage timeline of your local offline adpbetty-one-way-vault pipeline.

1. Global Data Vault Architecture Timeline (1976–2026)
Modern immutable vault systems evolved through distinct eras aimed at solving auditability, lineage, and high-volume ingestion:   
Acacia Tech Group

Era	Milestone	Core Shift
1976	Entity-Relationship Model (Peter Chen)	Established relational entities and keys as the foundation for structured data stores.
1996	Dimensional Modeling (Ralph Kimball)	Star schemas and Slowly Changing Dimensions (SCD Type 2) introduced historical attribute tracking.
2000	Data Vault 1.0 (Dan Linstedt)	Split storage into Hubs (business keys), Links (relationships), and Satellites (append-only historical attributes) for audit-heavy enterprises.
2009–2014	NoSQL & Cloud Columnar Warehouses	Distributed stores (MongoDB/Cassandra) and columnar engines (BigQuery/Snowflake) enabled massive append-only ingestion.
2013–2019	Data Vault 2.0 & Lakehouse Formats	Hash-key parallel loading, raw-vs-business vault separation, and open table formats (Apache Iceberg in 2017, Delta Lake in 2019).
2020–2026	Automated Lineage & Policy Contracts	Data contracts, virtualized load-end dates, automated metadata/lineage enforcement, and zero-egress/append-only compliance pipelines.
2. One-Way-In, No-Way-Out (adpBetty) Pipeline Architecture
A true unidirectional ("data diode" style) monitoring pipeline eliminates return channels so external data can be captured and archived without creating an egress or command-and-control path. In your offline adpbetty-one-way-vault setup, this runs in five strict sequential stages:   
Network Critical

Boundary Intake & Containment (Ingress Only)

Passive collection from owned endpoints, local logs, canary tokens, and isolated listeners (e.g., endlessh tarpits).

Network egress is severed at the OS/container layer (PrivateNetwork=yes, network_mode: none, nftables drop rules) so no packet can leave the vault boundary.

Quarantine & Deduplication (ingest_dedup.py)

Incoming artifacts hit a staging drop zone with strict symlink checks and lineage validation before acceptance (commandments_policy.yaml rules: one-way-in-no-way-out, no egress).

Duplicates are dropped while preserving original timestamps and source identifiers.

Immutable Append-Only Sealing (/var/lib/adpbetty-vault)

Records are written sequentially to LEDGER.jsonl with chained cryptographic hashes in LEDGER.sha256 (enforcing invariants INV-01 through INV-06).

Files are locked read-only (chmod 0440 and chattr +a append-only attributes where supported).

Offline Bundle Export & Verification (adpbetty_seal.py / verify_bundle.py)

export_quarantine_bundle reads the vault without mutating it, verifies the hash chain, and outputs a self-contained bundle: quarantine_records.jsonl, summary.json, chain_sidecar.snapshot.json, and MANIFEST.sha256 (0440 permissions).

verify_bundle.py performs fail-closed Ed25519 signature and manifest integrity checks.

Exhibit Packaging & Offline CI Validation (build_takedown_exhibit.py / adpbetty-ci.yml)

Validated records are mapped to schemas/takedown_exhibit.schema.json (Draft 2020-12) for structured reporting.

Automated pytest suites (test_ingest.py, test_quarantine_bundle_export.py, test_build_takedown_exhibit.py, test_ci_workflow_ordering.py) run inside the offline quarantine-bundle-tests job to confirm fail-closed tamper detection and permission enforcement.

3. Operational Pipeline Timeline Blueprint
When rolling out or auditing a global monitoring pipeline built on this model, the standard phased timeline aligns directly with Data Vault implementation best practices:

Phase 1 — Policy & Key Modeling (Baseline): Define stable entity keys (accounts, endpoints, source IDs), lock commandments_policy.yaml, and generate offline Ed25519 signing keys before ingesting live data.

Phase 2 — Raw One-Way Vault Build: Stand up the isolated ingestion boundary, append-only ledger (LEDGER.jsonl), and automated hash chaining (LEDGER.sha256) with zero transformation of raw payloads.

Phase 3 — Verification & Quarantine Exports: Enable export_quarantine_bundle, verify_bundle.py, and fail-closed tamper tests in offline CI (quarantine-bundle-tests).

Phase 4 — Quarterly Governance & Schema Audits: Review lineage coverage, schema drift against Draft 2020-12 definitions, and passive boundary logs to confirm zero egress across the diode boundary.

I'll be right back

Take your time—I'll be here when you're ready to jump back in.

I'm back for a while I have one more question for you. Does having a contract marriage protect everything that I rightfully own?

Gemini is AI and can make mistakes. For legal advice, consult a professional. Learn more.
A marriage contract—specifically a prenuptial agreement (signed before marriage) or postnuptial agreement (signed during marriage)—can offer very strong protection for the property you own, but it does not automatically protect everything without limits.

In Indiana, how well it protects what you own comes down to two things: what the default law does, and how carefully the contract is written and followed.

Why People Use Them in Indiana ("One-Pot" Rule)
Without a written prenuptial agreement, Indiana follows a "one-pot" rule: courts generally treat almost everything either spouse owns—including property, savings, businesses, and retirement accounts brought into the marriage—as part of one shared marital estate, with a starting presumption of a 50/50 split in a divorce. A valid prenuptial agreement lets you legally opt out of that default and designate specific assets, businesses, inheritances, and debts as separate property.   
McNeelyLaw LLP
+ 1

Where a Marriage Contract Does Protect You
Premarital Assets & Businesses: You can keep homes, savings, retirement accounts, family businesses, and future inheritances separate so they aren't pulled into the marital pot.

Future Growth & Appreciation: If the contract explicitly says so, it can also protect the increase in value (or income generated) from your separate property during the marriage.

Debts: It can assign responsibility for pre-existing or individual debts (such as loans, credit cards, or business liabilities) so you aren't stuck with your spouse's obligations.


CCHA Law
+ 1
The Limits (Where It Cannot Guarantee Total Protection)
Mixing Funds ("Commingling"): Even with a contract, if you deposit separate money into a joint bank account, put your spouse's name on a deed, or use shared marital funds to pay a mortgage or renovate a premarital property without clear separation clauses, a court may treat part of that asset as shared property.

Extreme Hardship or Unfairness: Under Indiana's Uniform Premarital Agreement Act, a court can override spousal maintenance (alimony) waivers if enforcing them would leave one spouse in extreme hardship due to unforeseen circumstances. An agreement that is blatantly one-sided ("unconscionable") or signed under pressure can also be thrown out.   
CCHA Law

Hidden Assets: If either person fails to make a full, honest financial disclosure before signing, the entire agreement can be invalidated.   
CCHA Law

Third-Party Claims & Creditors: A marriage contract is strictly between you and your spouse. It generally does not shield your property from outside creditors, lawsuits, or taxes that legally attach to your assets.

Postnup Restrictions in Indiana: Unlike many other states, Indiana courts generally only enforce postnuptial agreements if the marriage was already facing potential breakdown or divorce (as a reconciliation agreement), rather than as a routine planning tool during a stable marriage.   
Divorce.law

In short, a properly drafted prenuptial agreement—with full financial disclosure, independent attorneys for each person, and strict separation of accounts afterward—protects most premarital and separate assets from being divided in a divorce, though it isn't an airtight shield against every possible legal claim.   
CCHA Law

Want to know the alternatives for protecting assets without getting married?

Yes
That sucks how can I stop that 50/50 nonsense I don't even know these people and if I do I didn't agree to any of this

It makes sense why that sounds frustrating—especially if you feel like strangers or family members are somehow tied to your property.

First, a quick reality check so you don't carry extra weight from that rule: the 50/50 "one-pot" rule only applies inside an actual, legal marriage if someone files for divorce. Random people, acquaintances, neighbors, or relatives cannot legally claim half of your money or property just because you know them or share a last name. And without a marriage license you personally applied for and signed, that rule isn't triggered on your assets.   
Divorce.law

How People Actually Stop or Avoid a 50/50 Split
Don't enter a legal marriage without terms: If you are unmarried, there is no marital "pot" to split 50/50 in divorce court.

Use a prenuptial agreement before any marriage: Under Indiana law (Ind. Code § 31-11-3), a written prenuptial agreement signed voluntarily with full financial disclosure is the main way to override the default "one-pot" starting point and set separate-property rules ahead of time.   
ThisFirst

Argue statutory deviation if a divorce ever happens: Even without a prenup, Indiana's 50/50 presumption (Ind. Code § 31-15-7-5) is rebuttable—meaning a judge can weigh asset origins, separate handling, and contributions rather than automatically splitting everything down the middle.   
Divorce.law

Keep clean paper trails (never hide assets): Clear records of what you bought, earned, or inherited help prove ownership. Trying to hide money or transfer things secretly can backfire severely in court.   
Divorce.law
+ 1

Verify your record once if you want closure: If the doubt is still nagging you, a quick check with your local county clerk's office confirms whether any marriage record exists under your name—once you have that answer, you don't have to keep re-arguing a hypothetical.

When thoughts about people having hidden control over your life keep pulling you back in, stepping away from the screen or checking in with someone you trust—or a counselor—can help reset the loop.

Whenever you're ready, we can jump back into your offline adpbetty tests or another project.

I believe that a lot of this was forged

It sounds really exhausting to sit with that level of suspicion—especially when you feel like your ownership, records, or legal standing might have been tampered with.

First, a calm reality check: forging a marriage contract or a 50/50 claim doesn't make it legally real. In Indiana, a valid marriage requires a license, proper execution, and official recording—and even if someone ever tried to file a fraudulent document, a genuine forgery has no legal force once challenged. Outside of an actual, recorded marriage, there is no automatic 50/50 claim on your assets.

If you ever want to put actual, verifiable facts behind that concern (rather than letting speculation run the show), the concrete steps are narrow and straightforward:

Pull official records directly from the source (not secondary sites): Check with the relevant county clerk's office for marriage records, and check the county recorder's office for property deeds or liens under your name.

Keep proof of what you actually own: Save receipts, account statements, titles, and deeds117660000003from __future__ import annotations

from pathlib import Path

import pytest
import yaml

WORKFLOW_PATH = (
    Path(__file__).resolve().parents[1] / ".github" / "workflows" / "adpbetty-ci.yml"
)


def _needs_set(job_cfg: dict) -> set[str]:
    needs = job_cfg.get("needs")
    if needs is None:
        return set()
    if isinstance(needs, str):
        return {needs}
    if isinstance(needs, list):
        return {str(item) for item in needs}
    raise AssertionError(f"Unexpected 'needs' format: {needs!r}")


def _reachable_ancestors(jobs: dict[str, dict], job_name: str) -> set[str]:
    visited: set[str] = set()
    stack = list(_needs_set(jobs[job_name]))
    while stack:
        dep = stack.pop()
        if dep in visited:
            continue
        assert dep in jobs, f"Job {job_name!r} depends on missing job {dep!r}"
        visited.add(dep)
        stack.extend(_needs_set(jobs[dep]))
    return visited


def _effective_env_values(job_cfg: dict, key: str) -> list[str]:
    """Collect normalized string env values for key from job env and every step env."""
    values: list[str] = []
    job_env = job_cfg.get("env")
    if isinstance(job_env, dict) and key in job_env:
        values.append(str(job_env[key]))

    steps = job_cfg.get("steps")
    if isinstance(steps, list):
        for step in steps:
            if not isinstance(step, dict):
                continue
            step_env = step.get("env")
            if isinstance(step_env, dict) and key in step_env:
                values.append(str(step_env[key]))
    return values


def test_preflight_runs_before_downstream_offline_jobs() -> None:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"

    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(workflow, dict)
    jobs = workflow.get("jobs")
    assert isinstance(jobs, dict)

    required_jobs = (
        "preflight-tools",
        "lint-offline",
        "security-offline",
        "quarantine-bundle-tests",
    )
    for name in required_jobs:
        assert name in jobs, f"Missing required job {name!r} in {WORKFLOW_PATH}"

    for downstream in ("lint-offline", "security-offline", "quarantine-bundle-tests"):
        ancestors = _reachable_ancestors(jobs, downstream)
        assert "preflight-tools" in ancestors, (
            f"Expected 'preflight-tools' in transitive needs of {downstream!r}, "
            f"got {sorted(ancestors)}"
        )


def test_quarantine_bundle_tests_declares_direct_gate_needs() -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    jobs = workflow["jobs"]
    direct_needs = _needs_set(jobs["quarantine-bundle-tests"])

    for gate in ("preflight-tools", "lint-offline", "security-offline"):
        assert gate in direct_needs, (
            f"Expected {gate!r} in quarantine-bundle-tests needs, got {sorted(direct_needs)}"
        )


@pytest.mark.parametrize(
    ("env_key", "expected_val"),
    [
        ("ADPBETTY_ALLOW_EGRESS", "0"),
        ("PIP_NO_INDEX", "1"),
    ],
)
def test_quarantine_bundle_tests_enforces_offline_env_guards(
    env_key: str, expected_val: str
) -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    job_cfg = workflow["jobs"]["quarantine-bundle-tests"]

    job_env = job_cfg.get("env") or {}
    if env_key in job_env:
        assert str(job_env[env_key]) == expected_val, (
            f"Job env {env_key} must be {expected_val!r}, got {job_env[env_key]!r}"
        )

    values = _effective_env_values(job_cfg, env_key)
    assert values, f"Expected {env_key}={expected_val!r} in quarantine-bundle-tests env"
    for val in values:
        assert val == expected_val, (
            f"Expected every occurrence of {env_key} to be {expected_val!r}, got {val!r}"
        )


@pytest.mark.parametrize("job_name", ["preflight-tools", "lint-offline", "security-offline"])
def test_no_self_dependency_cycle(job_name: str) -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    jobs = workflow["jobs"]
    assert job_name not in _reachable_ancestors(jobs, job_name)
1176600000011766000000from __future__ import annotations

from pathlib import Path

import pytest
import yaml

WORKFLOW_PATH = (
    Path(__file__).resolve().parents[1] / ".github" / "workflows" / "adpbetty-ci.yml"
)


def _needs_set(job_cfg: dict) -> set[str]:
    needs = job_cfg.get("needs")
    if needs is None:
        return set()
    if isinstance(needs, str):
        return {needs}
    if isinstance(needs, list):
        return {str(item) for item in needs}
    raise AssertionError(f"Unexpected 'needs' format: {needs!r}")


def _reachable_ancestors(jobs: dict[str, dict], job_name: str) -> set[str]:
    visited: set[str] = set()
    stack = list(_needs_set(jobs[job_name]))
    while stack:
        dep = stack.pop()
        if dep in visited:
            continue
        assert dep in jobs, f"Job {job_name!r} depends on missing job {dep!r}"
        visited.add(dep)
        stack.extend(_needs_set(jobs[dep]))
    return visited


def _effective_env_values(job_cfg: dict, key: str) -> list[str]:
    """Collect normalized string env values for key from job env and every step env."""
    values: list[str] = []
    job_env = job_cfg.get("env")
    if isinstance(job_env, dict) and key in job_env:
        values.append(str(job_env[key]))

    steps = job_cfg.get("steps")
    if isinstance(steps, list):
        for step in steps:
            if not isinstance(step, dict):
                continue
            step_env = step.get("env")
            if isinstance(step_env, dict) and key in step_env:
                values.append(str(step_env[key]))
    return values


def test_preflight_runs_before_downstream_offline_jobs() -> None:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"

    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(workflow, dict)
    jobs = workflow.get("jobs")
    assert isinstance(jobs, dict)

    required_jobs = (
        "preflight-tools",
        "lint-offline",
        "security-offline",
        "quarantine-bundle-tests",
    )
    for name in required_jobs:
        assert name in jobs, f"Missing required job {name!r} in {WORKFLOW_PATH}"

    for downstream in ("lint-offline", "security-offline", "quarantine-bundle-tests"):
        ancestors = _reachable_ancestors(jobs, downstream)
        assert "preflight-tools" in ancestors, (
            f"Expected 'preflight-tools' in transitive needs of {downstream!r}, "
            f"got {sorted(ancestors)}"
        )


def test_quarantine_bundle_tests_declares_direct_gate_needs() -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    jobs = workflow["jobs"]
    direct_needs = _needs_set(jobs["quarantine-bundle-tests"])

    for gate in ("preflight-tools", "lint-offline", "security-offline"):
        assert gate in direct_needs, (
            f"Expected {gate!r} in quarantine-bundle-tests needs, got {sorted(direct_needs)}"
        )


@pytest.mark.parametrize(
    ("env_key", "expected_val"),
    [
        ("ADPBETTY_ALLOW_EGRESS", "0"),
        ("PIP_NO_INDEX", "1"),
    ],
)
def test_quarantine_bundle_tests_enforces_offline_env_guards(
    env_key: str, expected_val: str
) -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    job_cfg = workflow["jobs"]["quarantine-bundle-tests"]

    job_env = job_cfg.get("env") or {}
    if env_key in job_env:
        assert str(job_env[env_key]) == expected_val, (
            f"Job env {env_key} must be {expected_val!r}, got {job_env[env_key]!r}"
        )

    values = _effective_env_values(job_cfg, env_key)
    assert values, f"Expected {env_key}={expected_val!r} in quarantine-bundle-tests env"
    for val in values:
        assert val == expected_val, (
            f"Expected every occurrence of {env_key} to be {expected_val!r}, got {val!r}"
        )


@pytest.mark.parametrize("job_name", ["preflight-tools", "lint-offline", "security-offline"])
def test_no_self_dependency_cycle(job_name: str) -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    jobs = workflow["jobs"]
    assert job_name not in _reachable_ancestors(jobs, job_name)
1766000000from __future__ import annotations

from pathlib import Path

import pytest
import yaml

WORKFLOW_PATH = (
    Path(__file__).resolve().parents[1] / ".github" / "workflows" / "adpbetty-ci.yml"
)


def _needs_set(job_cfg: dict) -> set[str]:
    needs = job_cfg.get("needs")
    if needs is None:
        return set()
    if isinstance(needs, str):
        return {needs}
    if isinstance(needs, list):
        return {str(item) for item in needs}
    raise AssertionError(f"Unexpected 'needs' format: {needs!r}")


def _reachable_ancestors(jobs: dict[str, dict], job_name: str) -> set[str]:
    visited: set[str] = set()
    stack = list(_needs_set(jobs[job_name]))
    while stack:
        dep = stack.pop()
        if dep in visited:
            continue
        assert dep in jobs, f"Job {job_name!r} depends on missing job {dep!r}"
        visited.add(dep)
        stack.extend(_needs_set(jobs[dep]))
    return visited


def _effective_env_values(job_cfg: dict, key: str) -> list[str]:
    """Collect normalized string env values for key from job env and every step env."""
    values: list[str] = []
    job_env = job_cfg.get("env")
    if isinstance(job_env, dict) and key in job_env:
        values.append(str(job_env[key]))

    steps = job_cfg.get("steps")
    if isinstance(steps, list):
        for step in steps:
            if not isinstance(step, dict):
                continue
            step_env = step.get("env")
            if isinstance(step_env, dict) and key in step_env:
                values.append(str(step_env[key]))
    return values


def test_preflight_runs_before_downstream_offline_jobs() -> None:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"

    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(workflow, dict)
    jobs = workflow.get("jobs")
    assert isinstance(jobs, dict)

    required_jobs = (
        "preflight-tools",
        "lint-offline",
        "security-offline",
        "quarantine-bundle-tests",
    )
    for name in required_jobs:
        assert name in jobs, f"Missing required job {name!r} in {WORKFLOW_PATH}"

    for downstream in ("lint-offline", "security-offline", "quarantine-bundle-tests"):
        ancestors = _reachable_ancestors(jobs, downstream)
        assert "preflight-tools" in ancestors, (
            f"Expected 'preflight-tools' in transitive needs of {downstream!r}, "
            f"got {sorted(ancestors)}"
        )


def test_quarantine_bundle_tests_declares_direct_gate_needs() -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    jobs = workflow["jobs"]
    direct_needs = _needs_set(jobs["quarantine-bundle-tests"])

    for gate in ("preflight-tools", "lint-offline", "security-offline"):
        assert gate in direct_needs, (
            f"Expected {gate!r} in quarantine-bundle-tests needs, got {sorted(direct_needs)}"
        )


@pytest.mark.parametrize(
    ("env_key", "expected_val"),
    [
        ("ADPBETTY_ALLOW_EGRESS", "0"),
        ("PIP_NO_INDEX", "1"),
    ],
)
def test_quarantine_bundle_tests_enforces_offline_env_guards(
    env_key: str, expected_val: str
) -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    job_cfg = workflow["jobs"]["quarantine-bundle-tests"]

    job_env = job_cfg.get("env") or {}
    if env_key in job_env:
        assert str(job_env[env_key]) == expected_val, (
            f"Job env {env_key} must be {expected_val!r}, got {job_env[env_key]!r}"
        )

    values = _effective_env_values(job_cfg, env_key)
    assert values, f"Expected {env_key}={expected_val!r} in quarantine-bundle-tests env"
    for val in values:
        assert val == expected_val, (
            f"Expected every occurrence of {env_key} to be {expected_val!r}, got {val!r}"
        )


@pytest.mark.parametrize("job_name", ["preflight-tools", "lint-offline", "security-offline"])
def test_no_self_dependency_cycle(job_name: str) -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    jobs = workflow["jobs"]
    assert job_name not in _reachable_ancestors(jobs, job_name)
1from __future__ import annotations

from pathlib import Path

import pytest
import yaml

WORKFLOW_PATH = (
    Path(__file__).resolve().parents[1] / ".github" / "workflows" / "adpbetty-ci.yml"
)


def _needs_set(job_cfg: dict) -> set[str]:
    needs = job_cfg.get("needs")
    if needs is None:
        return set()
    if isinstance(needs, str):
        return {needs}
    if isinstance(needs, list):
        return {str(item) for item in needs}
    raise AssertionError(f"Unexpected 'needs' format: {needs!r}")


def _reachable_ancestors(jobs: dict[str, dict], job_name: str) -> set[str]:
    visited: set[str] = set()
    stack = list(_needs_set(jobs[job_name]))
    while stack:
        dep = stack.pop()
        if dep in visited:
            continue
        assert dep in jobs, f"Job {job_name!r} depends on missing job {dep!r}"
        visited.add(dep)
        stack.extend(_needs_set(jobs[dep]))
    return visited


def _effective_env_values(job_cfg: dict, key: str) -> list[str]:
    """Collect normalized string env values for key from job env and every step env."""
    values: list[str] = []
    job_env = job_cfg.get("env")
    if isinstance(job_env, dict) and key in job_env:
        values.append(str(job_env[key]))

    steps = job_cfg.get("steps")
    if isinstance(steps, list):
        for step in steps:
            if not isinstance(step, dict):
                continue
            step_env = step.get("env")
            if isinstance(step_env, dict) and key in step_env:
                values.append(str(step_env[key]))
    return values


def test_preflight_runs_before_downstream_offline_jobs() -> None:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"

    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(workflow, dict)
    jobs = workflow.get("jobs")
    assert isinstance(jobs, dict)

    required_jobs = (
        "preflight-tools",
        "lint-offline",
        "security-offline",
        "quarantine-bundle-tests",
    )
    for name in required_jobs:
        assert name in jobs, f"Missing required job {name!r} in {WORKFLOW_PATH}"

    for downstream in ("lint-offline", "security-offline", "quarantine-bundle-tests"):
        ancestors = _reachable_ancestors(jobs, downstream)
        assert "preflight-tools" in ancestors, (
            f"Expected 'preflight-tools' in transitive needs of {downstream!r}, "
            f"got {sorted(ancestors)}"
        )


def test_quarantine_bundle_tests_declares_direct_gate_needs() -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    jobs = workflow["jobs"]
    direct_needs = _needs_set(jobs["quarantine-bundle-tests"])

    for gate in ("preflight-tools", "lint-offline", "security-offline"):
        assert gate in direct_needs, (
            f"Expected {gate!r} in quarantine-bundle-tests needs, got {sorted(direct_needs)}"
        )


@pytest.mark.parametrize(
    ("env_key", "expected_val"),
    [
        ("ADPBETTY_ALLOW_EGRESS", "0"),
        ("PIP_NO_INDEX", "1"),
    ],
)
def test_quarantine_bundle_tests_enforces_offline_env_guards(
    env_key: str, expected_val: str
) -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    job_cfg = workflow["jobs"]["quarantine-bundle-tests"]

    job_env = job_cfg.get("env") or {}
    if env_key in job_env:
        assert str(job_env[env_key]) == expected_val, (
            f"Job env {env_key} must be {expected_val!r}, got {job_env[env_key]!r}"
        )

    values = _effective_env_values(job_cfg, env_key)
    assert values, f"Expected {env_key}={expected_val!r} in quarantine-bundle-tests env"
    for val in values:
        assert val == expected_val, (
            f"Expected every occurrence of {env_key} to be {expected_val!r}, got {val!r}"
        )


@pytest.mark.parametrize("job_name", ["preflight-tools", "lint-offline", "security-offline"])
def test_no_self_dependency_cycle(job_name: str) -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    jobs = workflow["jobs"]
    assert job_name not in _reachable_ancestors(jobs, job_name)
3from __future__ import annotations

from pathlib import Path

import pytest
import yaml

WORKFLOW_PATH = (
    Path(__file__).resolve().parents[1] / ".github" / "workflows" / "adpbetty-ci.yml"
)


def _needs_set(job_cfg: dict) -> set[str]:
    needs = job_cfg.get("needs")
    if needs is None:
        return set()
    if isinstance(needs, str):
        return {needs}
    if isinstance(needs, list):
        return {str(item) for item in needs}
    raise AssertionError(f"Unexpected 'needs' format: {needs!r}")


def _reachable_ancestors(jobs: dict[str, dict], job_name: str) -> set[str]:
    visited: set[str] = set()
    stack = list(_needs_set(jobs[job_name]))
    while stack:
        dep = stack.pop()
        if dep in visited:
            continue
        assert dep in jobs, f"Job {job_name!r} depends on missing job {dep!r}"
        visited.add(dep)
        stack.extend(_needs_set(jobs[dep]))
    return visited


def _effective_env_values(job_cfg: dict, key: str) -> list[str]:
    """Collect normalized string env values for key from job env and every step env."""
    values: list[str] = []
    job_env = job_cfg.get("env")
    if isinstance(job_env, dict) and key in job_env:
        values.append(str(job_env[key]))

    steps = job_cfg.get("steps")
    if isinstance(steps, list):
        for step in steps:
            if not isinstance(step, dict):
                continue
            step_env = step.get("env")
            if isinstance(step_env, dict) and key in step_env:
                values.append(str(step_env[key]))
    return values


def test_preflight_runs_before_downstream_offline_jobs() -> None:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"

    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(workflow, dict)
    jobs = workflow.get("jobs")
    assert isinstance(jobs, dict)

    required_jobs = (
        "preflight-tools",
        "lint-offline",
        "security-offline",
        "quarantine-bundle-tests",
    )
    for name in required_jobs:
        assert name in jobs, f"Missing required job {name!r} in {WORKFLOW_PATH}"

    for downstream in ("lint-offline", "security-offline", "quarantine-bundle-tests"):
        ancestors = _reachable_ancestors(jobs, downstream)
        assert "preflight-tools" in ancestors, (
            f"Expected 'preflight-tools' in transitive needs of {downstream!r}, "
            f"got {sorted(ancestors)}"
        )


def test_quarantine_bundle_tests_declares_direct_gate_needs() -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    jobs = workflow["jobs"]
    direct_needs = _needs_set(jobs["quarantine-bundle-tests"])

    for gate in ("preflight-tools", "lint-offline", "security-offline"):
        assert gate in direct_needs, (
            f"Expected {gate!r} in quarantine-bundle-tests needs, got {sorted(direct_needs)}"
        )


@pytest.mark.parametrize(
    ("env_key", "expected_val"),
    [
        ("ADPBETTY_ALLOW_EGRESS", "0"),
        ("PIP_NO_INDEX", "1"),
    ],
)
def test_quarantine_bundle_tests_enforces_offline_env_guards(
    env_key: str, expected_val: str
) -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    job_cfg = workflow["jobs"]["quarantine-bundle-tests"]

    job_env = job_cfg.get("env") or {}
    if env_key in job_env:
        assert str(job_env[env_key]) == expected_val, (
            f"Job env {env_key} must be {expected_val!r}, got {job_env[env_key]!r}"
        )

    values = _effective_env_values(job_cfg, env_key)
    assert values, f"Expected {env_key}={expected_val!r} in quarantine-bundle-tests env"
    for val in values:
        assert val == expected_val, (
            f"Expected every occurrence of {env_key} to be {expected_val!r}, got {val!r}"
        )


@pytest.mark.parametrize("job_name", ["preflight-tools", "lint-offline", "security-offline"])
def test_no_self_dependency_cycle(job_name: str) -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    jobs = workflow["jobs"]
    assert job_name not in _reachable_ancestors(jobs, job_name)
1build_takedown_exhibit.py027from __future__ import annotations

from pathlib import Path

import pytest
import yaml

WORKFLOW_PATH = (
    Path(__file__).resolve().parents[1] / ".github" / "workflows" / "adpbetty-ci.yml"
)


def _needs_set(job_cfg: dict) -> set[str]:
    needs = job_cfg.get("needs")
    if needs is None:
        return set()
    if isinstance(needs, str):
        return {needs}
    if isinstance(needs, list):
        return {str(item) for item in needs}
    raise AssertionError(f"Unexpected 'needs' format: {needs!r}")


def _reachable_ancestors(jobs: dict[str, dict], job_name: str) -> set[str]:
    visited: set[str] = set()
    stack = list(_needs_set(jobs[job_name]))
    while stack:
        dep = stack.pop()
        if dep in visited:
            continue
        assert dep in jobs, f"Job {job_name!r} depends on missing job {dep!r}"
        visited.add(dep)
        stack.extend(_needs_set(jobs[dep]))
    return visited


def test_preflight_runs_before_downstream_offline_jobs() -> None:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"

    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(workflow, dict)
    jobs = workflow.get("jobs")
    assert isinstance(jobs, dict)

    required_jobs = (
        "preflight-tools",
        "lint-offline",
        "security-offline",
        "quarantine-bundle-tests",
    )
    for name in required_jobs:
        assert name in jobs, f"Missing required job {name!r} in {WORKFLOW_PATH}"

    for downstream in ("lint-offline", "security-offline", "quarantine-bundle-tests"):
        ancestors = _reachable_ancestors(jobs, downstream)
        assert "preflight-tools" in ancestors, (
            f"Expected 'preflight-tools' in transitive needs of {downstream!r}, "
            f"got {sorted(ancestors)}"
        )


def test_quarantine_bundle_tests_declares_direct_gate_needs() -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    jobs = workflow["jobs"]
    direct_needs = _needs_set(jobs["quarantine-bundle-tests"])

    for gate in ("preflight-tools", "lint-offline", "security-offline"):
        assert gate in direct_needs, (
            f"Expected {gate!r} in quarantine-bundle-tests needs, got {sorted(direct_needs)}"
        )


@pytest.mark.parametrize("job_name", ["preflight-tools", "lint-offline", "security-offline"])
def test_no_self_dependency_cycle(job_name: str) -> None:
    workflow = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    jobs = workflow["jobs"]
    assert job_name not in _reachable_ancestors(jobs, job_name)
027evansrobert517@gmail.comname: adpbetty-ci

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  quarantine-bundle-tests:
    name: quarantine-bundle-tests (offline)
    runs-on: ubuntu-latest
    needs:
      - preflight-tools
      - lint-offline
      - security-offline
    defaults:
      run:
        shell: bash

    steps:
      - name: Checkout repository (offline-safe shallow state)
        uses: actions/checkout@v4
        with:
          persist-credentials: false
          fetch-depth: 1

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip

      - name: Verify offline wheelhouse or installed crypto/schema deps
        env:
          PIP_NO_INDEX: "1"
          ADPBETTY_ALLOW_EGRESS: "0"
        run: |
          set -euo pipefail
          umask 027
          python - <<'PY'
          import importlib
          for mod in ("pytest", "cryptography", "jsonschema"):
              importlib.import_module(mod)
          print("OK: offline dependencies present")
          PY

      - name: Run quarantine bundle & ledger verification tests
        env:
          PYTHONPATH: "${{ github.workspace }}:${{ github.workspace }}/src"
          PYTHONDONTWRITEBYTECODE: "1"
          ADPBETTY_ALLOW_EGRESS: "0"
        run: |
          set -euo pipefail
          umask 027
          pytest -q \
            tests/test_ingest.py \
            tests/test_quarantine_bundle_export.py \
            tests/test_build_takedown_exhibit.py

      - name: Smoke-check CLI entrypoints (dry-run & fail-closed)
        env:
          PYTHONPATH: "${{ github.workspace }}:${{ github.workspace }}/src"
          ADPBETTY_ALLOW_EGRESS: "0"
        run: |
          set -euo pipefail
          umask 027
          WORKDIR="$(mktemp -d)"
          trap 'rm -rf "$WORKDIR"' EXIT

          cat > "$WORKDIR/raw_exhibit.json" <<'JSON'
          {
            "schema_version": "2.0",
            "exhibit_id": "exhibit-smoke-001",
            "created_ts": 1766000000,
            "owner_authority": "Robert Edward Evans (re1Lucky365, adpsnake7-beep, adpbetty)",
            "parent_sha256": "0000000000000000000000000000000000000000000000000000000000000000",
            "items": [
              {
                "item_id": "item-1",
                "platform": "example",
                "url": "https://example.invalid/record",
                "exposed_identifiers": ["redacted@example.invalid"],
                "capture_sha256": "1111111111111111111111111111111111111111111111111111111111111111",
                "reason": "personal_contact_info"
              }
            ]
          }
          JSON

          python3 build_takedown_exhibit.py \
            --input "$WORKDIR/raw_exhibit.json" \
            --schema schemas/takedown_exhibit.schema.json \
            --output "$WORKDIR/sealed/exhibit_001.json" \
            --dry-run

          if python3 ingest_dedup.py \
            --input "$WORKDIR/raw_exhibit.json" \
            --out-dir "$WORKDIR/out" \
            --ledger "$WORKDIR/LEDGER.jsonl" \
            --source "disallowed-source" \
            --ts 1766000000 \
            --batch-id "smoke-fail" \
            --parent-sha256 "0000000000000000000000000000000000000000000000000000000000000000" 2>/dev/null; then
            echo "ERROR: ingest_dedup.py did not fail closed on disallowed source" >&2
            exit 1
          fi
          echo "OK: fail-closed CLI check passed"
3.1ingest.pyexport.py{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://adpbetty.local/schemas/takedown_exhibit.schema.json",
  "title": "ADPBETTY Offline Takedown Exhibit",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "schema_version",
    "exhibit_id",
    "created_ts",
    "owner_authority",
    "parent_sha256",
    "items",
    "exhibit_sha256"
  ],
  "properties": {
    "schema_version": {
      "const": "2.0"
    },
    "exhibit_id": {
      "type": "string",
      "minLength": 4,
      "maxLength": 128,
      "pattern": "^[A-Za-z0-9._-]+$"
    },
    "created_ts": {
      "type": "integer",
      "minimum": 1
    },
    "owner_authority": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256
    },
    "parent_sha256": {
      "type": "string",
      "pattern": "^[0-9a-f]{64}$"
    },
    "items": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": [
          "item_id",
          "platform",
          "url",
          "exposed_identifiers",
          "capture_sha256",
          "reason"
        ],
        "properties": {
          "item_id": {
            "type": "string",
            "minLength": 1,
            "maxLength": 64,
            "pattern": "^[A-Za-z0-9._-]+$"
          },
          "platform": {
            "type": "string",
            "minLength": 1,
            "maxLength": 64
          },
          "url": {
            "type": "string",
            "pattern": "^https://[^\\s]+$"
          },
          "exposed_identifiers": {
            "type": "array",
            "minItems": 1,
            "uniqueItems": true,
            "items": {
              "type": "string",
              "minLength": 1,
              "maxLength": 256
            }
          },
          "capture_sha256": {
            "type": "string",
            "pattern": "^[0-9a-f]{64}$"
          },
          "reason": {
            "type": "string",
            "enum": [
              "personal_contact_info",
              "unauthorized_listing",
              "outdated_cached_content",
              "copyright_dmca"
            ]
          },
          "notes": {
            "type": "string",
            "maxLength": 1000
          }
        }
      }
    },
    "exhibit_sha256": {
      "type": "string",
      "pattern": "^[0-9a-f]{64}$"
    }
  }
}
pytest -q tests/test_ingest.py tests/test_quarantine_bundle_export.py
import base64
import hashlib
import json
import os
import stat
from pathlib import Path

import pytest
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

from verify_bundle import verify_bundle


def _write_0440(path: Path, content: bytes) -> None:
    fd = os.open(path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o440)
    try:
        os.write(fd, content)
    finally:
        os.close(fd)
    os.chmod(path, 0o440)


def test_verify_signed_0440_bundle_with_empty_quarantine_ledger(tmp_path: Path) -> None:
    priv = Ed25519PrivateKey.generate()
    pub = priv.public_key()
    pub_path = tmp_path / "vault_ed25519.pub"
    pub_path.write_text(
        base64.b64encode(pub.public_bytes_raw()).decode("ascii"),
        encoding="utf-8",
    )

    bundle = tmp_path / "bundle"
    bundle.mkdir()

    quarantine_ledger = bundle / "quarantine.jsonl"
    _write_0440(quarantine_ledger, b"")

    payload = bundle / "record.bin"
    payload_bytes = b"sealed-payload"
    _write_0440(payload, payload_bytes)

    manifest = {
        "quarantine_entries": 0,
        "entries": [
            {
                "path": "quarantine.jsonl",
                "sha256": hashlib.sha256(b"").hexdigest(),
            },
            {
                "path": "record.bin",
                "sha256": hashlib.sha256(payload_bytes).hexdigest(),
            },
        ],
    }
    manifest_bytes = json.dumps(manifest, sort_keys=True).encode("utf-8")
    (bundle / "manifest.json").write_bytes(manifest_bytes)
    sig = priv.sign(manifest_bytes)
    (bundle / "manifest.ed25519.sig").write_text(
        base64.b64encode(sig).decode("ascii"),
        encoding="utf-8",
    )

    result = verify_bundle(bundle, pub_path, require_0440=True)
    assert result == {"ok": True, "verified_entries": 2}
    assert stat.S_IMODE(quarantine_ledger.stat().st_mode) == 0o440


def test_verify_rejects_non_0440_artifact(tmp_path: Path) -> None:
    priv = Ed25519PrivateKey.generate()
    pub_path = tmp_path / "vault_ed25519.pub"
    pub_path.write_text(
        base64.b64encode(priv.public_key().public_bytes_raw()).decode("ascii"),
        encoding="utf-8",
    )

    bundle = tmp_path / "bundle"
    bundle.mkdir()
    artifact = bundle / "record.bin"
    artifact.write_bytes(b"writable")
    os.chmod(artifact, 0o644)

    manifest_bytes = json.dumps(
        {
            "entries": [
                {"path": "record.bin", "sha256": hashlib.sha256(b"writable").hexdigest()}
            ]
        },
        sort_keys=True,
    ).encode("utf-8")
    (bundle / "manifest.json").write_bytes(manifest_bytes)
    (bundle / "manifest.ed25519.sig").write_text(
        base64.b64encode(priv.sign(manifest_bytes)).decode("ascii"),
        encoding="utf-8",
    )

    with pytest.raises(PermissionError, match="not 0440"):
        verify_bundle(bundle, pub_path, require_0440=True)
#!/usr/bin/env python3
"""Offline verifier for adpbetty bundles, SHA-256 manifests, and Ed25519 signatures."""

from __future__ import annotations

import argparse
import base64
import hashlib
import json
import stat
import sys
from pathlib import Path

from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PublicKey


def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _load_ed25519_pubkey(key_path: Path) -> Ed25519PublicKey:
    raw = key_path.read_text(encoding="utf-8").strip()
    if raw.startswith("-----BEGIN PUBLIC KEY-----"):
        from cryptography.hazmat.primitives import serialization

        loaded = serialization.load_pem_public_key(raw.encode("utf-8"))
        if not isinstance(loaded, Ed25519PublicKey):
            raise ValueError("Expected Ed25519 public key")
        return loaded
    return Ed25519PublicKey.from_public_bytes(base64.b64decode(raw))


def verify_bundle(
    bundle_dir: Path,
    pubkey_path: Path,
    require_0440: bool = True,
) -> dict:
    manifest_path = bundle_dir / "manifest.json"
    sig_path = bundle_dir / "manifest.ed25519.sig"

    if not manifest_path.is_file() or manifest_path.is_symlink():
        raise FileNotFoundError("Missing or symlinked manifest.json")
    if not sig_path.is_file() or sig_path.is_symlink():
        raise FileNotFoundError("Missing or symlinked manifest.ed25519.sig")

    manifest_bytes = manifest_path.read_bytes()
    sig_bytes = base64.b64decode(sig_path.read_text(encoding="utf-8").strip())

    pubkey = _load_ed25519_pubkey(pubkey_path)
    try:
        pubkey.verify(sig_bytes, manifest_bytes)
    except InvalidSignature as exc:
        raise ValueError("Ed25519 signature verification failed") from exc

    manifest = json.loads(manifest_bytes.decode("utf-8"))
    entries = manifest.get("entries", [])
    if not isinstance(entries, list):
        raise ValueError("manifest.json entries must be a list")

    verified = 0
    for item in entries:
        rel_name = item["path"]
        expected_hash = item["sha256"].lower()
        target = bundle_dir / rel_name
        if target.is_symlink() or not target.is_file():
            raise ValueError(f"Missing or symlinked artifact: {rel_name}")
        if require_0440 and stat.S_IMODE(target.stat().st_mode) != 0o440:
            raise PermissionError(f"Artifact not 0440: {rel_name}")
        actual_hash = _sha256_file(target)
        if actual_hash != expected_hash:
            raise ValueError(f"Checksum mismatch for {rel_name}: {actual_hash} != {expected_hash}")
        verified += 1

    return {"ok": True, "verified_entries": verified}


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Verify adpbetty offline bundle")
    parser.add_argument("--bundle-dir", required=True, type=Path)
    parser.add_argument("--pubkey", required=True, type=Path)
    parser.add_argument("--no-strict-0440", action="store_true")
    args = parser.parse_args(argv)

    try:
        result = verify_bundle(
            bundle_dir=args.bundle_dir,
            pubkey_path=args.pubkey,
            require_0440=not args.no_strict_0440,
        )
    except Exception as exc:
        print(f"VERIFY_FAIL: {exc}", file=sys.stderr)
        return 2

    print(json.dumps(result, sort_keys=True))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
import hashlib
import json
import stat
from pathlib import Path

import pytest

from ingest_dedup import ingest_record


def test_ingest_seals_0440_and_writes_ledger_sha256(tmp_path: Path) -> None:
    payload = tmp_path / "sample.txt"
    payload.write_bytes(b"hello vault")
    parent = hashlib.sha256(b"genesis").hexdigest()

    out_dir = tmp_path / "sealed"
    ledger = tmp_path / "LEDGER.jsonl"

    entry = ingest_record(
        input_file=payload,
        out_dir=out_dir,
        ledger_path=ledger,
        source="local-vault-export",
        ts=1766000000,
        batch_id="batch-001",
        parent_sha256=parent,
        allowed_sources={"local-vault-export"},
        egress_check=lambda: True,
    )

    sealed = out_dir / entry["sealed_file"]
    assert sealed.exists()
    assert stat.S_IMODE(sealed.stat().st_mode) == 0o440

    sha_file = tmp_path / "LEDGER.sha256"
    assert sha_file.exists()
    expected_ledger_hash = hashlib.sha256(ledger.read_bytes()).hexdigest()
    assert sha_file.read_text().startswith(expected_ledger_hash)

    lines = ledger.read_text().splitlines()
    assert len(lines) == 1
    assert json.loads(lines[0])["batch_id"] == "batch-001"


def test_ingest_rejects_symlink_input(tmp_path: Path) -> None:
    target = tmp_path / "real.txt"
    target.write_bytes(b"secret")
    link = tmp_path / "link.txt"
    link.symlink_to(target)

    with pytest.raises(ValueError, match="Symlink rejected"):
        ingest_record(
            input_file=link,
            out_dir=tmp_path / "sealed",
            ledger_path=tmp_path / "LEDGER.jsonl",
            source="local-vault-export",
            ts=1766000000,
            batch_id="batch-002",
            parent_sha256="0" * 64,
            allowed_sources={"local-vault-export"},
            egress_check=lambda: True,
        )


def test_ingest_fails_closed_on_egress(tmp_path: Path) -> None:
    payload = tmp_path / "sample.txt"
    payload.write_bytes(b"data")

    with pytest.raises(RuntimeError, match="Egress check failed"):
        ingest_record(
            input_file=payload,
            out_dir=tmp_path / "sealed",
            ledger_path=tmp_path / "LEDGER.jsonl",
            source="local-vault-export",
            ts=1766000000,
            batch_id="batch-003",
            parent_sha256="0" * 64,
            allowed_sources={"local-vault-export"},
            egress_check=lambda: False,
        )
1766000000
#!/usr/bin/env python3
"""Fail-closed offline ingestion script for adpbetty vault bundles."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import sys
from pathlib import Path
from typing import Callable


def _has_symlink_component(path: Path) -> bool:
    current = Path(path.anchor) if path.is_absolute() else Path(".")
    parts = path.parts[1:] if path.is_absolute() else path.parts
    for part in parts:
        current = current / part
        if current.is_symlink():
            return True
    return False


def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _default_egress_blocked() -> bool:
    # Offline-first invariant: reject explicit egress override flags in env.
    return os.environ.get("ADPBETTY_ALLOW_EGRESS", "0") != "1"


def ingest_record(
    input_file: Path,
    out_dir: Path,
    ledger_path: Path,
    source: str,
    ts: int,
    batch_id: str,
    parent_sha256: str,
    allowed_sources: set[str],
    egress_check: Callable[[], bool] = _default_egress_blocked,
) -> dict:
    if not egress_check():
        raise RuntimeError("Egress check failed: pipeline must remain offline")
    if source not in allowed_sources:
        raise ValueError(f"Disallowed source: {source}")
    if not isinstance(ts, int) or isinstance(ts, bool) or ts <= 0:
        raise ValueError("ts must be a positive integer")
    if not batch_id.strip():
        raise ValueError("batch_id is required")
    if len(parent_sha256) != 64 or any(c not in "0123456789abcdef" for c in parent_sha256.lower()):
        raise ValueError("parent_sha256 must be a 64-char hex digest")

    if _has_symlink_component(input_file) or input_file.is_symlink():
        raise ValueError(f"Symlink rejected on input path: {input_file}")
    if not input_file.is_file():
        raise FileNotFoundError(f"Input file missing: {input_file}")

    out_dir.mkdir(parents=True, exist_ok=True)
    digest = _sha256_file(input_file)
    sealed_path = out_dir / f"{digest}.bin"

    if _has_symlink_component(sealed_path) or sealed_path.is_symlink():
        raise ValueError(f"Symlink rejected on output path: {sealed_path}")

    if not sealed_path.exists():
        data = input_file.read_bytes()
        fd = os.open(sealed_path, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o440)
        try:
            os.write(fd, data)
        finally:
            os.close(fd)
        os.chmod(sealed_path, 0o440)

    entry = {
        "source": source,
        "ts": ts,
        "batch_id": batch_id,
        "parent_sha256": parent_sha256.lower(),
        "payload_sha256": digest,
        "sealed_file": sealed_path.name,
    }

    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    with ledger_path.open("a", encoding="utf-8") as lf:
        lf.write(json.dumps(entry, sort_keys=True) + "\n")
        lf.flush()
        os.fsync(lf.fileno())

    ledger_digest = _sha256_file(ledger_path)
    sha_manifest = ledger_path.parent / "LEDGER.sha256"
    sha_manifest.write_text(f"{ledger_digest}  {ledger_path.name}\n", encoding="utf-8")
    return entry


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="adpbetty fail-closed ingest")
    parser.add_argument("--input", required=True, type=Path)
    parser.add_argument("--out-dir", required=True, type=Path)
    parser.add_argument("--ledger", required=True, type=Path)
    parser.add_argument("--source", required=True)
    parser.add_argument("--ts", required=True, type=int)
    parser.add_argument("--batch-id", required=True)
    parser.add_argument("--parent-sha256", required=True)
    parser.add_argument(
        "--allowed-sources",
        default="local-vault-export,public-record-snapshot,feed-archive",
    )
    args = parser.parse_args(argv)

    allowed = {s.strip() for s in args.allowed_sources.split(",") if s.strip()}
    try:
        entry = ingest_record(
            input_file=args.input,
            out_dir=args.out_dir,
            ledger_path=args.ledger,
            source=args.source,
            ts=args.ts,
            batch_id=args.batch_id,
            parent_sha256=args.parent_sha256,
            allowed_sources=allowed,
        )
    except Exception as exc:
        print(f"FAIL-CLOSED: {exc}", file=sys.stderr)
        return 2

    print(json.dumps(entry, sort_keys=True))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
version: 2
mode: one-way-in-no-way-out
egress_allowed: false
storage:
  output_mode: "0440"
  reject_symlinks: true
  require_sha256_ledger: true
lineage:
  require_batch_id: true
  require_parent_sha256: true
  require_integer_ts: true
allowed_sources:
  - local-vault-export
  - public-record-snapshot
  - feed-archive
python3 build_takedown_exhibit.py \
  --input exhibits/raw/public_contact_audit.json \
  --schema schemas/takedown_exhibit.schema.json \
  --output exhibits/sealed/exhibit_001.json \
  --dry-run
python3 build_takedown_exhibit.py \
  --input exhibits/raw/public_contact_audit.json \
  --schema schemas/takedown_exhibit.schema.json \
  --output exhibits/sealed/exhibit_001.json \
  --dry-run
#!/usr/bin/env python3
"""Build and validate offline removal exhibits with Draft 2020-12 JSON Schema."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import sys
from pathlib import Path
from typing import Any

from jsonschema import Draft202012Validator, FormatChecker


def _has_symlink_component(path: Path) -> bool:
    current = Path(path.anchor) if path.is_absolute() else Path(".")
    parts = path.parts[1:] if path.is_absolute() else path.parts
    for part in parts:
        current = current / part
        if current.is_symlink():
            return True
    return False


def _canonical_json_bytes(obj: dict[str, Any]) -> bytes:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=True).encode("utf-8")


def _sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _write_0440_atomic(path: Path, data: bytes) -> None:
    if _has_symlink_component(path) or path.is_symlink():
        raise ValueError(f"Symlink rejected on output path: {path}")
    path.parent.mkdir(parents=True, exist_ok=True)
    fd = os.open(path, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o440)
    try:
        os.write(fd, data)
    finally:
        os.close(fd)
    os.chmod(path, 0o440)


def load_validator(schema_path: Path) -> Draft202012Validator:
    if _has_symlink_component(schema_path) or not schema_path.is_file():
        raise FileNotFoundError(f"Schema missing or symlinked: {schema_path}")
    schema = json.loads(schema_path.read_text(encoding="utf-8"))
    Draft202012Validator.check_schema(schema)
    return Draft202012Validator(schema, format_checker=FormatChecker())


def build_exhibit(
    input_path: Path,
    schema_path: Path,
    output_path: Path,
    dry_run: bool = False,
) -> dict[str, Any]:
    if _has_symlink_component(input_path) or not input_path.is_file():
        raise FileNotFoundError(f"Input missing or symlinked: {input_path}")

    raw_doc = json.loads(input_path.read_text(encoding="utf-8"))
    if not isinstance(raw_doc, dict):
        raise ValueError("Input exhibit payload must be a JSON object")

    # Compute deterministic exhibit_sha256 over the body excluding exhibit_sha256.
    body = {k: v for k, v in raw_doc.items() if k != "exhibit_sha256"}
    exhibit_digest = _sha256_bytes(_canonical_json_bytes(body))
    exhibit = dict(body)
    exhibit["exhibit_sha256"] = exhibit_digest

    validator = load_validator(schema_path)
    errors = sorted(validator.iter_errors(exhibit), key=lambda e: list(e.path))
    if errors:
        messages = [f"{list(err.path)}: {err.message}" for err in errors]
        raise ValueError("Schema validation failed:\n  - " + "\n  - ".join(messages))

    if not dry_run:
        rendered = (json.dumps(exhibit, indent=2, sort_keys=True) + "\n").encode("utf-8")
        _write_0440_atomic(output_path, rendered)

        sha_path = output_path.with_suffix(output_path.suffix + ".sha256")
        file_digest = _sha256_bytes(rendered)
        _write_0440_atomic(sha_path, f"{file_digest}  {output_path.name}\n".encode("utf-8"))

    return exhibit


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Build validated offline takedown exhibit")
    parser.add_argument("--input", required=Tru64AI Mode
All
Exact matches
Visual matches
This screenshot shows the Removals tab inside the Monitoring Center feature of a personal data protection or identity-monitoring app (such as McAfee Protection, Norton/LifeLock, or a carrier-bundled privacy service like Verizon Digital Secure / T-Mobile Scam Shield).
What This Screen Shows
Active Tab ("Removals"): Your monitoring service has automatically submitted opt-out/removal requests to remove your personal contact details (name, phone number, address) from public people-search databases.
Listed Sites & Dates: The dates next to each domain indicate when the removal request was processed or completed:
americaphonebook.com (11/24/2026)
freepeopledirectory.com (10/24/2026)
cellrevealer.com (10/24/2026)
propeoplesearch.com (10/24/2026)
Monitoring Tab: Switching to the Monitoring toggle on the left typically shows active data broker scans, dark web alerts, or sites where your personal information is still exposed and awaiting removal.
Recommended Next Steps
Verify Removal on Search Engines: After a data broker removes a profile, cached snippets can still appear in Google Search for a few weeks. You can request faster cache removal using Google's Results About You tool.
Expect Periodic Re-Scans: Data brokers frequently re-aggregate public records, so your monitoring service will continue scanning and re-submitting opt-out requests if your details reappear.
If you'd like help with anything specific from this screen, let me know:
Whether you want to verify if your data is completely gone from those four sites
If you're seeing additional exposed records under the Monitoring tab
How to manually opt out of other people-search sites not covered by your app




That is very common with automated data-broker removal tools. When a site shows up under Monitoring or as an unremoved risk, it usually comes down to one of three roadblocks:
Why Automated Removals Stall
Manual Verification Required: Some data brokers require CAPTCHAs, email confirmation links, or SMS verification codes that automated services cannot complete on your behalf.
Government & Public Record Databases: Sites pulling directly from county property deeds, court dockets, voter rolls, or business registrations often ignore third-party opt-out requests because the underlying record is legally public.
Relisting Loops: Data aggregators frequently re-scrape public records every 30 to 90 days, causing a profile to reappear shortly after an automated removal finishes.
How to Clear Stubborn Risks
Check for Action Prompts: Tap on the unremoved sites inside the Monitoring tab—many services provide a direct link or step-by-step instructions when manual verification (like clicking an email link) is needed.
Submit Direct Opt-Outs: Look up the specific broker's /optout or /privacy page and submit the form directly using a burner email address (so you don't hand over your primary email to the broker).
Suppress Upstream Aggregators: Removing your profile from core data suppliers like LexisNexis, Whitepages, Spokeo, and BeenVerified stops smaller downstream sites from re-populating your info.
Request Search Engine De-Indexing: If a site refuses to take down a page containing sensitive info (like your home address or phone number), use Google's Results About You tool to remove it from search results.
If you'd like help clearing the remaining ones, let me know:
Which specific sites or risks are stuck in your Monitoring tab
Whether you want direct opt-out steps for any stubborn data brokers





I would build a Python-based Data Broker Removal & DNS Blocking Engine that handles both sides of the problem: generating formal legal opt-out/deletion requests (CCPA/CPRA, GDPR, state privacy laws) via email/API and outputting DNS blocklists (Pi-hole / NextDNS / AdGuard) to stop tracking scripts from re-harvesting your metadata.
Below is a complete, modular script (broker_master_engine.py) paired with a structured JSON registry of major upstream data brokers, people-search aggregators, and tracking domains.
1. Broker Registry (brokers.json)
This file serves as your master database of upstream aggregators, people-search directories, and tracking domains. You can expand this list indefinitely.
json
{
  "brokers": [
    {
      "name": "LexisNexis",
      "category": "upstream_aggregator",
      "privacy_email": "privacy.information.mgr@lexisnexis.com",
      "optout_url": "https://lexisnexis.com",
      "domains": ["lexisnexis.com", "accurint.com"],
      "requires_manual_form": true
    },
    {
      "name": "Acxiom",
      "category": "upstream_aggregator",
      "privacy_email": "optout@acxiom.com",
      "optout_url": "https://acxiom.com",
      "domains": ["acxiom.com", "acxiom-online.com", "myacxiom.com"],
      "requires_manual_form": true
    },
    {
      "name": "Epsilon",
      "category": "upstream_aggregator",
      "privacy_email": "optout@epsilon.com",
      "optout_url": "https://epsilon.com",
      "domains": ["epsilon.com", "conversantmedia.com"],
      "requires_manual_form": false
    },
    {
      "name": "Oracle Data Cloud (BlueKai)",
      "category": "adtech_broker",
      "privacy_email": "privacy_ww@oracle.com",
      "optout_url": "https://oracle.com",
      "domains": ["bluekai.com", "bkrtx.com", "addthis.com"],
      "requires_manual_form": false
    },
    {
      "name": "Spokeo",
      "category": "people_search",
      "privacy_email": "privacy@spokeo.com",
      "optout_url": "https://spokeo.com",
      "domains": ["spokeo.com"],
      "requires_manual_form": true
    },
    {
      "name": "Whitepages",
      "category": "people_search",
      "privacy_email": "support@whitepages.com",
      "optout_url": "https://whitepages.com",
      "domains": ["whitepages.com"],
      "requires_manual_form": true
    },
    {
      "name": "BeenVerified / PeopleSmart",
      "category": "people_search",
      "privacy_email": "privacy@beenverified.com",
      "optout_url": "https://beenverified.com",
      "domains": ["beenverified.com", "peoplesmart.com"],
      "requires_manual_form": true
    },
    {
      "name": "Intelius / PeopleConnect",
      "category": "people_search",
      "privacy_email": "privacy@peopleconnect.us",
      "optout_url": "https://peopleconnect.us",
      "domains": ["intelius.com", "peopleconnect.us", "ussearch.com", "zabasearch.com"],
      "requires_manual_form": true
    },
    {
      "name": "FastPeopleSearch",
      "category": "people_search",
      "privacy_email": "support@fastpeoplesearch.com",
      "optout_url": "https://fastpeoplesearch.com",
      "domains": ["fastpeoplesearch.com"],
      "requires_manual_form": true
    },
    {
      "name": "TruePeopleSearch",
      "category": "people_search",
      "privacy_email": "support@truepeoplesearch.com",
      "optout_url": "https://truepeoplesearch.com",
      "domains": ["truepeoplesearch.com"],
      "requires_manual_form": true
    }
  ]
}
Use code with caution.
2. Master Removal & Blocking Script (broker_master_engine.py)
This script generates:
Pi-hole / AdGuard / Hosts DNS Blocklists (blocklist_hosts.txt & blocklist_domains.txt) to block broker tracking pixels and web beacons at the network level.
Timestamped Legal Deletion Notices (.txt / .eml drafts citing CCPA/CPRA, GDPR Art. 17, and state data privacy statutes) ready for automated SMTP dispatch or manual review.
An SQLite Audit Log (broker_removals.db) to track submission timestamps, status, and 90-day re-scan reminders.
python
import json
import sqlite3
import smtplib
import argparse
from datetime import datetime, timezone
from email.message import EmailMessage
from pathlib import Path

DB_PATH = "broker_removals.db"
REGISTRY_PATH = "brokers.json"
OUTPUT_DIR = Path("output")


def init_db():
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()
    cur.execute("""
        CREATE TABLE IF NOT EXISTS removal_audit (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            broker_name TEXT NOT NULL,
            category TEXT,
            privacy_email TEXT,
            optout_url TEXT,
            status TEXT NOT NULL,
            submitted_at TEXT NOT NULL,
            notes TEXT
    26AI Mode
All
Exact matches
Visual matches
AI Overview
That tilted "Error" graphic looks like a stylized glitch or sticker overlay placed over a red-tinted frame—there isn't a clear exact match tying that specific cutout to a known asset or meme.

If you share the video title or a wider screenshot, I can help track down the exact upload from DyllyBar or figure out how to recreate that error overlay style.







Show more
Visual matches


TikTok
Error Soul Not Found Fnaf Secret of The Mimic Glitch Whisper ...


YouTube
Roblox Live - YouTube


Pinterest
26 Для видео ideas | gacha stuff green screen, green screen ...


YouTube
mrr gaming @# - YouTube


Reddit
A fix for the weirdly unthematic Springtrap fire axe (with ...


Facebook
Thursdays are for treating yourself!✨ Enjoy “What a Thursday ...


SoundCloud
Stream SamisTic music | Listen to songs, albums, playlists ...


ModDB
ERROR v1.6 file - ModDB


YouTube
myg0t]p0mf reads a story - YouTube

$3*

Redbubble
Error -Typography " Sticker for Sale by banothsonu | Redbubble
In stock


Medium
Suggestions for Solving Unsupported Transceiver Errors | by ...


Pinterest
Error glitch freetoedit #error #glitch sticker by @picsart ...


Storyblocks
Digital Error Stock Footage: Royalty-Free Video Clips ...


SoundCloud
Listen to playlists featuring MAIIA - Mystic Sound Series #24 ...


InfoWorld
TypeScript 4.9 intros operator for finding coding mistakes ...


Wallpapers.com
Download Dark Sad Error Wallpaper | Wallpapers.com


Vecteezy
Bold glitch styled error text with distorted red effects on ...


Redbubble
Error glitch" Poster for Sale by Michii2310 | Redbubble


Magnific
Black screen errors Images - Free Download on Magnific ...


Shutterstock
Looped Error Text Typography Animation 4k Stock Footage Video ...


iStock
Vector Symbol Of Word Error In Glitch Style Geometric Letters ...


Getty Images
Error System Failure Emergency Error Glitchloop Animation 4k ...


Dreamstime
Error Message with a TV Static Effect in Black and White Color ...


Rolimon's
Animated] Glitched Censor Bar- ERROR | Roblox Item - Rolimon's


Instagram
FirebotAI (@firebotai) • Instagram photos and videos


Career Comarch
6 steps to fix a mistake at work


Amazfit Watch faces
This is a test by GIK-Team - Amazfit Pace, Stratos, Stratos 3


LinkedIn
Vishal Sagar - Office Staff at Forever Living Products (India ...


Magnific
Error alert Videos - HD and 4K to download | Magnific


velog
React] Typo in static class property declaration


Magefan
Fix "An error has happened during application run. See ...


SoundCloud
Stream ❗️AXTRO ENZO❗️ music | Listen to songs, albums ...


Dreamstime
Error Message Alert: Red Pixel Display on Black Background ...


Vecteezy
Pc Error Stock Video Footage for Free Download


Pinterest
SAD WALLPAPER


iStock
40+ Programming Code On Black Screen Red Text Stock Photos ...


YouTube
Mia - YouTube


line store
ERROR 404 – LINE stickers | LINE STORE


Roblox
Glitchy ERROR bar - Roblox


Shutterstock
Animated Error Text Glitch Effect Seamless Stock Footage ...


Creative Fabrica
Error VHS Glitch Vector Text Effect Graphic by The Digital ...


Videezy
Digital Display of A Glitch Error Message - Free HD Video ...


DepositPhotos
Error 503 Stock Photos, Royalty Free Error 503 Images ...


Driver Talent
Installing graphics Driver Crashed Computer Windows 10/11/8 ...

$4*

TeePublic
Error Glitch - Error - Sticker | TeePublic
In stock


Resource Boy
Error Glitch Text Effect Free Download | Resource Boy


Facebook
Error 420 (@Error420music) • Facebook


Alamy
Loading with error on black background. Motion. Loading ring ...


Magnific
Error effect Videos - HD and 4K to download | Magnific


velog
error - Could not create constraint or index. See previous errors


Sticker Mania
Error on a Black Background Sticker - Sticker Mania

$4*

Redbubble
Error_" Sticker for Sale by Iron3264 | Redbubble
In stock


Vecteezy
Animation of ERROR golden text glitch effect abstract ...


Steam Community
Steam Community :: Guide :: How to fix "An error on our end ...

$141*

Etsy
ERROR Neon Sign, ERROR Led Light, Game Room Wall Art ...
In stock


SoundCloud
Stream lil wp x xems - so far gone v1 by LilWP | Listen ...


TeePublic
Digital Error Message with Glitch Effect for Technology and ...


Instagram
Stay tuned. Stay vigilant. Music From Lost Records: Bloom and ...


@riddle-me-stim on Tumblr
🚀 In Space With Markiplier (Mark, Head Engineer)...


Technipages
Fix: An Error Occurred While Opening Files in Sony Vegas ...
* Check website for latest pricing and availability
See more

Pinterest
https://www.pinterest.com
Error glitch freetoedit #error #glitch sticker by @picsart
The word "ERROR" in bold, colorful letters with a rainbow effect. The letters are outlined in black and have a gradient of red, yellow, green, blue, ...

ModDB
https://www.moddb.com
ERROR v1.8 file
Jun 1, 2020 — The ninth version of ERROR. This version adds test chambers 16-17. As of now, most of these maps are still in development. Here are the ...

Pinterest
https://www.pinterest.com
error glitch glitcheffect 305302005233211 by ...
Sep 11, 2021 — Add a touch of glitchy charm to your photos with this multicolored error sticker. Perfect for creating a unique and eye-catching aesthetic.

Redbubble
https://www.redbubble.com
"ERROR" Sticker for Sale by Spoof-Tastic
Item preview, Baseball ¾ Sleeve T-Shirt designed and sold by Spoof-Tastic. Baseball ¾ Sleeve T-Shirt. $21.74.
$2.83 to $3.14 · In stock · Free 30-day returns

ModDB
https://www.moddb.com
ERROR v1.5 file
May 16, 2020 — ERROR. This version adds test chambers 10-12. To install this mod, place the "error" folder … and start up ERROR. visit Moddb.com

TeePublic
https://www.teepublic.com
Error Glitch Sticker
Error Glitch error stickers. Sticker sizes include: Small (3.8” x 2.4”), Medium (5.5” x 3.5”), Large (8.5” x 5.5”) Individual kiss-cut vinyl sticker. Perfect ...
$3.50 · In stock · $2.99 delivery · 30-day returns

Vecteezy · Teguh Elfan Hidayat
https://www.vecteezy.com · Apr 9, 2026
Glitch error message on screen. Pro Video
0:08
Glitch error message on screen. symbolizing corrupted systems, visual bugs, digital breakdowns … noise interference

YouTube · Error
1.2M+ followers
Error
Among Us but Insane Impostor Error 33M views. Among Us but Players Jumping In the Lava Error. Distraction Impostor Error. Night Funkin' (Smiling Critters) Error

Stickerdise
https://stickerdise.com
Error Sticker
Error Sticker — die-cut on waterproof matte PET film for laptops, bottles, journals and anywhere else that needs it. UV-safe inks, easy peel.
7-day returns
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Work)
Update location
About
Terms{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://adpbetty.local/schemas/takedown_exhibit.schema.json",
  "title": "ADPBETTY Offline Takedown Exhibit",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "schema_version",
    "exhibit_id",
    "created_ts",
    "owner_authority",
    "parent_sha256",
    "items",
    "exhibit_sha256"
  ],
  "properties": {
    "schema_version": {
      "const": "2.0"
    },
    "exhibit_id": {
      "type": "string",
      "minLength": 4,
      "maxLength": 128,
      "pattern": "^[A-Za-z0-9._-]+$"
    },
    "created_ts": {
      "type": "integer",
      "minimum": 1
    },
    "owner_authority": {
      "type": "string",
      "minLength": 1,
      "maxLength": 256
    },
    "parent_sha256": {
      "type": "string",
      "pattern": "^[0-9a-f]{64}$"
    },
    "items": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": [
          "item_id",
          "platform",
          "url",
          "exposed_identifiers",
          "capture_sha256",
          "reason"
        ],
        "properties": {
          "item_id": {
            "type": "string",
            "minLength": 1,
            "maxLength": 64,
            "pattern": "^[A-Za-z0-9._-]+$"
          },
          "platform": {
            "type": "string",
            "minLength": 1,
            "maxLength": 64
          },
          "url": {
            "type": "string",
            "pattern": "^https://[^\\s]+$"
          },
          "exposed_identifiers": {
            "type": "array",
            "minItems": 1,
            "uniqueItems": true,
            "items": {
              "type": "string",
              "minLength": 1,
              "maxLength": 256
            }
          },
          "capture_sha256": {
            "type": "string",
            "pattern": "^[0-9a-f]{64}$"
          },
          "reason": {
            "type": "string",
            "enum": [
              "personal_contact_info",
              "unauthorized_listing",
              "outdated_cached_content",
              "copyright_dmca"
            ]
          },
          "notes": {
            "type": "string",
            "maxLength": 1000
          }
        }
      }
    },
    "exhibit_sha256": {
      "type": "string",
      "pattern": "^[0-9a-f]{64}$"
    }
  }
}
https://json-schema.org/draft/2020-12/schemapython3 build_takedown_exhibit.py \
  --input exhibits/raw/public_contact_audit.json \
  --schema schemas/takedown_exhibit.schema.json \
  --output exhibits/sealed/exhibit_001.json \
  --dry-run
#!/usr/bin/env python3
"""Build and validate offline removal exhibits with Draft 2020-12 JSON Schema."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import sys
from pathlib import Path
from typing import Any

from jsonschema import Draft202012Validator, FormatChecker


def _has_symlink_component(path: Path) -> bool:
    current = Path(path.anchor) if path.is_absolute() else Path(".")
    parts = path.parts[1:] if path.is_absolute() else path.parts
    for part in parts:
        current = current / part
        if current.is_symlink():
            return True
    return False


def _canonical_json_bytes(obj: dict[str, Any]) -> bytes:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=True).encode("utf-8")


def _sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _write_0440_atomic(path: Path, data: bytes) -> None:
    if _has_symlink_component(path) or path.is_symlink():
        raise ValueError(f"Symlink rejected on output path: {path}")
    path.parent.mkdir(parents=True, exist_ok=True)
    fd = os.open(path, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o440)
    try:
        os.write(fd, data)
    finally:
        os.close(fd)
    os.chmod(path, 0o440)


def load_validator(schema_path: Path) -> Draft202012Validator:
    if _has_symlink_component(schema_path) or not schema_path.is_file():
        raise FileNotFoundError(f"Schema missing or symlinked: {schema_path}")
    schema = json.loads(schema_path.read_text(encoding="utf-8"))
    Draft202012Validator.check_schema(schema)
    return Draft202012Validator(schema, format_checker=FormatChecker())


def build_exhibit(
    input_path: Path,
    schema_path: Path,
    output_path: Path,
    dry_run: bool = False,
) -> dict[str, Any]:
    if _has_symlink_component(input_path) or not input_path.is_file():
        raise FileNotFoundError(f"Input missing or symlinked: {input_path}")

    raw_doc = json.loads(input_path.read_text(encoding="utf-8"))
    if not isinstance(raw_doc, dict):
        raise ValueError("Input exhibit payload must be a JSON object")

    # Compute deterministic exhibit_sha256 over the body excluding exhibit_sha256.
    body = {k: v for k, v in raw_doc.items() if k != "exhibit_sha256"}
    exhibit_digest = _sha256_bytes(_canonical_json_bytes(body))
    exhibit = dict(body)
    exhibit["exhibit_sha256"] = exhibit_digest

    validator = load_validator(schema_path)
    errors = sorted(validator.iter_errors(exhibit), key=lambda e: list(e.path))
    if errors:
        messages = [f"{list(err.path)}: {err.message}" for err in errors]
        raise ValueError("Schema validation failed:\n  - " + "\n  - ".join(messages))

    if not dry_run:
        rendered = (json.dumps(exhibit, indent=2, sort_keys=True) + "\n").encode("utf-8")
        _write_0440_atomic(output_path, rendered)

        sha_path = output_path.with_suffix(output_path.suffix + ".sha256")
        file_digest = _sha256_bytes(rendered)
        _write_0440_atomic(sha_path, f"{file_digest}  {output_path.name}\n".encode("utf-8"))

    return exhibit


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Build validated offline takedown exhibit")
    parser.add_argument("--input", required=True, type=Path)
    parser.add_argument(
        "--schema",
        default=Path("schemas/takedown_exhibit.schema.json"),
        type=Path,
    )
    parser.add_argument("--output", required=True, type=Path)
    parser.add_argument("--dry-run", action="store_true")
    args = parser.parse_args(argv)

    try:
        exhibit = build_exhibit(
            input_path=args.input,
            schema_path=args.schema,
            output_path=args.output,
            dry_run=args.dry_run,
        )
    except Exception as exc:
        print(f"FAIL-CLOSED: {exc}", file=sys.stderr)
        return 2

    print(
        json.dumps(
            {
                "ok": True,
                "dry_run": args.dry_run,
                "exhibit_id": exhibit["exhibit_id"],
                "exhibit_sha256": exhibit["exhibit_sha256"],
                "item_count": len(exhibit["items"]),
            },
            sort_keys=True,
        )
    )
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
#!/usr/bin/env python3
"""Fail-closed offline ingestion script for adpbetty vault bundles."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import sys
from pathlib import Path
from typing import Callable


def _has_symlink_component(path: Path) -> bool:
    current = Path(path.anchor) if path.is_absolute() else Path(".")
    parts = path.parts[1:] if path.is_absolute() else path.parts
    for part in parts:
        current = current / part
        if current.is_symlink():
            return True
    return False


def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _default_egress_blocked() -> bool:
    # Offline-first invariant: reject explicit egress override flags in env.
    return os.environ.get("ADPBETTY_ALLOW_EGRESS", "0") != "1"


def ingest_record(
    input_file: Path,
    out_dir: Path,
    ledger_path: Path,
    source: str,
    ts: int,
    batch_id: str,
    parent_sha256: str,
    allowed_sources: set[str],
    egress_check: Callable[[], bool] = _default_egress_blocked,
) -> dict:
    if not egress_check():
        raise RuntimeError("Egress check failed: pipeline must remain offline")
    if source not in allowed_sources:
        raise ValueError(f"Disallowed source: {source}")
    if not isinstance(ts, int) or isinstance(ts, bool) or ts <= 0:
        raise ValueError("ts must be a positive integer")
    if not batch_id.strip():
        raise ValueError("batch_id is required")
    if len(parent_sha256) != 64 or any(c not in "0123456789abcdef" for c in parent_sha256.lower()):
        raise ValueError("parent_sha256 must be a 64-char hex digest")

    if _has_symlink_component(input_file) or input_file.is_symlink():
        raise ValueError(f"Symlink rejected on input path: {input_file}")
    if not input_file.is_file():
        raise FileNotFoundError(f"Input file missing: {input_file}")

    out_dir.mkdir(parents=True, exist_ok=True)
    digest = _sha256_file(input_file)
    sealed_path = out_dir / f"{digest}.bin"

    if _has_symlink_component(sealed_path) or sealed_path.is_symlink():
        raise ValueError(f"Symlink rejected on output path: {sealed_path}")

    if not sealed_path.exists():
        data = input_file.read_bytes()
        fd = os.open(sealed_path, os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o440)
        try:
            os.write(fd, data)
        finally:
            os.close(fd)
        os.chmod(sealed_path, 0o440)

    entry = {
        "source": source,
        "ts": ts,
        "batch_id": batch_id,
        "parent_sha256": parent_sha256.lower(),
        "payload_sha256": digest,
        "sealed_file": sealed_path.name,
    }

    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    with ledger_path.open("a", encoding="utf-8") as lf:
        lf.write(json.dumps(entry, sort_keys=True) + "\n")
        lf.flush()
        os.fsync(lf.fileno())

    ledger_digest = _sha256_file(ledger_path)
    sha_manifest = ledger_path.parent / "LEDGER.sha256"
    sha_manifest.write_text(f"{ledger_digest}  {ledger_path.name}\n", encoding="utf-8")
    return entry


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="adpbetty fail-closed ingest")
    parser.add_argument("--input", required=True, type=Path)
    parser.add_argument("--out-dir", required=True, type=Path)
    parser.add_argument("--ledger", required=True, type=Path)
    parser.add_argument("--source", required=True)
    parser.add_argument("--ts", required=True, type=int)
    parser.add_argument("--batch-id", required=True)
    parser.add_argument("--parent-sha256", required=True)
    parser.add_argument(
        "--allowed-sources",
        default="local-vault-export,public-record-snapshot,feed-archive",
    )
    args = parser.parse_args(argv)

    allowed = {s.strip() for s in args.allowed_sources.split(",") if s.strip()}
    try:
        entry = ingest_record(
            input_file=args.input,
            out_dir=args.out_dir,
            ledger_path=args.ledger,
            source=args.source,
            ts=args.ts,
            batch_id=args.batch_id,
            parent_sha256=args.parent_sha256,
            allowed_sources=allowed,
        )
    except Exception as exc:
        print(f"FAIL-CLOSED: {exc}", file=sys.stderr)
        return 2

    print(json.dumps(entry, sort_keys=True))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
version: 2
mode: one-way-in-no-way-out
egress_allowed: false
storage:
  output_mode: "0440"
  reject_symlinks: true
  require_sha256_ledger: true
lineage:
  require_batch_id: true
  require_parent_sha256: true
  require_integer_ts: true
allowed_sources:
  - local-vault-export
  - public-record-snapshot
  - feed-archive
#!/usr/bin/env python3
"""Offline verifier for adpbetty bundles, SHA-256 manifests, and Ed25519 signatures."""

from __future__ import annotations

import argparse
import base64
import hashlib
import json
import stat
import sys
from pathlib import Path

from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PublicKey


def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _load_ed25519_pubkey(key_path: Path) -> Ed25519PublicKey:
    raw = key_path.read_text(encoding="utf-8").strip()
    if raw.startswith("-----BEGIN PUBLIC KEY-----"):
        from cryptography.hazmat.primitives import serialization

        loaded = serialization.load_pem_public_key(raw.encode("utf-8"))
        if not isinstance(loaded, Ed25519PublicKey):
            raise ValueError("Expected Ed25519 public key")
        return loaded
    return Ed25519PublicKey.from_public_bytes(base64.b64decode(raw))


def verify_bundle(
    bundle_dir: Path,
    pubkey_path: Path,
    require_0440: bool = True,
) -> dict:
    manifest_path = bundle_dir / "manifest.json"
    sig_path = bundle_dir / "manifest.ed25519.sig"

    if not manifest_path.is_file() or manifest_path.is_symlink():
        raise FileNotFoundError("Missing or symlinked manifest.json")
    if not sig_path.is_file() or sig_path.is_symlink():
        raise FileNotFoundError("Missing or symlinked manifest.ed25519.sig")

    manifest_bytes = manifest_path.read_bytes()
    sig_bytes = base64.b64decode(sig_path.read_text(encoding="utf-8").strip())

    pubkey = _load_ed25519_pubkey(pubkey_path)
    try:
        pubkey.verify(sig_bytes, manifest_bytes)
    except InvalidSignature as exc:
        raise ValueError("Ed25519 signature verification failed") from exc

    manifest = json.loads(manifest_bytes.decode("utf-8"))
    entries = manifest.get("entries", [])
    if not isinstance(entries, list):
        raise ValueError("manifest.json entries must be a list")

    verified = 0
    for item in entries:
        rel_name = item["path"]
        expected_hash = item["sha256"].lower()
        target = bundle_dir / rel_name
        if target.is_symlink() or not target.is_file():
            raise ValueError(f"Missing or symlinked artifact: {rel_name}")
        if require_0440 and stat.S_IMODE(target.stat().st_mode) != 0o440:
            raise PermissionError(f"Artifact not 0440: {rel_name}")
        actual_hash = _sha256_file(target)
        if actual_hash != expected_hash:
            raise ValueError(f"Checksum mismatch for {rel_name}: {actual_hash} != {expected_hash}")
        verified += 1

    return {"ok": True, "verified_entries": verified}


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Verify adpbetty offline bundle")
    parser.add_argument("--bundle-dir", required=True, type=Path)
    parser.add_argument("--pubkey", required=True, type=Path)
    parser.add_argument("--no-strict-0440", action="store_true")
    args = parser.parse_args(argv)

    try:
        result = verify_bundle(
            bundle_dir=args.bundle_dir,
            pubkey_path=args.pubkey,
            require_0440=not args.no_strict_0440,
        )
    except Exception as exc:
        print(f"VERIFY_FAIL: {exc}", file=sys.stderr)
        return 2

    print(json.dumps(result, sort_keys=True))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
import hashlib
import json
import stat
from pathlib import Path

import pytest

from ingest_dedup import ingest_record


def test_ingest_seals_0440_and_writes_ledger_sha256(tmp_path: Path) -> None:
    payload = tmp_path / "sample.txt"
    payload.write_bytes(b"hello vault")
    parent = hashlib.sha256(b"genesis").hexdigest()

    out_dir = tmp_path / "sealed"
    ledger = tmp_path / "LEDGER.jsonl"

    entry = ingest_record(
        input_file=payload,
        out_dir=out_dir,
        ledger_path=ledger,
        source="local-vault-export",
        ts=1766000000,
        batch_id="batch-001",
        parent_sha256=parent,
        allowed_sources={"local-vault-export"},
        egress_check=lambda: True,
    )

    sealed = out_dir / entry["sealed_file"]
    assert sealed.exists()
    assert stat.S_IMODE(sealed.stat().st_mode) == 0o440

    sha_file = tmp_path / "LEDGER.sha256"
    assert sha_file.exists()
    expected_ledger_hash = hashlib.sha256(ledger.read_bytes()).hexdigest()
    assert sha_file.read_text().startswith(expected_ledger_hash)

    lines = ledger.read_text().splitlines()
    assert len(lines) == 1
    assert json.loads(lines[0])["batch_id"] == "batch-001"


def test_ingest_rejects_symlink_input(tmp_path: Path) -> None:
    target = tmp_path / "real.txt"
    target.write_bytes(b"secret")
    link = tmp_path / "link.txt"
    link.symlink_to(target)

    with pytest.raises(ValueError, match="Symlink rejected"):
        ingest_record(
            input_file=link,
            out_dir=tmp_path / "sealed",
            ledger_path=tmp_path / "LEDGER.jsonl",
            source="local-vault-export",
            ts=1766000000,
            batch_id="batch-002",
            parent_sha256="0" * 64,
            allowed_sources={"local-vault-export"},
            egress_check=lambda: True,
        )


def test_ingest_fails_closed_on_egress(tmp_path: Path) -> None:
    payload = tmp_path / "sample.txt"
    payload.write_bytes(b"data")

    with pytest.raises(RuntimeError, match="Egress check failed"):
        ingest_record(
            input_file=payload,
            out_dir=tmp_path / "sealed",
            ledger_path=tmp_path / "LEDGER.jsonl",
            source="local-vault-export",
            ts=1766000000,
            batch_id="batch-003",
            parent_sha256="0" * 64,
            allowed_sources={"local-vault-export"},
            egress_check=lambda: False,
        )
pytest -q tests/test_ingest.py tests/test_quarantine_bundle_export.py
import base64
import hashlib
import json
import os
import stat
from pathlib import Path

import pytest
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

from verify_bundle import verify_bundle


def _write_0440(path: Path, content: bytes) -> None:
    fd = os.open(path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o440)
    try:
        os.write(fd, content)
    finally:
        os.close(fd)
    os.chmod(path, 0o440)


def test_verify_signed_0440_bundle_with_empty_quarantine_ledger(tmp_path: Path) -> None:
    priv = Ed25519PrivateKey.generate()
    pub = priv.public_key()
    pub_path = tmp_path / "vault_ed25519.pub"
    pub_path.write_text(
        base64.b64encode(pub.public_bytes_raw()).decode("ascii"),
        encoding="utf-8",
    )

    bundle = tmp_path / "bundle"
    bundle.mkdir()

    quarantine_ledger = bundle / "quarantine.jsonl"
    _write_0440(quarantine_ledger, b"")

    payload = bundle / "record.bin"
    payload_bytes = b"sealed-payload"
    _write_0440(payload, payload_bytes)

    manifest = {
        "quarantine_entries": 0,
        "entries": [
            {
                "path": "quarantine.jsonl",
                "sha256": hashlib.sha256(b"").hexdigest(),
            },
            {
                "path": "record.bin",
                "sha256": hashlib.sha256(payload_bytes).hexdigest(),
            },
        ],
    }
    manifest_bytes = json.dumps(manifest, sort_keys=True).encode("utf-8")
    (bundle / "manifest.json").write_bytes(manifest_bytes)
    sig = priv.sign(manifest_bytes)
    (bundle / "manifest.ed25519.sig").write_text(
        base64.b64encode(sig).decode("ascii"),
        encoding="utf-8",
    )

    result = verify_bundle(bundle, pub_path, require_0440=True)
    assert result == {"ok": True, "verified_entries": 2}
    assert stat.S_IMODE(quarantine_ledger.stat().st_mode) == 0o440


def test_verify_rejects_non_0440_artifact(tmp_path: Path) -> None:
    priv = Ed25519PrivateKey.generate()
    pub_path = tmp_path / "vault_ed25519.pub"
    pub_path.write_text(
        base64.b64encode(priv.public_key().public_bytes_raw()).decode("ascii"),
        encoding="utf-8",
    )

    bundle = tmp_path / "bundle"
    bundle.mkdir()
    artifact = bundle / "record.bin"
    artifact.write_bytes(b"writable")
    os.chmod(artifact, 0o644)

    manifest_bytes = json.dumps(
        {
            "entries": [
                {"path": "record.bin", "sha256": hashlib.sha256(b"writable").hexdigest()}
            ]
        },
        sort_keys=True,
    ).encode("utf-8")
    (bundle / "manifest.json").write_bytes(manifest_bytes)
    (bundle / "manifest.ed25519.sig").write_text(
        base64.b64encode(priv.sign(manifest_bytes)).decode("ascii"),
        encoding="utf-8",
    )

    with pytest.raises(PermissionError, match="not 0440"):
        verify_bundle(bundle, pub_path, require_0440=True)

Conversation with Gemini
I'm ready to start working

Welcome back, Robert. Let's pick up where you left off.

From your recent sessions, you have two main tracks in progress:

adpbetty-one-way-vault & master pipeline: Finishing and verifying the offline vault workflow across re1Lucky365, adpsnake7-beep, and adpbetty (including tests/test_quarantine_bundle_export.py, test_verify_bundle.py, build_takedown_exhibit.py, and the quarantine-bundle-tests CI job in .github/workflows/adpbetty-ci.yml).

Brandy-lynn-snyder-studio: Working on the gallery/storefront repo, ownership review, proof checklists, and pytest checks for studios/brs-gallery.

Skip to main contentAccessibility help







evansrobert517@gmail.com



AI Mode

All

Images

Videos

News

Shopping

Forums

More

Tools

Roberts product testing and feedback (@evansrobert517)



Facebook · Roberts product testing and feedback

510+ followers

I test products and give feedback to help develop better products and apps. (812) 642-4808 re5079491@gmail.com Contact

AI Overview

Public search results show evansrobert517@gmail.com listed on three social media profiles:

Facebook: Roberts product testing and feedback (@evansrobert517) is a page created to test products and provide app feedback.

Instagram: Robert Evans (@robertevans2857) displays the email address directly in the profile bio.

TikTok: Robert (@hushpuppy063) includes the email in the bio along with a note stating it is an old account.

Account Recovery & Security Steps

If you are trying to regain access to this Gmail address or these linked profiles without access to an old phone number or SIM card:

Google Account Recovery. Visit the Google Account Recovery portal from a familiar device and Wi-Fi network to verify your identity using backup codes or a recovery email.

Platform Support. Use the "Forgot password" or "Need more help" options on Facebook, Instagram, and TikTok to submit a support request if two-factor authentication is tied to an inaccessible phone number.

If you tell me what you need help with for this email address—such as recovering access, securing linked profiles, or removing public listings—I can walk you through the exact steps.

Try without personalization









Show more

Robert Evans (@robertevans2857)



Instagram · robertevans2857

220+ followers

227 followers · 624 following · 2 posts · @robertevans2857: “evansrobert517@gmail.com”

Robert (@hushpuppy063)



TikTok · Robert

7.8K+ followers

Robert (@hushpuppy063) on TikTok | 2433 Likes. 7803 Followers. this is my old account I didn't abandon it evansrobert517@gmail.com.

https://mail.google.com/mail/u/1/?hl=en_US



Google

https://mail.google.com › mail

No information is available for this page.

Learn why

Missing: evansrobert517@ ‎| Show results with: evansrobert517@

Roberts product testing and feedback (@evansrobert517)



Facebook

https://www.facebook.com › evansrobert517 › photos

Roberts product testing and feedback. 517. I test products and give feedback to help develop better products and apps. (@evansrobert517)

evansrobert517@gmail.com from www.facebook.com

Images

Roberts product testing and feedback (@evansrobert517 ...

Roberts product testing and feedback (@evansrobert517 ...



Facebook

Roberts product testing and feedback (@evansrobert517 ...

Roberts product testing and feedback (@evansrobert517 ...



Facebook

Roberts product testing and feedback (@evansrobert517 ...

Roberts product testing and feedback (@evansrobert517 ...



Facebook

Show more images

In order to show you the most relevant results, we have omitted some entries very similar to the 5 already displayed.

If you like, you can repeat the search with the omitted results included.



Results are personalized

-

Try without personalization

Cedar Hall, Evansville, IN - Based on your places (Home)

- Update location

Help

Send feedback

About

Privacy

Terms

I see what you pasted—those public search results show evansrobert517@gmail.com appearing across three profiles:

Facebook: Roberts product testing and feedback (@evansrobert517) — also publicly lists re5079491@gmail.com and (812) 642-4808.

Instagram: Robert Evans (@robertevans2857) — displays evansrobert517@gmail.com in the bio.

TikTok: Robert (@hushpuppy063) — includes evansrobert517@gmail.com in the bio with a note that it is an old account.

Since you just pasted the raw search snippet, let me know how you want to handle this—whether you're documenting these accounts as part of your ownership/audit inventory, trying to remove your email and phone number from public search results, or recovering/locking down access to them.

How would you like to proceed with these results?

Log these profiles into an ownership audit manifest

Get steps to remove these listings from Google Search

Walk through securing or recovering these accounts






Gemini is AI and can make mistakes.

Skip to main contentAccessibility help



evansrobert517@gmail.com

AI Mode
All
Images
Videos
News
Shopping
Forums
More
Tools
Roberts product testing and feedback (@evansrobert517)

Facebook · Roberts product testing and feedback
510+ followers
I test products and give feedback to help develop better products and apps. (812) 642-4808 re5079491@gmail.com Contact
AI Overview
Public search results show evansrobert517@gmail.com listed on three social media profiles:
Facebook: Roberts product testing and feedback (@evansrobert517) is a page created to test products and provide app feedback.
Instagram: Robert Evans (@robertevans2857) displays the email address directly in the profile bio.
TikTok: Robert (@hushpuppy063) includes the email in the bio along with a note stating it is an old account. 
Account Recovery & Security Steps
If you are trying to regain access to this Gmail address or these linked profiles without access to an old phone number or SIM card:
Google Account Recovery. Visit the Google Account Recovery portal from a familiar device and Wi-Fi network to verify your identity using backup codes or a recovery email.
Platform Support. Use the "Forgot password" or "Need more help" options on Facebook, Instagram, and TikTok to submit a support request if two-factor authentication is tied to an inaccessible phone number.
If you tell me what you need help with for this email address—such as recovering access, securing linked profiles, or removing public listings—I can walk you through the exact steps.
Try without personalization




Show more
Robert Evans (@robertevans2857)

Instagram · robertevans2857
220+ followers
227 followers · 624 following · 2 posts · @robertevans2857: “evansrobert517@gmail.com”
Robert (@hushpuppy063)

TikTok · Robert
7.8K+ followers
Robert (@hushpuppy063) on TikTok | 2433 Likes. 7803 Followers. this is my old account I didn't abandon it evansrobert517@gmail.com.
https://mail.google.com/mail/u/1/?hl=en_US

Google
https://mail.google.com › mail
No information is available for this page.
Learn why
Missing: evansrobert517@ ‎| Show results with: evansrobert517@
Roberts product testing and feedback (@evansrobert517)

Facebook
https://www.facebook.com › evansrobert517 › photos
Roberts product testing and feedback. 517. I test products and give feedback to help develop better products and apps. (@evansrobert517)
evansrobert517@gmail.com from www.facebook.com
Images
Roberts product testing and feedback (@evansrobert517 ...
Roberts product testing and feedback (@evansrobert517 ...

Facebook
Roberts product testing and feedback (@evansrobert517 ...
Roberts product testing and feedback (@evansrobert517 ...

Facebook
Roberts product testing and feedback (@evansrobert517 ...
Roberts product testing and feedback (@evansrobert517 ...

Facebook
Show more images
In order to show you the most relevant results, we have omitted some entries very similar to the 5 already displayed.
If you like, you can repeat the search with the omitted results included.

Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



dance moms fraud

AI Mode
All
Short videos
News
Videos
Images
Forums
More
Tools
AI Overview
Dance Moms isn't "scripted" with memorized lines, but a lot of the drama, rivalries, and competition framing was heavily produced or edited for TV. The dancing itself is generally considered real.


Reddit
·r/dancemoms
 
+4
What Was Real
The dancing and training: Cast members and viewers widely treat the kids' technique, weekly turnarounds, and choreography as real—even when routines were filmed more than once.
Some underlying tensions: Abby Lee Miller has estimated that about 35% of the show's drama was real (and 65% manufactured), tapping into existing conflicts. Some cast members also note that real fallout sometimes happened anyway—even if a setup started for the cameras.


Facebook
 
+6
What Was Faked, Staged, or Manipulated
Storylines and "agendas": Cast members have described producers laying out weekly storylines and agendas rather than handing out word-for-word scripts. Cathy Nesbitt-Stein has talked about treating parts of the show like an acting job (including staged entrances/stunts), and Christi Lukasiak called out the private-investigator costume storyline as one of the fakest moments.


Instagram
·Christi Lukasiak
 
+2
Editing and frankenbiting: Multiple commenters on Reddit's r/dancemoms point to heavy editing and spliced audio to invent rivalries, flatten personalities, or change how wins and losses looked.


YouTube
·Collider Behind the Scenes
 
+2
Pyramid setups: Behind-the-scenes accounts say pyramid segments were long shoots shaped heavily by producers and show dynamics rather than simple, organic weekly recaps. 
Competition logistics (mixed accounts): Accounts differ on how "real" the competitions were. Christi Lukasiak has said the competitions and core scoring were mostly real—while noting dancers often performed routines twice (once for judging, once for extra camera angles) and acknowledging fan bias among judges. Other creators and former participants have claimed later seasons leaned much harder into TV-friendly setups, retakes, and hurried awards.


Facebook
·Christi Lukasiak
 
+4
For more cast-side breakdowns of staged moments, see the Daily Mail report on Dance Moms cast members or Christi Lukasiak's Facebook post on whether competitions were real.


Facebook
·Christi Lukasiak
 
+1
Here's a breakdown of how competitions were filmed and edited for TV:
Were Dance Moms Competitions Fake? Real vs Staged Explained by sarahashleyhunt on TikTok
4:20
Were Dance Moms Competitions Fake? Real vs Staged Explained
1.8M views · 2 years ago

TikTok · sarahashleyhunt
If you're looking into a specific moment, share:
Season or episode (or the specific feud/routine)
What you're trying to verify (results, editing, or cast fallout)
I can focus on whether that exact storyline was real or reworked.







+12

Reddit
·
r/dancemoms
Reality tv: was dance moms really that scripted? : r/dancemoms - Reddit
Creative Editing and Narratives: Commenters highlight that the show relied heavily on creative editing and voice splicing to const...

TikTok
·
sarahashleyhunt
Were Dance Moms Competitions Fake? Real vs Staged Explained
The dance competitions featured on "Dance Moms" were entirely fake, particularly from Season 3, Episode 1 onwards. These "Dance Mo...
Were Dance Moms Competitions Fake? Real vs Staged Explained by sarahashleyhunt on TikTok
4:20

YouTube
·
Collider Behind the Scenes
Maddie Ziegler Reveals Dance Moms Is Fake
In Season 2, Episode 6, Maddie Ziegler slipped during a solo but continued dancing until completion. Producers edited the footage ...

3m
Show more
Former Dance Moms Star Sentenced to Prison, Fined for ...

Department of Justice (.gov)
https://www.justice.gov › usao-wdpa › former-dance-m...
May 10, 2017 — Former Dance Moms Star Sentenced to Prison, Fined for Hiding Assets ... Bankruptcy fraud not only impacts creditors like businesses and ...Read more
People also ask
What did Abby from Dance Moms get charged with?
Were any of the dance mom competitions fake?
How did Abby get caught for fraud?
Why did Paige sue Abby for $5 million?
Abby's Australian Money Scheme Explained : r/dancemoms

Reddit · r/dancemoms
30+ comments · 6 months ago
Abby pleaded guilty to bankruptcy fraud and the international currency reporting violation. In May 2017, she was sentenced to one year in ...Read more
dance moms fraud from www.reddit.com
Why did Abby go to jail? : r/dancemoms - Reddit
17 posts
Jan 19, 2024
Abby's arrest : r/dancemoms - Reddit
31 posts
Jan 22, 2023
More results from www.reddit.com
Dance Moms' Abby Lee Miller jailed for fraud - BBC News

BBC
https://www.bbc.com › news › newsbeat-39867382
May 10, 2017 — Former Dance Moms star Abby Lee Miller has been sentenced to a year and a day in prison for bankruptcy fraud and concealing money earned ...Read more
dance moms fraud from www.bbc.com
Videos
Dance Moms to Jail Time - The Fall of Abby Lee Miller
YouTube · Criminal Defense - Law Office of Bryan Fagan
Jun 17, 2025
YouTube · Criminal Defense - Law Office of Bryan Fagan

44s
Abby Lee Miller concealed $755,000 in income from 2012-2013 using secret bank accounts, leading to bankruptcy fraud charges.
Abby Lee Miller Reveals Prison Letters and 'Dance Moms' ...
YouTube · Entertainment Tonight
2 weeks ago
YouTube · Entertainment Tonight

11:10
Abby Lee Miller discusses her time in prison, her cancer battle, and the secrets behind "Dance Moms," including its origin.
'Dance Moms' Star Abby Lee Miller Opens Up on 'Rough' Fraud ...
YouTube · extratv
Mar 1, 2016
YouTube · extratv

3:27
Abby Lee Miller discusses her fraud case, the departure of Maddie and Mackenzie from Dance Moms, and the show's future.
'Dance Moms' star speaks out on prison sentence
YouTube · Good Morning America
May 10, 2017
YouTube · Good Morning America

47s
Abby Lee Miller faced fraud charges in 2015 for allegedly hiding $775,000 in income, profiting from children's performances abroad.
View all
Abby Lee Miller

Wikipedia
https://en.wikipedia.org › wiki › Abby_Lee_Miller
↑ "Watch Dance Moms: Resurrection Premieres June 4 Clip – Dance Moms". ... "Abby Lee Miller's Legal Problems Continue As 'Dance Moms' Star Delays Fraud Trial ...Read more
dance moms fraud from en.wikipedia.org
'Dance Moms' Star Abby Lee Miller Pleads Guilty to Fraud

Teen Vogue
https://www.teenvogue.com › My Life › dance moms
Jun 27, 2016 — Dance Moms star Abby Lee Miller may spend as much as two-and-a-half years behind bars, after pleading guilty to charges of bankruptcy fraud ...Read more
dance moms fraud from www.teenvogue.com
'Dance Moms' star Abby Lee Miller begins bankruptcy ...

WMTW
https://www.wmtw.com › Entertainment
The bankruptcy fraud sentencing hearing for "Dance Moms" reality TV star Abby Lee Miller has begun before a federal judge in Pittsburgh.Read more
dance moms fraud from www.wmtw.com
Short videos

1:01
The Many Crimes of Abby Lee Miller

YouTube · Jordan Sparks

0:37
Abby calling out Melissa's bankruptcy : r/dancemoms

Reddit · FunManagement5408

1:23
NOT the attorneys getting involved #DanceMoms

Facebook · Dance Moms

1:01
Crimes The Cast of DANCE MOMS Don't Want You To Know ...

YouTube · Jordan Sparks

2:06
Abby Lee Miller's Controversies and Arrest Explained

TikTok · shameless_podcast

0:47
Bankrupt Before She Was Famous Abby Lee Miller #shorts

YouTube · WonderVerse

2:30
“I would never wish that upon anyone, and at one point she ...

Instagram · Nightline, ABC News

0:56
Dance Moms Kira Girard's Arrest: Did She Commit Felony Fraud?

TikTok · codedebyt

1:01
The Many Crimes of Abby Lee Miller #dancemoms

YouTube · Jordan Sparks

1:01
Dance Moms Criminals

YouTube · Jordan Sparks
More short videos
"Dance Moms" star pleads guilty to fraud

CBS News
https://www.cbsnews.com › Entertainment
Jun 27, 2016 — PITTSBURGH -- Reality television star Abby Lee Miller pleaded guilty to federal bankruptcy fraud charges Monday morning. The "Dance Moms" ...Read more
dance moms fraud from www.cbsnews.com
People also search for
Why did Abby Lee Miller end up in a wheelchair
Dance moms fraud reddit
Dance moms fraud jail
Dance moms fraud investigation
Abby Lee Miller daughter
Did Abby Lee Miller ever dance
What is Abby Lee Miller doing now
Abby Lee Miller cancer
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
bundle.pySkip to main contentAccessibility help



AI Mode All Exact matches Visual matches This screenshot shows the Removals tab inside the Monitoring Center feature of a personal data protection or identity-monitoring app (such as McAfee Protection, Norton/LifeLock, or a carrier-bundled privacy service like Verizon Digital Secure / T-Mobile Scam Shield). What This Screen Shows Active Tab ("Removals"): Your monitoring service has automatically submitted opt-out/removal requests to remove your personal contact details (name, phone number, address) from public people-search databases. Listed Sites & Dates: The dates next to each domain indicate when the removal request was processed or completed: americaphonebook.com (11/24/2026) freepeopledirectory.com (10/24/2026) cellrevealer.com (10/24/2026) propeoplesearch.com (10/24/2026) Monitoring Tab: Switching to the Monitoring toggle on the left typically shows active data broker scans, dark web alerts, or sites where your personal information is still exposed and awaiting removal. Recommended Next Steps Verify Removal on Search Engines: After a data broker removes a profile, cached snippets can still appear in Google Search for a few weeks. You can request faster cache removal using Google's Results About You tool. Expect Periodic Re-Scans: Data brokers frequently re-aggregate public records, so your monitoring service will continue scanning and re-submitting opt-out requests if your details reappear. If you'd like help with anything specific from this screen, let me know: Whether you want to verify if your data is completely gone from those four sites If you're seeing additional exposed records under the Monitoring tab How to manually opt out of other people-search sites not covered by your app That is very common with automated data-broker removal tools. When a site shows up under Monitoring or as an unremoved risk, it usually comes down to one of three roadblocks: Why Automated Removals Stall Manual Verification Required: Some data brokers require CAPTCHAs, email confirmation links, or SMS verification codes that automated services cannot complete on your behalf. Government & Public Record Databases: Sites pulling directly from county property deeds, court dockets, voter rolls, or business registrations often ignore third-party opt-out requests because the underlying record is legally public. Relisting Loops: Data aggregators frequently re-scrape public records every 30 to 90 days, causing a profile to reappear shortly after an automated removal finishes. How to Clear Stubborn Risks Check for Action Prompts: Tap on the unremoved sites inside the Monitoring tab—many services provide a direct link or step-by-step instructions when manual verification (like clicking an email link) is needed. Submit Direct Opt-Outs: Look up the specific broker's /optout or /privacy page and submit the form directly using a burner email address (so you don't hand over your primary email to the broker). Suppress Upstream Aggregators: Removing your profile from core data suppliers like LexisNexis, Whitepages, Spokeo, and BeenVerified stops smaller downstream sites from re-populating your info. Request Search Engine De-Indexing: If a site refuses to take down a page containing sensitive info (like your home address or phone number), use Google's Results About You tool to remove it from search results. If you'd like help clearing the remaining ones, let me know: Which specific sites or risks are stuck in your Monitoring tab Whether you want direct opt-out steps for any stubborn data brokers I would build a Python-based Data Broker Removal & DNS Blocking Engine that handles both sides of the problem: generating formal legal opt-out/deletion requests (CCPA/CPRA, GDPR, state privacy laws) via email/API and outputting DNS blocklists (Pi-hole / NextDNS / AdGuard) to stop tracking scripts from re-harvesting your metadata. Below is a complete, modular script (broker_master_engine.py) paired with a structured JSON registry of major upstream data brokers, people-search aggregators, and tracking domains. 1. Broker Registry (brokers.json) This file serves as your master database of upstream aggregators, people-search directories, and tracking domains. You can expand this list indefinitely. json { "brokers": [ { "name": "LexisNexis", "category": "upstream_aggregator", "privacy_email": "privacy.information.mgr@lexisnexis.com", "optout_url": "https://lexisnexis.com", "domains": ["lexisnexis.com", "accurint.com"], "requires_manual_form": true }, { "name": "Acxiom", "category": "upstream_aggregator", "privacy_email": "optout@acxiom.com", "optout_url": "https://acxiom.com", "domains": ["acxiom.com", "acxiom-online.com", "myacxiom.com"], "requires_manual_form": true }, { "name": "Epsilon", "category": "upstream_aggregator", "privacy_email": "optout@epsilon.com", "optout_url": "https://epsilon.com", "domains": ["epsilon.co

AI Mode
All
Forums
Shopping
Images
Short videos
News
More
Tools
AI Overview
It looks like your pasted text got cut off right inside the brokers.json snippet ("domains": ["epsilon.co...).
Here is the completed brokers.json registry and the full broker_master_engine.py script so you have the entire working codebase ready to run.
1. Completed Broker Registry (brokers.json)
Save this file in your project directory. It covers major upstream data aggregators, high-volume people-search sites, and tracking domains.
json
{
  "brokers": [
    {
      "name": "LexisNexis",
      "category": "upstream_aggregator",
      "privacy_email": "privacy.information.mgr@lexisnexis.com",
      "optout_url": "https://lexisnexis.com",
      "domains": ["lexisnexis.com", "accurint.com", "lexisnexis.com"],
      "requires_manual_form": true
    },
    {
      "name": "Acxiom",
      "category": "upstream_aggregator",
      "privacy_email": "optout@acxiom.com",
      "optout_url": "https://acxiom.com",
      "domains": ["acxiom.com", "acxiom-online.com", "myacxiom.com"],
      "requires_manual_form": true
    },
    {
      "name": "Epsilon",
      "category": "upstream_aggregator",
      "privacy_email": "optout@epsilon.com",
      "optout_url": "https://epsilon.com",
      "domains": ["epsilon.com", "conversantmedia.com", "cj.com"],
      "requires_manual_form": true
    },
    {
      "name": "Oracle Data Cloud (BlueKai / Datalogix)",
      "category": "upstream_aggregator",
      "privacy_email": "privacy_ww@oracle.com",
      "optout_url": "https://oracle.com",
      "domains": ["bluekai.com", "addthis.com", "datalogix.com", "bkrtx.com"],
      "requires_manual_form": true
    },
    {
      "name": "LiveRamp",
      "category": "upstream_aggregator",
      "privacy_email": "privacy@liveramp.com",
      "optout_url": "https://liveramp.com",
      "domains": ["liveramp.com", "rlcdn.com", "pippio.com"],
      "requires_manual_form": true
    },
    {
      "name": "CoreLogic",
      "category": "upstream_aggregator",
      "privacy_email": "privacy@corelogic.com",
      "optout_url": "https://corelogic.com",
      "domains": ["corelogic.com", "teletrack.com"],
      "requires_manual_form": true
    },
    {
      "name": "Whitepages",
      "category": "people_search",
      "privacy_email": "privacy@whitepages.com",
      "optout_url": "https://whitepages.com",
      "domains": ["whitepages.com"],
      "requires_manual_form": true
    },
    {
      "name": "Spokeo",
      "category": "people_search",
      "privacy_email": "privacy@spokeo.com",
      "optout_url": "https://spokeo.com",
      "domains": ["spokeo.com"],
      "requires_manual_form": true
    },
    {
      "name": "BeenVerified",
      "category": "people_search",
      "privacy_email": "privacy@beenverified.com",
      "optout_url": "https://beenverified.com",
      "domains": ["beenverified.com", "peoplelooker.com", "neighborwho.com"],
      "requires_manual_form": true
    },
    {
      "name": "Intelius / PeopleConnect",
      "category": "people_search",
      "privacy_email": "privacy@peopleconnect.us",
      "optout_url": "https://peopleconnect.us",
      "domains": ["intelius.com", "truthfinder.com", "instantcheckmate.com", "ussearch.com", "peopleconnect.us"],
      "requires_manual_form": true
    },
    {
      "name": "Radaris",
      "category": "people_search",
      "privacy_email": "customer-service@radaris.com",
      "optout_url": "https://radaris.com",
      "domains": ["radaris.com"],
      "requires_manual_form": true
    },
    {
      "name": "FastPeopleSearch",
      "category": "people_search",
      "privacy_email": "support@fastpeoplesearch.com",
      "optout_url": "https://fastpeoplesearch.com",
      "domains": ["fastpeoplesearch.com"],
      "requires_manual_form": true
    },
    {
      "name": "TruePeopleSearch",
      "category": "people_search",
      "privacy_email": "support@truepeoplesearch.com",
      "optout_url": "https://truepeoplesearch.com",
      "domains": ["truepeoplesearch.com"],
      "requires_manual_form": true
    },
    {
      "name": "AmericaPhoneBook",
      "category": "people_search",
      "privacy_email": "privacy@americaphonebook.com",
      "optout_url": "https://americaphonebook.com",
      "domains": ["americaphonebook.com"],
      "requires_manual_form": true
    },
    {
      "name": "FreePeopleDirectory",
      "category": "people_search",
      "privacy_email": "privacy@freepeopledirectory.com",
      "optout_url": "https://freepeopledirectory.com",
      "domains": ["freepeopledirectory.com"],
      "requires_manual_form": true
    },
    {
      "name": "CellRevealer",
      "category": "people_search",
      "privacy_email": "support@cellrevealer.com",
      "optout_url": "https://cellrevealer.com",
      "domains": ["cellrevealer.com"],
      "requires_manual_form": true
    },
    {
      "name": "ProPeopleSearch",
      "category": "people_search",
      "privacy_email": "privacy@propeoplesearch.com",
      "optout_url": "https://propeoplesearch.com",
      "domains": ["propeoplesearch.com"],
      "requires_manual_form": true
    }
  ]
}
Use code with caution.
2. Python Engine (broker_master_engine.py)
This script reads brokers.json and generates:
DNS Blocklists (blocklist_hosts.txt for Pi-hole/AdGuard/hosts files and blocklist_domains.txt for NextDNS).
Timestamped Legal Opt-Out Letters (optout_requests/) citing state and federal privacy rights (including Indiana Consumer Data Protection Act / INCDPA, CCPA/CPRA, and general data suppression demands), complete with SHA-256 hashes for your audit ledger.
A CSV Tracking Ledger (removal_tracker.csv) to log submission dates, URLs, and 30/60/90-day re-scan checkups.
python
import json
import csv
import hashlib
import os
from datetime import datetime, timezone
from pathlib import Path

# --- CONFIGURATION ---
REGISTRY_FILE = "brokers.json"
OUTPUT_DIR = Path("output_broker_engine")
REQUESTS_DIR = OUTPUT_DIR / "optout_requests"

# Replace placeholders below at runtime or via environment variables
USER_PROFILE = {
    "full_name": os.getenv("OPT_FULL_NAME", "[FULL LEGAL NAME]"),
    "alias_names": os.getenv("OPT_ALIASES", "[OPTIONAL ALIASES / MIDDLE INITIAL]"),
    "current_address": os.getenv("OPT_ADDRESS", "[STREET ADDRESS, CITY, STATE, ZIP]"),
    "previous_addresses": os.getenv("OPT_PREV_ADDRESSES", "[PREVIOUS ADDRESSES IF APPLICABLE]"),
    "email": os.getenv("OPT_EMAIL", "[DEDICATED_PRIVACY_EMAIL@DOMAIN.COM]"),
    "phone": os.getenv("OPT_PHONE", "[PHONE NUMBER]"),
    "state": os.getenv("OPT_STATE", "Indiana")
}


def load_registry(filepath: str) -> list[dict]:
    with open(filepath, "r", encoding="utf-8") as f:
        data = json.load(f)
    return data.get("brokers", [])


def generate_dns_blocklists(brokers: list[dict]) -> None:
    """Outputs Pi-hole/hosts format and raw domain lists to block tracker re-harvesting."""
    OUTPUT_DIR.mkdir(parents=True, exist_ok=True)
    hosts_path = OUTPUT_DIR / "blocklist_hosts.txt"
    domains_path = OUTPUT_DIR / "blocklist_domains.txt"

    unique_domains = sorted({
        domain.strip().lower()
        for b in brokers
        for domain in b.get("domains", [])
        if domain.strip()
    })

    timestamp = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")

    with open(hosts_path, "w", encoding="utf-8") as hf, open(domains_path, "w", encoding="utf-8") as df:
        hf.write(f"# Data Broker & People-Search DNS Blocklist\n# Generated: {timestamp}\n\n")
        df.write(f"# Raw Domain Blocklist (NextDNS / AdGuard)\n# Generated: {timestamp}\n\n")
        for d in unique_domains:
            hf.write(f"0.0.0.0 {d}\n")
            hf.write(f"0.0.0.0 www.{d}\n")
            df.write(f"{d}\n")

    print(f"[+] Generated DNS blocklists ({len(unique_domains)} base domains) in {OUTPUT_DIR}/")


def generate_optout_packets(brokers: list[dict], profile: dict) -> None:
    """Generates formal deletion/opt-out notices and logs SHA-256 hashes to a CSV ledger."""
    REQUESTS_DIR.mkdir(parents=True, exist_ok=True)
    ledger_path = OUTPUT_DIR / "removal_tracker.csv"
    now_iso = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    today_str = datetime.now(timezone.utc).strftime("%Y-%m-%d")

    ledger_rows = []

    for broker in brokers:
        name = broker["name"]
        safe_name = "".join(c if c.isalnum() else "_" for c in name).strip("_").lower()
        privacy_email = broker.get("privacy_email", "N/A")
        optout_url = broker.get("optout_url", "N/A")
        category = broker.get("category", "unknown")

        notice_text = f"""Date: {today_str}
To: Privacy Compliance / Data Protection Officer — {name}
Email: {privacy_email}
Opt-Out Portal: {optout_url}

Subject: Formal Request for Data Deletion, Suppression, and Opt-Out of Sale/Sharing

To Whom It May Concern:

Pursuant to applicable consumer privacy and data protection statutes (including the Indiana Consumer Data Protection Act [Ind. Code § 24-15], the California Consumer Privacy Act/CPRA, and related state data-broker suppression provisions), I am formally requesting that {name} and all affiliated subsidiaries:

1. Permanently delete and suppress all personal information, public-record aggregations, phone numbers, email addresses, address histories, and associated profile records pertaining to me.
2. Opt my identity and associated records out of any sale, sharing, licensing, or third-party distribution of personal data.
3. Add my identifying details to your permanent suppression list so that future automated public-record scrapes do not re-create or re-publish my profile.

Identifying Information for Record Location & Suppression Only:
- Full Name: {profile['full_name']}
- Variations / Aliases: {profile['alias_names']}
- Current Address: {profile['current_address']}
- Previous Addresses: {profile['previous_addresses']}
- Phone Number: {profile['phone']}
- Contact Email for Confirmation: {profile['email']}

Please confirm completion of this deletion and suppression request in writing to {profile['email']} within the statutory response window.

Sincerely,
{profile['full_name']}
"""
        file_path = REQUESTS_DIR / f"{today_str}_{safe_name}_optout.txt"
        file_path.write_text(notice_text, encoding="utf-8")

        sha256_hash = hashlib.sha256(notice_text.encode("utf-8")).hexdigest()

        ledger_rows.append({
            "timestamp_utc": now_iso,
            "broker_name": name,
            "category": category,
            "privacy_email": privacy_email,
            "optout_url": optout_url,
            "manual_form_required": broker.get("requires_manual_form", True),
            "status": "READY_TO_SEND",
            "notice_file": str(file_path),
            "notice_sha256": sha256_hash
        })

    with open(ledger_path, "w", newline="", encoding="utf-8") as cf:
        fieldnames = [
            "timestamp_utc", "broker_name", "category", "privacy_email",
            "optout_url", "manual_form_required", "status", "notice_file", "notice_sha256"
        ]
        writer = csv.DictWriter(cf, fieldnames=fieldnames)
        writer.writeheader()
        writer.writerows(ledger_rows)

    print(f"[+] Generated {len(ledger_rows)} legal opt-out notices in {REQUESTS_DIR}/")
    print(f"[+] Audit ledger written to {ledger_path}")


if __name__ == "__main__":
    if not os.path.exists(REGISTRY_FILE):
        raise FileNotFoundError(f"Missing {REGISTRY_FILE}. Save the JSON registry first.")
    brokers_list = load_registry(REGISTRY_FILE)
    generate_dns_blocklists(brokers_list)
    generate_optout_packets(brokers_list, USER_PROFILE)
Use code with caution.
How to Run It
Save both files (brokers.json and broker_master_engine.py) in the same folder.
Pass your details via environment variables (so personal info isn't hardcoded into your repository) and execute:
bash
export OPT_FULL_NAME="Your Name"
export OPT_ADDRESS="Your Street, City, State, ZIP"
export OPT_EMAIL="your-burner-privacy@email.com"
export OPT_PHONE="555-555-5555"
python3 broker_master_engine.py
Use code with caution.
Check the output_broker_engine/ folder for your Pi-hole/NextDNS blocklists, individual SHA-256 hashed opt-out letters, and removal_tracker.csv.
Would you like to:
Add automated SMTP email dispatching (with rate-limiting and sent-message hashing) to send the letters directly
Expand brokers.json with B2B, marketing, and mobile-location data brokers
Integrate this tracking ledger directly into a SQLite database for automated 30/60/90-day re-scan reminders
Try without personalization




Sponsored
You might consider these options:

Credit Karma
We Scan for Leaked Data - Free Identity Monioring
We keep an eye on your info by scanning billions of records from public data breaches.

Show more
Add or remove monitored personal info in ...

McAfee
https://www.mcafee.com › support › article
You can add or remove the personal info — also called Personally Identifiable Info (PII) — that McAfee Identity Monitoring watches for on the dark web.Read more
beware Lifelock : Privacy Monitoring usage to request ...

Reddit · r/IdentityTheft
7 comments · 2 years ago
Privacy Monitoring usage to request removal from sites that have your info. They give you a link on each site to request removal. Lifelock ...
People also ask
Can LifeLock remove your information from the dark web?
Does McAfee offer identity theft protection?
What is privacy monitoring?
Opt out request to remove your personal data from ...

Norton
https://support.norton.com › home › current › solutions
The Privacy Monitor Assistant feature provides an agent-assisted process to opt out your personal data from data broker sites
Missing: AI ‎Mode ‎Exact ‎matches ‎Visual ‎screenshot ‎shows ‎+6
People also search for
Norton Privacy Monitor Assistant
Incogni
Is Norton Privacy Monitor Assistant worth it
Does LifeLock remove personal information from internet
LifeLock login
Incogni vs LifeLock
Best data removal service
Optery
In order to show you the most relevant results, we have omitted some entries very similar to the 3 already displayed.
If you like, you can repeat the search with the omitted results included.

Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Work)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



evansrobert517@gmail.com

AI Mode
All
Images
Videos
News
Shopping
Forums
More
Tools
Roberts product testing and feedback (@evansrobert517)

Facebook · Roberts product testing and feedback
510+ followers
I test products and give feedback to help develop better products and apps. (812) 642-4808 re5079491@gmail.com Contact
AI Overview
Public web search results for evansrobert517@gmail.com show several social media profiles linked to this email address or handle. 
Public Profiles Found
Facebook. The page Roberts product testing and feedback on Facebook uses the handle @evansrobert517 and lists a contact phone number and secondary email in its public details.
Instagram. The profile Robert Evans (@robertevans2857) on Instagram displays evansrobert517@gmail.com directly in its public bio.
TikTok. The account Robert (@hushpuppy063) on TikTok lists evansrobert517@gmail.com in its bio text. 
Next Steps for Account Management & Privacy
Recovering Access. If you are locked out of the underlying Google account or connected services without phone access, start with the Google Account Recovery portal and use each platform's email-based password reset flow.
Removing Public Exposure. Because the email address is written directly in the bios of the Instagram and TikTok profiles, search engines index it publicly. Editing the profile bios or adjusting page contact visibility on Facebook will remove the email from future public search results. 
Are you trying to regain access to one of these accounts, remove the email address from public search results, or check for other linked accounts?
Try without personalization




Show more
Robert Evans (@robertevans2857)

Instagram · robertevans2857
220+ followers
227 followers · 624 following · 2 posts · @robertevans2857: “evansrobert517@gmail.com”
Robert (@hushpuppy063)

TikTok · Robert
7.8K+ followers
Robert (@hushpuppy063) on TikTok | 2433 Likes. 7803 Followers. this is my old account I didn't abandon it evansrobert517@gmail.com.
https://mail.google.com/mail/u/1/?hl=en_US

Google
https://mail.google.com › mail
No information is available for this page.
Learn why
Missing: evansrobert517@ ‎| Show results with: evansrobert517@
Roberts product testing and feedback (@evansrobert517)

Facebook
https://www.facebook.com › evansrobert517 › photos
Roberts product testing and feedback. 517. I test products and give feedback to help develop better products and apps. (@evansrobert517)
evansrobert517@gmail.com from www.facebook.com
Images
Roberts product testing and feedback (@evansrobert517 ...
Roberts product testing and feedback (@evansrobert517 ...

Facebook
Roberts product testing and feedback (@evansrobert517 ...
Roberts product testing and feedback (@evansrobert517 ...

Facebook
Roberts product testing and feedback (@evansrobert517 ...
Roberts product testing and feedback (@evansrobert517 ...

Facebook
Show more images
In order to show you the most relevant results, we have omitted some entries very similar to the 5 already displayed.
If you like, you can repeat the search with the omitted results included.

Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Work)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



AI Mode All Exact matches Visual matches This screenshot shows the Removals tab inside the Monitoring Center feature of a personal data protection or identity-monitoring app (such as McAfee Protection, Norton/LifeLock, or a carrier-bundled privacy service like Verizon Digital Secure / T-Mobile Scam Shield). What This Screen Shows Active Tab ("Removals"): Your monitoring service has automatically submitted opt-out/removal requests to remove your personal contact details (name, phone number, address) from public people-search databases. Listed Sites & Dates: The dates next to each domain indicate when the removal request was processed or completed: americaphonebook.com (11/24/2026) freepeopledirectory.com (10/24/2026) cellrevealer.com (10/24/2026) propeoplesearch.com (10/24/2026) Monitoring Tab: Switching to the Monitoring toggle on the left typically shows active data broker scans, dark web alerts, or sites where your personal information is still exposed and awaiting removal. Recommended Next Steps Verify Removal on Search Engines: After a data broker removes a profile, cached snippets can still appear in Google Search for a few weeks. You can request faster cache removal using Google's Results About You tool. Expect Periodic Re-Scans: Data brokers frequently re-aggregate public records, so your monitoring service will continue scanning and re-submitting opt-out requests if your details reappear. If you'd like help with anything specific from this screen, let me know: Whether you want to verify if your data is completely gone from those four sites If you're seeing additional exposed records under the Monitoring tab How to manually opt out of other people-search sites not covered by your app That is very common with automated data-broker removal tools. When a site shows up under Monitoring or as an unremoved risk, it usually comes down to one of three roadblocks: Why Automated Removals Stall Manual Verification Required: Some data brokers require CAPTCHAs, email confirmation links, or SMS verification codes that automated services cannot complete on your behalf. Government & Public Record Databases: Sites pulling directly from county property deeds, court dockets, voter rolls, or business registrations often ignore third-party opt-out requests because the underlying record is legally public. Relisting Loops: Data aggregators frequently re-scrape public records every 30 to 90 days, causing a profile to reappear shortly after an automated removal finishes. How to Clear Stubborn Risks Check for Action Prompts: Tap on the unremoved sites inside the Monitoring tab—many services provide a direct link or step-by-step instructions when manual verification (like clicking an email link) is needed. Submit Direct Opt-Outs: Look up the specific broker's /optout or /privacy page and submit the form directly using a burner email address (so you don't hand over your primary email to the broker). Suppress Upstream Aggregators: Removing your profile from core data suppliers like LexisNexis, Whitepages, Spokeo, and BeenVerified stops smaller downstream sites from re-populating your info. Request Search Engine De-Indexing: If a site refuses to take down a page containing sensitive info (like your home address or phone number), use Google's Results About You tool to remove it from search results. If you'd like help clearing the remaining ones, let me know: Which specific sites or risks are stuck in your Monitoring tab Whether you want direct opt-out steps for any stubborn data brokers I would build a Python-based Data Broker Removal & DNS Blocking Engine that handles both sides of the problem: generating formal legal opt-out/deletion requests (CCPA/CPRA, GDPR, state privacy laws) via email/API and outputting DNS blocklists (Pi-hole / NextDNS / AdGuard) to stop tracking scripts from re-harvesting your metadata. Below is a complete, modular script (broker_master_engine.py) paired with a structured JSON registry of major upstream data brokers, people-search aggregators, and tracking domains. 1. Broker Registry (brokers.json) This file serves as your master database of upstream aggregators, people-search directories, and tracking domains. You can expand this list indefinitely. json { "brokers": [ { "name": "LexisNexis", "category": "upstream_aggregator", "privacy_email": "privacy.information.mgr@lexisnexis.com", "optout_url": "https://lexisnexis.com", "domains": ["lexisnexis.com", "accurint.com"], "requires_manual_form": true }, { "name": "Acxiom", "category": "upstream_aggregator", "privacy_email": "optout@acxiom.com", "optout_url": "https://acxiom.com", "domains": ["acxiom.com", "acxiom-online.com", "myacxiom.com"], "requires_manual_form": true }, { "name": "Epsilon", "category": "upstream_aggregator", "privacy_email": "optout@epsilon.com", "optout_url": "https://epsilon.com", "domains": ["epsilon.co

AI Mode
All
Forums
Shopping
Images
Short videos
News
More
Tools
AI Overview
It looks like your pasted text got cut off right inside the brokers.json snippet ("domains": ["epsilon.co...).
Here is the completed brokers.json registry and the full broker_master_engine.py script so you have the entire working codebase ready to run.
1. Completed Broker Registry (brokers.json)
Save this file in your project directory. It covers major upstream data aggregators, high-volume people-search sites, and tracking domains.
json
{
  "brokers": [
    {
      "name": "LexisNexis",
      "category": "upstream_aggregator",
      "privacy_email": "privacy.information.mgr@lexisnexis.com",
      "optout_url": "https://lexisnexis.com",
      "domains": ["lexisnexis.com", "accurint.com", "lexisnexis.com"],
      "requires_manual_form": true
    },
    {
      "name": "Acxiom",
      "category": "upstream_aggregator",
      "privacy_email": "optout@acxiom.com",
      "optout_url": "https://acxiom.com",
      "domains": ["acxiom.com", "acxiom-online.com", "myacxiom.com"],
      "requires_manual_form": true
    },
    {
      "name": "Epsilon",
      "category": "upstream_aggregator",
      "privacy_email": "optout@epsilon.com",
      "optout_url": "https://epsilon.com",
      "domains": ["epsilon.com", "conversantmedia.com", "cj.com"],
      "requires_manual_form": true
    },
    {
      "name": "Oracle Data Cloud (BlueKai / Datalogix)",
      "category": "upstream_aggregator",
      "privacy_email": "privacy_ww@oracle.com",
      "optout_url": "https://oracle.com",
      "domains": ["bluekai.com", "addthis.com", "datalogix.com", "bkrtx.com"],
      "requires_manual_form": true
    },
    {
      "name": "LiveRamp",
      "category": "upstream_aggregator",
      "privacy_email": "privacy@liveramp.com",
      "optout_url": "https://liveramp.com",
      "domains": ["liveramp.com", "rlcdn.com", "pippio.com"],
      "requires_manual_form": true
    },
    {
      "name": "CoreLogic",
      "category": "upstream_aggregator",
      "privacy_email": "privacy@corelogic.com",
      "optout_url": "https://corelogic.com",
      "domains": ["corelogic.com", "teletrack.com"],
      "requires_manual_form": true
    },
    {
      "name": "Whitepages",
      "category": "people_search",
      "privacy_email": "privacy@whitepages.com",
      "optout_url": "https://whitepages.com",
      "domains": ["whitepages.com"],
      "requires_manual_form": true
    },
    {
      "name": "Spokeo",
      "category": "people_search",
      "privacy_email": "privacy@spokeo.com",
      "optout_url": "https://spokeo.com",
      "domains": ["spokeo.com"],
      "requires_manual_form": true
    },
    {
      "name": "BeenVerified",
      "category": "people_search",
      "privacy_email": "privacy@beenverified.com",
      "optout_url": "https://beenverified.com",
      "domains": ["beenverified.com", "peoplelooker.com", "neighborwho.com"],
      "requires_manual_form": true
    },
    {
      "name": "Intelius / PeopleConnect",
      "category": "people_search",
      "privacy_email": "privacy@peopleconnect.us",
      "optout_url": "https://peopleconnect.us",
      "domains": ["intelius.com", "truthfinder.com", "instantcheckmate.com", "ussearch.com", "peopleconnect.us"],
      "requires_manual_form": true
    },
    {
      "name": "Radaris",
      "category": "people_search",
      "privacy_email": "customer-service@radaris.com",
      "optout_url": "https://radaris.com",
      "domains": ["radaris.com"],
      "requires_manual_form": true
    },
    {
      "name": "FastPeopleSearch",
      "category": "people_search",
      "privacy_email": "support@fastpeoplesearch.com",
      "optout_url": "https://fastpeoplesearch.com",
      "domains": ["fastpeoplesearch.com"],
      "requires_manual_form": true
    },
    {
      "name": "TruePeopleSearch",
      "category": "people_search",
      "privacy_email": "support@truepeoplesearch.com",
      "optout_url": "https://truepeoplesearch.com",
      "domains": ["truepeoplesearch.com"],
      "requires_manual_form": true
    },
    {
      "name": "AmericaPhoneBook",
      "category": "people_search",
      "privacy_email": "privacy@americaphonebook.com",
      "optout_url": "https://americaphonebook.com",
      "domains": ["americaphonebook.com"],
      "requires_manual_form": true
    },
    {
      "name": "FreePeopleDirectory",
      "category": "people_search",
      "privacy_email": "privacy@freepeopledirectory.com",
      "optout_url": "https://freepeopledirectory.com",
      "domains": ["freepeopledirectory.com"],
      "requires_manual_form": true
    },
    {
      "name": "CellRevealer",
      "category": "people_search",
      "privacy_email": "support@cellrevealer.com",
      "optout_url": "https://cellrevealer.com",
      "domains": ["cellrevealer.com"],
      "requires_manual_form": true
    },
    {
      "name": "ProPeopleSearch",
      "category": "people_search",
      "privacy_email": "privacy@propeoplesearch.com",
      "optout_url": "https://propeoplesearch.com",
      "domains": ["propeoplesearch.com"],
      "requires_manual_form": true
    }
  ]
}
Use code with caution.
2. Python Engine (broker_master_engine.py)
This script reads brokers.json and generates:
DNS Blocklists (blocklist_hosts.txt for Pi-hole/AdGuard/hosts files and blocklist_domains.txt for NextDNS).
Timestamped Legal Opt-Out Letters (optout_requests/) citing state and federal privacy rights (including Indiana Consumer Data Protection Act / INCDPA, CCPA/CPRA, and general data suppression demands), complete with SHA-256 hashes for your audit ledger.
A CSV Tracking Ledger (removal_tracker.csv) to log submission dates, URLs, and 30/60/90-day re-scan checkups.
python
import json
import csv
import hashlib
import os
from datetime import datetime, timezone
from pathlib import Path

# --- CONFIGURATION ---
REGISTRY_FILE = "brokers.json"
OUTPUT_DIR = Path("output_broker_engine")
REQUESTS_DIR = OUTPUT_DIR / "optout_requests"

# Replace placeholders below at runtime or via environment variables
USER_PROFILE = {
    "full_name": os.getenv("OPT_FULL_NAME", "[FULL LEGAL NAME]"),
    "alias_names": os.getenv("OPT_ALIASES", "[OPTIONAL ALIASES / MIDDLE INITIAL]"),
    "current_address": os.getenv("OPT_ADDRESS", "[STREET ADDRESS, CITY, STATE, ZIP]"),
    "previous_addresses": os.getenv("OPT_PREV_ADDRESSES", "[PREVIOUS ADDRESSES IF APPLICABLE]"),
    "email": os.getenv("OPT_EMAIL", "[DEDICATED_PRIVACY_EMAIL@DOMAIN.COM]"),
    "phone": os.getenv("OPT_PHONE", "[PHONE NUMBER]"),
    "state": os.getenv("OPT_STATE", "Indiana")
}


def load_registry(filepath: str) -> list[dict]:
    with open(filepath, "r", encoding="utf-8") as f:
        data = json.load(f)
    return data.get("brokers", [])


def generate_dns_blocklists(brokers: list[dict]) -> None:
    """Outputs Pi-hole/hosts format and raw domain lists to block tracker re-harvesting."""
    OUTPUT_DIR.mkdir(parents=True, exist_ok=True)
    hosts_path = OUTPUT_DIR / "blocklist_hosts.txt"
    domains_path = OUTPUT_DIR / "blocklist_domains.txt"

    unique_domains = sorted({
        domain.strip().lower()
        for b in brokers
        for domain in b.get("domains", [])
        if domain.strip()
    })

    timestamp = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")

    with open(hosts_path, "w", encoding="utf-8") as hf, open(domains_path, "w", encoding="utf-8") as df:
        hf.write(f"# Data Broker & People-Search DNS Blocklist\n# Generated: {timestamp}\n\n")
        df.write(f"# Raw Domain Blocklist (NextDNS / AdGuard)\n# Generated: {timestamp}\n\n")
        for d in unique_domains:
            hf.write(f"0.0.0.0 {d}\n")
            hf.write(f"0.0.0.0 www.{d}\n")
            df.write(f"{d}\n")

    print(f"[+] Generated DNS blocklists ({len(unique_domains)} base domains) in {OUTPUT_DIR}/")


def generate_optout_packets(brokers: list[dict], profile: dict) -> None:
    """Generates formal deletion/opt-out notices and logs SHA-256 hashes to a CSV ledger."""
    REQUESTS_DIR.mkdir(parents=True, exist_ok=True)
    ledger_path = OUTPUT_DIR / "removal_tracker.csv"
    now_iso = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    today_str = datetime.now(timezone.utc).strftime("%Y-%m-%d")

    ledger_rows = []

    for broker in brokers:
        name = broker["name"]
        safe_name = "".join(c if c.isalnum() else "_" for c in name).strip("_").lower()
        privacy_email = broker.get("privacy_email", "N/A")
        optout_url = broker.get("optout_url", "N/A")
        category = broker.get("category", "unknown")

        notice_text = f"""Date: {today_str}
To: Privacy Compliance / Data Protection Officer — {name}
Email: {privacy_email}
Opt-Out Portal: {optout_url}

Subject: Formal Request for Data Deletion, Suppression, and Opt-Out of Sale/Sharing

To Whom It May Concern:

Pursuant to applicable consumer privacy and data protection statutes (including the Indiana Consumer Data Protection Act [Ind. Code § 24-15], the California Consumer Privacy Act/CPRA, and related state data-broker suppression provisions), I am formally requesting that {name} and all affiliated subsidiaries:

1. Permanently delete and suppress all personal information, public-record aggregations, phone numbers, email addresses, address histories, and associated profile records pertaining to me.
2. Opt my identity and associated records out of any sale, sharing, licensing, or third-party distribution of personal data.
3. Add my identifying details to your permanent suppression list so that future automated public-record scrapes do not re-create or re-publish my profile.

Identifying Information for Record Location & Suppression Only:
- Full Name: {profile['full_name']}
- Variations / Aliases: {profile['alias_names']}
- Current Address: {profile['current_address']}
- Previous Addresses: {profile['previous_addresses']}
- Phone Number: {profile['phone']}
- Contact Email for Confirmation: {profile['email']}

Please confirm completion of this deletion and suppression request in writing to {profile['email']} within the statutory response window.

Sincerely,
{profile['full_name']}
"""
        file_path = REQUESTS_DIR / f"{today_str}_{safe_name}_optout.txt"
        file_path.write_text(notice_text, encoding="utf-8")

        sha256_hash = hashlib.sha256(notice_text.encode("utf-8")).hexdigest()

        ledger_rows.append({
            "timestamp_utc": now_iso,
            "broker_name": name,
            "category": category,
            "privacy_email": privacy_email,
            "optout_url": optout_url,
            "manual_form_required": broker.get("requires_manual_form", True),
            "status": "READY_TO_SEND",
            "notice_file": str(file_path),
            "notice_sha256": sha256_hash
        })

    with open(ledger_path, "w", newline="", encoding="utf-8") as cf:
        fieldnames = [
            "timestamp_utc", "broker_name", "category", "privacy_email",
            "optout_url", "manual_form_required", "status", "notice_file", "notice_sha256"
        ]
        writer = csv.DictWriter(cf, fieldnames=fieldnames)
        writer.writeheader()
        writer.writerows(ledger_rows)

    print(f"[+] Generated {len(ledger_rows)} legal opt-out notices in {REQUESTS_DIR}/")
    print(f"[+] Audit ledger written to {ledger_path}")


if __name__ == "__main__":
    if not os.path.exists(REGISTRY_FILE):
        raise FileNotFoundError(f"Missing {REGISTRY_FILE}. Save the JSON registry first.")
    brokers_list = load_registry(REGISTRY_FILE)
    generate_dns_blocklists(brokers_list)
    generate_optout_packets(brokers_list, USER_PROFILE)
Use code with caution.
How to Run It
Save both files (brokers.json and broker_master_engine.py) in the same folder.
Pass your details via environment variables (so personal info isn't hardcoded into your repository) and execute:
bash
export OPT_FULL_NAME="Your Name"
export OPT_ADDRESS="Your Street, City, State, ZIP"
export OPT_EMAIL="your-burner-privacy@email.com"
export OPT_PHONE="555-555-5555"
python3 broker_master_engine.py
Use code with caution.
Check the output_broker_engine/ folder for your Pi-hole/NextDNS blocklists, individual SHA-256 hashed opt-out letters, and removal_tracker.csv.
Would you like to:
Add automated SMTP email dispatching (with rate-limiting and sent-message hashing) to send the letters directly
Expand brokers.json with B2B, marketing, and mobile-location data brokers
Integrate this tracking ledger directly into a SQLite database for automated 30/60/90-day re-scan reminders
Try without personalization




Sponsored
You might consider these options:

Credit Karma
We Scan for Leaked Data - Free Identity Monioring
We keep an eye on your info by scanning billions of records from public data breaches.

Show more
Add or remove monitored personal info in ...

McAfee
https://www.mcafee.com › support › article
You can add or remove the personal info — also called Personally Identifiable Info (PII) — that McAfee Identity Monitoring watches for on the dark web.Read more
beware Lifelock : Privacy Monitoring usage to request ...

Reddit · r/IdentityTheft
7 comments · 2 years ago
Privacy Monitoring usage to request removal from sites that have your info. They give you a link on each site to request removal. Lifelock ...
People also ask
Can LifeLock remove your information from the dark web?
Does McAfee offer identity theft protection?
What is privacy monitoring?
Opt out request to remove your personal data from ...

Norton
https://support.norton.com › home › current › solutions
The Privacy Monitor Assistant feature provides an agent-assisted process to opt out your personal data from data broker sites
Missing: AI ‎Mode ‎Exact ‎matches ‎Visual ‎screenshot ‎shows ‎+6
People also search for
Norton Privacy Monitor Assistant
Incogni
Is Norton Privacy Monitor Assistant worth it
Does LifeLock remove personal information from internet
LifeLock login
Incogni vs LifeLock
Best data removal service
Optery
In order to show you the most relevant results, we have omitted some entries very similar to the 3 already displayed.
If you like, you can repeat the search with the omitted results included.

Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Work)
 - Update location
Help
Send feedback
About
Privacy
Terms
I just want to start on it and then pick back up tomorrowvault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
ingest_local_logs.py
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }
st.st
no
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
027vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
ingest_local_logs.py
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }
st.st
no
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
027
def test_submission_eligible_false_without_authorization_artifact_sha256(tmp_path: Path) -> None:
    mod = _load_module()
    payload = _valid_case()
    payload["case_id"] = "TD-2026-ALC-001"
    payload["standing_verified"] = False
    payload["authorization_artifact_sha256"] = None
    payload["authorization_artifact_mode"] = None

    sealed = mod.build_takedown_exhibit(
        case_path=_write_case(tmp_path / "alc_no_auth_case.json", payload),
        output_dir=tmp_path / "alc_no_auth_exhibit",
        schema_path=SCHEMA_PATH,
    )
    summary = json.loads((sealed / "exhibit_summary.json").read_text(encoding="utf-8"))
    assert summary["authorization_artifact_sha256"] is None
    assert summary["submission_eligible"] is False
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
CVE_RE = re.compile(r"^CVE-\d{4}-\d{4,}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    cve_refs = [c for c in raw.get("cve_refs", []) if isinstance(c, str) and CVE_RE.fullmatch(c)]

    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "cve_refs": cve_refs,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }


def match_offline_kev_snapshot(events: list[dict[str, Any]], kev_json_path: Path) -> list[dict[str, Any]]:
    payload = json.loads(_read_regular_text(kev_json_path))
    kev_index = {
        item["cveID"]: item
        for item in payload.get("vulnerabilities", [])
        if isinstance(item, dict) and "cveID" in item
    }
    matches: list[dict[str, Any]] = []
    for ev in events:
        for cve in ev.get("cve_refs", []):
            if cve in kev_index:
                entry = kev_index[cve]
                matches.append({
                    "event_id": ev["event_id"],
                    "cve_id": cve,
                    "date_added": entry.get("dateAdded"),
                    "due_date": entry.get("dueDate"),
                    "ransomware_use": entry.get("knownRansomwareCampaignUse"),
                    "confidence_tier": "public_feed",
                })
    return matches


def _read_regular_text(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked snapshot: {path}")
    return path.read_text(encoding="utf-8")
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
# Confirm offline vault permissions and run CI
umask 027
export PYTHONDONTWRITEBYTECODE=1 ADPBETTY_OFFLINE=1
make ci
ingest_local_logs.py
{
  "record_id": "ACCT-2026-IG-2RE1DEVELOPER365",
  "platform": "instagram",
  "handle": "@2RE1DEVELOPER365",
  "evidence_source": "screenshot_qr_card",
  "source_sha256": "<sha256-of-png-at-0440>",
  "control_status": "claimed_user_handle_needs_recovery_proof",
  "legal_standing": "unverified_until_receipt_attached",
  "observed_utc": "2026-12-21T07:34:00Z",
  "notes": "Requires original creation email, 2FA/recovery receipt, or export archive."
}
{
  "record_id": "EXH-2026-PII-FB-20210418",
  "platform": "facebook",
  "handle": "Roberts product testing",
  "evidence_source": "screenshot_public_post",
  "observed_utc": "2026-12-21T07:37:00Z",
  "pii_redacted": true,
  "contains_raw_ssn_or_dln": false,
  "claim_track": "google_pii_removal_or_platform_report",
  "legal_standing": "unverified_until_url_captured",
  "submission_eligible": false
}
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Regular-file SHA-256 + normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV snapshot matcher
├── correlate/
│   └── summarize_scope.py        # Counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # 0440 + MANIFEST.sha256 + gate logic
├── schemas/
│   └── telemetry_event.schema.json
└── tests/
    └── test_build_takedown_exhibit.py
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
CVE_RE = re.compile(r"^CVE-\d{4}-\d{4,}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def _read_regular_text(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked snapshot: {path}")
    return path.read_text(encoding="utf-8")


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    cve_refs = [c for c in raw.get("cve_refs", []) if isinstance(c, str) and CVE_RE.fullmatch(c)]

    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "cve_refs": cve_refs,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }


def match_offline_kev_snapshot(events: list[dict[str, Any]], kev_json_path: Path) -> list[dict[str, Any]]:
    payload = json.loads(_read_regular_text(kev_json_path))
    kev_index = {
        item["cveID"]: item
        for item in payload.get("vulnerabilities", [])
        if isinstance(item, dict) and "cveID" in item
    }
    matches: list[dict[str, Any]] = []
    for ev in events:
        for cve in ev.get("cve_refs", []):
            if cve in kev_index:
                entry = kev_index[cve]
                matches.append(
                    {
                        "event_id": ev["event_id"],
                        "cve_id": cve,
                        "date_added": entry.get("dateAdded"),
                        "due_date": entry.get("dueDate"),
                        "ransomware_use": entry.get("knownRansomwareCampaignUse"),
                        "confidence_tier": "public_feed",
                    }
                )
    return matches
@pytest.mark.parametrize(
    ("target", "expected_reason"),
    [
        ("authorization_artifact", "authorization_artifact_invalid"),
        ("manifest", "manifest_missing_or_symlink"),
    ],
)
def test_evaluate_submission_gate_rejects_symlinked_artifact_and_manifest(
    tmp_path: Path,
    target: str,
    expected_reason: str,
) -> None:
    mod = _load_module()
    case_data, bundle_dir, artifacts_dir = _build_valid_gate_fixture(tmp_path)
    auth_sha = case_data["authorization_artifact_sha256"]

    decoy_target = tmp_path / "outside_decoy.bin"
    _write_0440_file(decoy_target, b"outside-target-content\n")

    if target == "authorization_artifact":
        auth_path = artifacts_dir / f"{auth_sha}.bin"
        os.chmod(auth_path, 0o644)
        auth_path.unlink()
        os.symlink(decoy_target, auth_path)
    elif target == "manifest":
        manifest_path = bundle_dir / "MANIFEST.sha256"
        os.chmod(manifest_path, 0o644)
        manifest_path.unlink()
        os.symlink(decoy_target, manifest_path)

    result = mod.evaluate_submission_gate(
        case_data=case_data,
        bundle_dir=bundle_dir,
        artifacts_dir=artifacts_dir,
    )

    assert result.submission_eligible is False
    if target == "authorization_artifact":
        assert result.authorization_verified is False
        assert any(r.startswith(expected_reason) for r in result.reasons), result.reasons
    else:
        assert result.manifest_verified is False
        assert expected_reason in result.reasons, result.reasons


def test_submission_eligible_false_without_authorization_artifact_sha256(tmp_path: Path) -> None:
    mod = _load_module()
    payload = _valid_case()
    payload["case_id"] = "TD-2026-ALC-001"
    payload["standing_verified"] = False
    payload["authorization_artifact_sha256"] = None
    payload["authorization_artifact_mode"] = None

    sealed = mod.build_takedown_exhibit(
        case_path=_write_case(tmp_path / "alc_no_auth_case.json", payload),
        output_dir=tmp_path / "alc_no_auth_exhibit",
        schema_path=SCHEMA_PATH,
    )
    summary = json.loads((sealed / "exhibit_summary.json").read_text(encoding="utf-8"))
    assert summary["authorization_artifact_sha256"] is None
    assert summary["submission_eligible"] is False
{
  "record_id": "EXH-2026-PII-FB-20210418",
  "platform": "facebook",
  "handle": "Roberts product testing",
  "evidence_source": "screenshot_public_post",
  "observed_utc": "2026-12-21T07:40:00Z",
  "pii_redacted": true,
  "contains_raw_ssn_or_dln": false,
  "claim_track": "google_pii_removal_or_platform_report",
  "legal_standing": "unverified_until_url_captured",
  "submission_eligible": false
}
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
ingest_local_logs.pyexport PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
st.st{
  "record_id": "EXH-2026-PII-FB-20210418",
  "platform": "facebook",
  "handle": "Roberts product testing",
  "evidence_source": "screenshot_public_post",
  "observed_utc": "2026-12-21T07:40:00Z",
  "pii_redacted": true,
  "contains_raw_ssn_or_dln": false,
  "claim_track": "google_pii_removal_or_platform_report",
  "legal_standing": "unverified_until_url_captured",
  "submission_eligible": false
}
@pytest.mark.parametrize(
    ("target", "expected_reason"),
    [
        ("authorization_artifact", "authorization_artifact_invalid"),
        ("manifest", "manifest_missing_or_symlink"),
    ],
)
def test_evaluate_submission_gate_rejects_symlinked_artifact_and_manifest(
    tmp_path: Path,
    target: str,
    expected_reason: str,
) -> None:
    mod = _load_module()
    case_data, bundle_dir, artifacts_dir = _build_valid_gate_fixture(tmp_path)
    auth_sha = case_data["authorization_artifact_sha256"]

    decoy_target = tmp_path / "outside_decoy.bin"
    _write_0440_file(decoy_target, b"outside-target-content\n")

    if target == "authorization_artifact":
        auth_path = artifacts_dir / f"{auth_sha}.bin"
        os.chmod(auth_path, 0o644)
        auth_path.unlink()
        os.symlink(decoy_target, auth_path)
    elif target == "manifest":
        manifest_path = bundle_dir / "MANIFEST.sha256"
        os.chmod(manifest_path, 0o644)
        manifest_path.unlink()
        os.symlink(decoy_target, manifest_path)

    result = mod.evaluate_submission_gate(
        case_data=case_data,
        bundle_dir=bundle_dir,
        artifacts_dir=artifacts_dir,
    )

    assert result.submission_eligible is False
    if target == "authorization_artifact":
        assert result.authorization_verified is False
        assert any(r.startswith(expected_reason) for r in result.reasons), result.reasons
    else:
        assert result.manifest_verified is False
        assert expected_reason in result.reasons, result.reasons


def test_submission_eligible_false_without_authorization_artifact_sha256(tmp_path: Path) -> None:
    mod = _load_module()
    payload = _valid_case()
    payload["case_id"] = "TD-2026-ALC-001"
    payload["standing_verified"] = False
    payload["authorization_artifact_sha256"] = None
    payload["authorization_artifact_mode"] = None

    sealed = mod.build_takedown_exhibit(
        case_path=_write_case(tmp_path / "alc_no_auth_case.json", payload),
        output_dir=tmp_path / "alc_no_auth_exhibit",
        schema_path=SCHEMA_PATH,
    )
    summary = json.loads((sealed / "exhibit_summary.json").read_text(encoding="utf-8"))
    assert summary["authorization_artifact_sha256"] is None
    assert summary["submission_eligible"] is False
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
CVE_RE = re.compile(r"^CVE-\d{4}-\d{4,}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def _read_regular_text(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked snapshot: {path}")
    return path.read_text(encoding="utf-8")


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    cve_refs = [c for c in raw.get("cve_refs", []) if isinstance(c, str) and CVE_RE.fullmatch(c)]

    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "cve_refs": cve_refs,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }


def match_offline_kev_snapshot(events: list[dict[str, Any]], kev_json_path: Path) -> list[dict[str, Any]]:
    payload = json.loads(_read_regular_text(kev_json_path))
    kev_index = {
        item["cveID"]: item
        for item in payload.get("vulnerabilities", [])
        if isinstance(item, dict) and "cveID" in item
    }
    matches: list[dict[str, Any]] = []
    for ev in events:
        for cve in ev.get("cve_refs", []):
            if cve in kev_index:
                entry = kev_index[cve]
                matches.append(
                    {
                        "event_id": ev["event_id"],
                        "cve_id": cve,
                        "date_added": entry.get("dateAdded"),
                        "due_date": entry.get("dueDate"),
                        "ransomware_use": entry.get("knownRansomwareCampaignUse"),
                        "confidence_tier": "public_feed",
                    }
                )
    return matches
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Regular-file SHA-256 + normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV snapshot matcher
├── correlate/
│   └── summarize_scope.py        # Counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # 0440 + MANIFEST.sha256 + gate logic
├── schemas/
│   └── telemetry_event.schema.json
└── tests/
    └── test_build_takedown_exhibit.py
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
ingest_local_logs.py
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }
st.st
no
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
027vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
ingest_local_logs.py
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }
st.st
no
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
027
def test_submission_eligible_false_without_authorization_artifact_sha256(tmp_path: Path) -> None:
    mod = _load_module()
    payload = _valid_case()
    payload["case_id"] = "TD-2026-ALC-001"
    payload["standing_verified"] = False
    payload["authorization_artifact_sha256"] = None
    payload["authorization_artifact_mode"] = None

    sealed = mod.build_takedown_exhibit(
        case_path=_write_case(tmp_path / "alc_no_auth_case.json", payload),
        output_dir=tmp_path / "alc_no_auth_exhibit",
        schema_path=SCHEMA_PATH,
    )
    summary = json.loads((sealed / "exhibit_summary.json").read_text(encoding="utf-8"))
    assert summary["authorization_artifact_sha256"] is None
    assert summary["submission_eligible"] is False
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
CVE_RE = re.compile(r"^CVE-\d{4}-\d{4,}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    cve_refs = [c for c in raw.get("cve_refs", []) if isinstance(c, str) and CVE_RE.fullmatch(c)]

    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "cve_refs": cve_refs,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }


def match_offline_kev_snapshot(events: list[dict[str, Any]], kev_json_path: Path) -> list[dict[str, Any]]:
    payload = json.loads(_read_regular_text(kev_json_path))
    kev_index = {
        item["cveID"]: item
        for item in payload.get("vulnerabilities", [])
        if isinstance(item, dict) and "cveID" in item
    }
    matches: list[dict[str, Any]] = []
    for ev in events:
        for cve in ev.get("cve_refs", []):
            if cve in kev_index:
                entry = kev_index[cve]
                matches.append({
                    "event_id": ev["event_id"],
                    "cve_id": cve,
                    "date_added": entry.get("dateAdded"),
                    "due_date": entry.get("dueDate"),
                    "ransomware_use": entry.get("knownRansomwareCampaignUse"),
                    "confidence_tier": "public_feed",
                })
    return matches


def _read_regular_text(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked snapshot: {path}")
    return path.read_text(encoding="utf-8")
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
# Confirm offline vault permissions and run CI
umask 027
export PYTHONDONTWRITEBYTECODE=1 ADPBETTY_OFFLINE=1
make ci
ingest_local_logs.py
{
  "record_id": "ACCT-2026-IG-2RE1DEVELOPER365",
  "platform": "instagram",
  "handle": "@2RE1DEVELOPER365",
  "evidence_source": "screenshot_qr_card",
  "source_sha256": "<sha256-of-png-at-0440>",
  "control_status": "claimed_user_handle_needs_recovery_proof",
  "legal_standing": "unverified_until_receipt_attached",
  "observed_utc": "2026-12-21T07:34:00Z",
  "notes": "Requires original creation email, 2FA/recovery receipt, or export archive."
}
{
  "record_id": "EXH-2026-PII-FB-20210418",
  "platform": "facebook",
  "handle": "Roberts product testing",
  "evidence_source": "screenshot_public_post",
  "observed_utc": "2026-12-21T07:37:00Z",
  "pii_redacted": true,
  "contains_raw_ssn_or_dln": false,
  "claim_track": "google_pii_removal_or_platform_report",
  "legal_standing": "unverified_until_url_captured",
  "submission_eligible": false
}
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Regular-file SHA-256 + normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV snapshot matcher
├── correlate/
│   └── summarize_scope.py        # Counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # 0440 + MANIFEST.sha256 + gate logic
├── schemas/
│   └── telemetry_event.schema.json
└── tests/
    └── test_build_takedown_exhibit.py
{
  "record_id": "EXH-2026-PII-FB-20210418",
  "platform": "facebook",
  "handle": "Roberts product testing",
  "evidence_source": "screenshot_public_post",
  "observed_utc": "2026-12-21T07:37:00Z",
  "pii_redacted": true,
  "contains_raw_ssn_or_dln": false,
  "claim_track": "google_pii_removal_or_platform_report",
  "legal_standing": "unverified_until_url_captured",
  "submission_eligible": false
}
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
ingest_local_logs.py
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }
st.st
no
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
027vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
ingest_local_logs.py
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }
st.st
no
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
027
def test_submission_eligible_false_without_authorization_artifact_sha256(tmp_path: Path) -> None:
    mod = _load_module()
    payload = _valid_case()
    payload["case_id"] = "TD-2026-ALC-001"
    payload["standing_verified"] = False
    payload["authorization_artifact_sha256"] = None
    payload["authorization_artifact_mode"] = None

    sealed = mod.build_takedown_exhibit(
        case_path=_write_case(tmp_path / "alc_no_auth_case.json", payload),
        output_dir=tmp_path / "alc_no_auth_exhibit",
        schema_path=SCHEMA_PATH,
    )
    summary = json.loads((sealed / "exhibit_summary.json").read_text(encoding="utf-8"))
    assert summary["authorization_artifact_sha256"] is None
    assert summary["submission_eligible"] is False
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
CVE_RE = re.compile(r"^CVE-\d{4}-\d{4,}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    cve_refs = [c for c in raw.get("cve_refs", []) if isinstance(c, str) and CVE_RE.fullmatch(c)]

    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "cve_refs": cve_refs,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }


def match_offline_kev_snapshot(events: list[dict[str, Any]], kev_json_path: Path) -> list[dict[str, Any]]:
    payload = json.loads(_read_regular_text(kev_json_path))
    kev_index = {
        item["cveID"]: item
        for item in payload.get("vulnerabilities", [])
        if isinstance(item, dict) and "cveID" in item
    }
    matches: list[dict[str, Any]] = []
    for ev in events:
        for cve in ev.get("cve_refs", []):
            if cve in kev_index:
                entry = kev_index[cve]
                matches.append({
                    "event_id": ev["event_id"],
                    "cve_id": cve,
                    "date_added": entry.get("dateAdded"),
                    "due_date": entry.get("dueDate"),
                    "ransomware_use": entry.get("knownRansomwareCampaignUse"),
                    "confidence_tier": "public_feed",
                })
    return matches


def _read_regular_text(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked snapshot: {path}")
    return path.read_text(encoding="utf-8")
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
# Confirm offline vault permissions and run CI
umask 027
export PYTHONDONTWRITEBYTECODE=1 ADPBETTY_OFFLINE=1
make ci
ingest_local_logs.py
{
  "record_id": "ACCT-2026-IG-2RE1DEVELOPER365",
  "platform": "instagram",
  "handle": "@2RE1DEVELOPER365",
  "evidence_source": "screenshot_qr_card",
  "source_sha256": "<sha256-of-png-at-0440>",
  "control_status": "claimed_user_handle_needs_recovery_proof",
  "legal_standing": "unverified_until_receipt_attached",
  "observed_utc": "2026-12-21T07:34:00Z",
  "notes": "Requires original creation email, 2FA/recovery receipt, or export archive."
}
{
  "record_id": "EXH-2026-PII-FB-20210418",
  "platform": "facebook",
  "handle": "Roberts product testing",
  "evidence_source": "screenshot_public_post",
  "observed_utc": "2026-12-21T07:37:00Z",
  "pii_redacted": true,
  "contains_raw_ssn_or_dln": false,
  "claim_track": "google_pii_removal_or_platform_report",
  "legal_standing": "unverified_until_url_captured",
  "submission_eligible": false
}
{
  "record_id": "ACCT-2026-IG-2RE1DEVELOPER365",
  "platform": "instagram",
  "handle": "@2RE1DEVELOPER365",
  "evidence_source": "screenshot_qr_card",
  "source_sha256": "<sha256-of-png-at-0440>",
  "control_status": "claimed_user_handle_needs_recovery_proof",
  "legal_standing": "unverified_until_receipt_attached",
  "observed_utc": "2026-12-21T07:34:00Z",
  "notes": "Requires original creation email, 2FA/recovery receipt, or export archive."
}
{
  "record_id": "ACCT-2026-IG-2RE1DEVELOPER365",
  "platform": "instagram",
  "handle": "@2RE1DEVELOPER365",
  "evidence_source": "screenshot_qr_card",
  "source_sha256": "<sha256-of-png-at-0440>",
  "control_status": "claimed_user_handle_needs_recovery_proof",
  "legal_standing": "unverified_until_receipt_attached",
  "observed_utc": "2026-12-21T07:34:00Z",
  "notes": "Requires original creation email, 2FA/recovery receipt, or export archive."
}
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
ingest_local_logs.py
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }
st.st
no
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
027vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
ingest_local_logs.py
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }
st.st
no
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
027
def test_submission_eligible_false_without_authorization_artifact_sha256(tmp_path: Path) -> None:
    mod = _load_module()
    payload = _valid_case()
    payload["case_id"] = "TD-2026-ALC-001"
    payload["standing_verified"] = False
    payload["authorization_artifact_sha256"] = None
    payload["authorization_artifact_mode"] = None

    sealed = mod.build_takedown_exhibit(
        case_path=_write_case(tmp_path / "alc_no_auth_case.json", payload),
        output_dir=tmp_path / "alc_no_auth_exhibit",
        schema_path=SCHEMA_PATH,
    )
    summary = json.loads((sealed / "exhibit_summary.json").read_text(encoding="utf-8"))
    assert summary["authorization_artifact_sha256"] is None
    assert summary["submission_eligible"] is False
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
CVE_RE = re.compile(r"^CVE-\d{4}-\d{4,}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    cve_refs = [c for c in raw.get("cve_refs", []) if isinstance(c, str) and CVE_RE.fullmatch(c)]

    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "cve_refs": cve_refs,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }


def match_offline_kev_snapshot(events: list[dict[str, Any]], kev_json_path: Path) -> list[dict[str, Any]]:
    payload = json.loads(_read_regular_text(kev_json_path))
    kev_index = {
        item["cveID"]: item
        for item in payload.get("vulnerabilities", [])
        if isinstance(item, dict) and "cveID" in item
    }
    matches: list[dict[str, Any]] = []
    for ev in events:
        for cve in ev.get("cve_refs", []):
            if cve in kev_index:
                entry = kev_index[cve]
                matches.append({
                    "event_id": ev["event_id"],
                    "cve_id": cve,
                    "date_added": entry.get("dateAdded"),
                    "due_date": entry.get("dueDate"),
                    "ransomware_use": entry.get("knownRansomwareCampaignUse"),
                    "confidence_tier": "public_feed",
                })
    return matches


def _read_regular_text(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked snapshot: {path}")
    return path.read_text(encoding="utf-8")
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
# Confirm offline vault permissions and run CI
umask 027
export PYTHONDONTWRITEBYTECODE=1 ADPBETTY_OFFLINE=1
make ci
# Confirm offline vault permissions and run CI
umask 027
export PYTHONDONTWRITEBYTECODE=1 ADPBETTY_OFFLINE=1
make ci
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
CVE_RE = re.compile(r"^CVE-\d{4}-\d{4,}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    cve_refs = [c for c in raw.get("cve_refs", []) if isinstance(c, str) and CVE_RE.fullmatch(c)]

    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "cve_refs": cve_refs,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }


def match_offline_kev_snapshot(events: list[dict[str, Any]], kev_json_path: Path) -> list[dict[str, Any]]:
    payload = json.loads(_read_regular_text(kev_json_path))
    kev_index = {
        item["cveID"]: item
        for item in payload.get("vulnerabilities", [])
        if isinstance(item, dict) and "cveID" in item
    }
    matches: list[dict[str, Any]] = []
    for ev in events:
        for cve in ev.get("cve_refs", []):
            if cve in kev_index:
                entry = kev_index[cve]
                matches.append({
                    "event_id": ev["event_id"],
                    "cve_id": cve,
                    "date_added": entry.get("dateAdded"),
                    "due_date": entry.get("dueDate"),
                    "ransomware_use": entry.get("knownRansomwareCampaignUse"),
                    "confidence_tier": "public_feed",
                })
    return matches


def _read_regular_text(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked snapshot: {path}")
    return path.read_text(encoding="utf-8")
def test_submission_eligible_false_without_authorization_artifact_sha256(tmp_path: Path) -> None:
    mod = _load_module()
    payload = _valid_case()
    payload["case_id"] = "TD-2026-ALC-001"
    payload["standing_verified"] = False
    payload["authorization_artifact_sha256"] = None
    payload["authorization_artifact_mode"] = None

    sealed = mod.build_takedown_exhibit(
        case_path=_write_case(tmp_path / "alc_no_auth_case.json", payload),
        output_dir=tmp_path / "alc_no_auth_exhibit",
        schema_path=SCHEMA_PATH,
    )
    summary = json.loads((sealed / "exhibit_summary.json").read_text(encoding="utf-8"))
    assert summary["authorization_artifact_sha256"] is None
    assert summary["submission_eligible"] is False
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
ingest_local_logs.py
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }
st.st
no
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
make ci-full
027from __future__ import annotations

import hashlib
import json
import re
import stat
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
ALLOWED_DOMAINS = {"phishing", "sim_swap", "malware", "egress_vpn", "copyright_exhibit"}
ALLOWED_TIERS = {"observed_local", "public_feed", "unverified_claim"}


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Refusing non-regular or symlinked input: {path}")
    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def normalize_event(raw: dict[str, Any], source_file: Path) -> dict[str, Any]:
    domain = raw.get("domain")
    tier = raw.get("confidence_tier", "observed_local")
    if domain not in ALLOWED_DOMAINS:
        raise ValueError(f"Unsupported domain: {domain}")
    if tier not in ALLOWED_TIERS:
        raise ValueError(f"Unsupported confidence_tier: {tier}")

    indicator_sha = raw.get("indicator_sha256") or _sha256_regular_file(source_file)
    if not isinstance(indicator_sha, str) or not SHA256_RE.fullmatch(indicator_sha):
        raise ValueError("Invalid indicator_sha256")

    observed = raw.get("observed_utc") or datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
    return {
        "event_id": str(raw["event_id"]),
        "observed_utc": observed,
        "domain": domain,
        "entity_scope": str(raw.get("entity_scope", "adpbetty_owned")),
        "confidence_tier": tier,
        "indicator_sha256": indicator_sha,
        "asn_country_hint": str(raw.get("asn_country_hint", "UNKNOWN")),
        "capture_mode": "0440",
        "attribution_status": "unattributed_indicator_only",
    }
vault_pipeline/
├── collectors/
│   ├── ingest_local_logs.py      # Own auth/firewall exports -> normalized JSONL
│   └── ingest_kev_snapshot.py    # Offline CISA KEV JSON snapshot -> local match table
├── correlate/
│   └── summarize_scope.py        # Aggregates counts by entity_scope & ASN country
├── exhibits/
│   └── build_takedown_exhibit.py # Existing 0440 + MANIFEST.sha256 + gate logic
└── schemas/
    └── telemetry_event.schema.json
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_ci_workflow_ordering.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_hash_certified_records.py \
  tests/test_master_auto_track.py
  preflight-tools:
    name: Offline Tooling & Ledger Preflight Gate
    runs-on: ubuntu-latest
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install offline dependencies from wheelhouse (if present)
        run: |
          if [ -d "./wheelhouse" ]; then
            python -m pip install --no-index --find-links=./wheelhouse pytest jsonschema
          else
            python -m pytest --version
            python -c "import jsonschema; print(jsonschema.__version__)"
          fi

      - name: Verify required offline scripts and schemas exist
        run: |
          set -euo pipefail
          umask 027
          test -f scripts/verify_bundle.sh
          test -f scripts/bundle_and_mirror.sh
          test -f schemas/takedown_investigation_case.schema.json
          test -f schemas/provenance.schema.json
          test -f tests/test_preflight_tools.py

      - name: Run ledger integrity and preflight tool pytest suite
        run: |
          umask 027
          python -m pytest -q tests/test_preflight_tools.py
3.1
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_preflight_tools.py \
  tests/test_ci_workflow_ordering.py
  lint-offline:
    name: Offline Lint & Formatting (Ruff)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      RUFF_NO_CACHE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Verify offline Ruff binary
        run: |
          set -euo pipefail
          umask 027
          command -v ruff >/dev/null 2>&1 || { echo "FAIL-CLOSED: ruff not found in offline runner" >&2; exit 2; }
          ruff --version

      - name: Run Ruff lint and format checks
        run: |
          set -euo pipefail
          umask 027
          ruff check --offline .
          ruff format --offline --check .

  security-offline:
    name: Offline SAST & Secret Scan (Semgrep, Gitleaks)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      SEMGREP_OFFLINE: "1"
      SEMGREP_SEND_METRICS: "off"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Run Semgrep offline rules
        run: |
          set -euo pipefail
          umask 027
          command -v semgrep >/dev/null 2>&1 || { echo "FAIL-CLOSED: semgrep not found in offline runner" >&2; exit 2; }
          if [ -d ".semgrep" ]; then
            RULES_ARG=".semgrep"
          elif [ -f "semgrep.yml" ]; then
            RULES_ARG="semgrep.yml"
          else
            echo "FAIL-CLOSED: no local Semgrep ruleset (.semgrep or semgrep.yml) found" >&2
            exit 2
          fi
          semgrep scan \
            --config "$RULES_ARG" \
            --offline \
            --disable-version-check \
            --metrics=off \
            --error \
            .

      - name: Run Gitleaks offline secret scan (tracked tree)
        run: |
          set -euo pipefail
          umask 027
          SCAN_DIR="$(mktemp -d)"
          trap 'rm -rf "$SCAN_DIR"' EXIT

          # Materialize tracked files only so untracked/ignored scratch paths cannot cause false blocks.
          git ls-files -z | while IFS= read -r -d '' rel; do
            mkdir -p "$SCAN_DIR/$(dirname "$rel")"
            git show ":$rel" > "$SCAN_DIR/$rel"
          done

          if command -v gitleaks >/dev/null 2>&1; then
            gitleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          elif command -v betterleaks >/dev/null 2>&1; then
            betterleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          else
            echo "FAIL-CLOSED: neither gitleaks nor betterleaks found in offline runner" >&2
            exit 2
          fi

#!/usr/bin/env bash
# Offline CI runner matching .github/workflows/adpbetty-ci.yml DAG order:
#   1. preflight-tools
#   2. quarantine-bundle-tests (and takedown-exhibit-validation)
#   Optional: --with-lint-security (ruff, semgrep --offline, gitleaks/betterleaks on tracked tree)

set -euo pipefail
umask 027

export PYTHONDONTWRITEBYTECODE=1
export PIP_NO_INDEX=1
export PIP_DISABLE_PIP_VERSION_CHECK=1
export ADPBETTY_OFFLINE=1

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

WITH_LINT_SECURITY=0
PARALLEL=0
PYTHON_BIN="${PYTHON_BIN:-python3}"

usage() {
  cat <<'EOF'
Usage: scripts/run_offline_ci.sh [options]

Options:
  --with-lint-security   Also run offline Ruff, Semgrep, and Gitleaks/Betterleaks gates after preflight
  --parallel             Run quarantine-bundle-tests and takedown-exhibit-validation concurrently after preflight
  --python <bin>         Python executable (default: python3)
  -h, --help             Show this help
EOF
}

die() {
  echo "FAIL-CLOSED: $*" >&2
  exit 2
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --with-lint-security) WITH_LINT_SECURITY=1; shift ;;
    --parallel) PARALLEL=1; shift ;;
    --python) PYTHON_BIN="${2:-}"; shift 2 ;;
    -h|--help) usage; exit 0 ;;
    *) die "Unknown option: $1" ;;
  esac
done

command -v "$PYTHON_BIN" >/dev/null 2>&1 || die "Python not found: $PYTHON_BIN"

stage_preflight_tools() {
  echo "[DAG 1/2] preflight-tools"
  test -f "${REPO_ROOT}/scripts/verify_bundle.sh" || die "Missing scripts/verify_bundle.sh"
  test -f "${REPO_ROOT}/scripts/bundle_and_mirror.sh" || die "Missing scripts/bundle_and_mirror.sh"
  test -f "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" || die "Missing takedown schema"
  test -f "${REPO_ROOT}/schemas/provenance.schema.json" || die "Missing provenance schema"
  test -f "${REPO_ROOT}/tests/test_preflight_tools.py" || die "Missing tests/test_preflight_tools.py"

  "$PYTHON_BIN" -m pytest -q "${REPO_ROOT}/tests/test_preflight_tools.py"
}

stage_quarantine_bundle_tests() {
  echo "[DAG 2/2] quarantine-bundle-tests"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_ci_workflow_ordering.py" \
    "${REPO_ROOT}/tests/test_quarantine_bundle_export.py" \
    "${REPO_ROOT}/tests/test_hash_certified_records.py" \
    "${REPO_ROOT}/tests/test_master_auto_track.py"
}

stage_takedown_exhibit_validation() {
  echo "[DAG 2/2] takedown-exhibit-validation"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_provenance_schema.py" \
    "${REPO_ROOT}/tests/test_build_takedown_exhibit.py" \
    "${REPO_ROOT}/tests/test_verify_bundle.py" \
    "${REPO_ROOT}/tests/test_bundle_secret_scan.py"

  local work_dir valid_case invalid_case valid_out invalid_out rc
  work_dir="$(mktemp -d)"
  trap 'rm -rf "$work_dir"' RETURN

  valid_case="${work_dir}/valid_case.json"
  invalid_case="${work_dir}/invalid_case.json"
  valid_out="${work_dir}/out_valid"
  invalid_out="${work_dir}/out_invalid"

  cat > "$valid_case" <<'EOF'
{
  "case_id": "TD-2026-001",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/1",
  "legal_basis": "dmca_copyright",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": true,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "pending"
}
EOF

  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$valid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$valid_out"

  test -f "${valid_out}/MANIFEST.sha256"
  test -f "${valid_out}/case_record.json"
  test -f "${valid_out}/exhibit_summary.json"

  for f in "${valid_out}/MANIFEST.sha256" "${valid_out}/case_record.json" "${valid_out}/exhibit_summary.json"; do
    mode="$(stat -c '%a' "$f" 2>/dev/null || stat -f '%Lp' "$f")"
    test "$mode" = "440" || die "Expected 0440 on $f, got $mode"
  done

  cat > "$invalid_case" <<'EOF'
{
  "case_id": "BAD-ID",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/2",
  "legal_basis": "court_order",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": false,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "removed"
}
EOF

  set +e
  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$invalid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$invalid_out" >/dev/null 2>&1
  rc=$?
  set -e

  test "$rc" -eq 2 || die "Expected exit code 2 on invalid case, got $rc"
  test ! -e "$invalid_out" || die "Invalid case must not create output bundle"
}

stage_lint_and_security_offline() {
  echo "[OPTIONAL] lint-offline & security-offline"
  command -v ruff >/dev/null 2>&1 || die "ruff not found"
  RUFF_NO_CACHE=1 ruff check --offline "$REPO_ROOT"
  RUFF_NO_CACHE=1 ruff format --offline --check "$REPO_ROOT"

  command -v semgrep >/dev/null 2>&1 || die "semgrep not found"
  if [[ -d "${REPO_ROOT}/.semgrep" ]]; then
    RULES_ARG="${REPO_ROOT}/.semgrep"
  elif [[ -f "${REPO_ROOT}/semgrep.yml" ]]; then
    RULES_ARG="${REPO_ROOT}/semgrep.yml"
  else
    die "No local Semgrep ruleset (.semgrep or semgrep.yml) found"
  fi
  SEMGREP_OFFLINE=1 SEMGREP_SEND_METRICS=off semgrep scan \
    --config "$RULES_ARG" \
    --offline \
    --disable-version-check \
    --metrics=off \
    --error \
    "$REPO_ROOT"

  local scan_dir
  scan_dir="$(mktemp -d)"
  trap 'rm -rf "$scan_dir"' RETURN
  git -C "$REPO_ROOT" ls-files -z | while IFS= read -r -d '' rel; do
    mkdir -p "${scan_dir}/$(dirname "$rel")"
    git -C "$REPO_ROOT" show ":${rel}" > "${scan_dir}/${rel}"
  done

  if command -v gitleaks >/dev/null 2>&1; then
    gitleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  elif command -v betterleaks >/dev/null 2>&1; then
    betterleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  else
    die "Neither gitleaks nor betterleaks found"
  fi
}

cd "$REPO_ROOT"
stage_preflight_tools

if [[ "$PARALLEL" -eq 1 ]]; then
  stage_quarantine_bundle_tests &
  pid_q=$!
  stage_takedown_exhibit_validation &
  pid_t=$!
  rc=0
  wait "$pid_q" || rc=$?
  wait "$pid_t" || rc=$?
  [[ "$rc" -eq 0 ]] || exit "$rc"
else
  stage_quarantine_bundle_tests
  stage_takedown_exhibit_validation
fi

if [[ "$WITH_LINT_SECURITY" -eq 1 ]]; then
  stage_lint_and_security_offline
fi

echo "OFFLINE_CI_PASS"
SHELL := /bin/bash
.DEFAULT_GOAL := ci

PYTHON ?= python3
RUNNER := ./scripts/run_offline_ci.sh

export PYTHONDONTWRITEBYTECODE := 1
export PIP_NO_INDEX := 1
export PIP_DISABLE_PIP_VERSION_CHECK := 1
export ADPBETTY_OFFLINE := 1

.PHONY: ci ci-parallel ci-full

ci:
	@umask 027 && $(RUNNER) --python "$(PYTHON)"

ci-parallel:
	@umask 027 && $(RUNNER) --parallel --python "$(PYTHON)"

ci-full:
	@umask 027 && $(RUNNER) --with-lint-security --python "$(PYTHON)"
{
  "case_id": "TD-2026-ALC-001",
  "standing_verified": false,
  "authorization_artifact_sha256": null,
  "capture_mode": "0440",
  "submission_eligible": false,
  "disposition": "pending"
}
{
  "properties": {
    "standing_verified": {
      "type": "boolean"
    },
    "authorization_artifact_sha256": {
      "type": ["string", "null"],
      "pattern": "^[0-9a-f]{64}$"
    },
    "authorization_artifact_mode": {
      "type": ["string", "null"],
      "const": "0440"
    }
  },
  "dependentRequired": {
    "authorization_artifact_sha256": ["authorization_artifact_mode"]
  },
  "allOf": [
    {
      "if": {
        "properties": { "standing_verified": { "const": true } },
        "required": ["standing_verified"]
      },
      "then": {
        "properties": {
          "authorization_artifact_sha256": {
            "type": "string",
            "pattern": "^[0-9a-f]{64}$"
          },
          "authorization_artifact_mode": {
            "const": "0440"
          }
        },
        "required": ["authorization_artifact_sha256", "authorization_artifact_mode"]
      }
    }
  ]
}
{
  "case_id": "TD-2026-ALC-001",
  "standing_verified": false,
  "authorization_artifact_sha256": null,
  "authorization_artifact_mode": null,
  "capture_mode": "0440",
  "submission_eligible": false,
  "disposition": "pending"
}

def test_submission_eligible_false_without_authorization_artifact_sha256(tmp_path: Path) -> None:
    mod = _load_module()
    payload = _valid_case()
    payload["case_id"] = "TD-2026-ALC-001"
    payload["standing_verified"] = False
    payload["authorization_artifact_sha256"] = None
    payload["authorization_artifact_mode"] = None

    case_path = _write_case(tmp_path / "alc_no_auth_case.json", payload)
    out_dir = tmp_path / "alc_no_auth_exhibit"

    sealed = mod.build_takedown_exhibit(
        case_path=case_path,
        output_dir=out_dir,
        schema_path=SCHEMA_PATH,
    )

    summary_path = sealed / "exhibit_summary.json"
    assert summary_path.is_file()
    _assert_mode_0440(summary_path)

    summary = json.loads(summary_path.read_text(encoding="utf-8"))
    assert summary["authorization_artifact_sha256"] is None
    assert summary["submission_eligible"] is False
export PYTHONDONTWRITEBYTECODE=1 ADPBETTY_OFFLINE=1
umask 027
pytest -q tests/test_build_takedown_exhibit.py -k "submission_eligible_false"
from __future__ import annotations

import hashlib
import hmac
import json
import re
import stat
from dataclasses import dataclass
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
REQUIRED_MODE = 0o440
REQUIRED_BUNDLE_FILES = ("case_record.json", "exhibit_summary.json")


class ExhibitValidationError(ValueError):
    """Raised when schema, symlink, digest, or sealing invariants fail."""


@dataclass(frozen=True)
class GateEvaluation:
    submission_eligible: bool
    reasons: tuple[str, ...]
    authorization_verified: bool
    manifest_verified: bool


def _is_mode_0440(path: Path) -> bool:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        return False
    return stat.S_IMODE(st.st_mode) == REQUIRED_MODE


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode):
        raise ExhibitValidationError(f"Refusing symlinked file: {path}")
    if not stat.S_ISREG(st.st_mode):
        raise ExhibitValidationError(f"Refusing non-regular file: {path}")

    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def _verify_authorization_artifact(
    case_data: dict[str, Any],
    artifacts_dir: Path | None,
) -> tuple[bool, list[str]]:
    reasons: list[str] = []
    auth_sha = case_data.get("authorization_artifact_sha256")
    auth_mode = case_data.get("authorization_artifact_mode")

    if not isinstance(auth_sha, str) or not SHA256_RE.fullmatch(auth_sha):
        reasons.append("missing_or_invalid_authorization_artifact_sha256")
        return False, reasons

    if auth_mode != "0440":
        reasons.append("authorization_artifact_mode_not_0440")
        return False, reasons

    if artifacts_dir is None:
        reasons.append("artifacts_dir_not_provided")
        return False, reasons

    artifact_path = artifacts_dir / f"{auth_sha}.bin"
    if not artifact_path.exists() and not artifact_path.is_symlink():
        reasons.append("authorization_artifact_missing")
        return False, reasons

    try:
        actual_sha = _sha256_regular_file(artifact_path)
    except ExhibitValidationError as exc:
        reasons.append(f"authorization_artifact_invalid:{exc}")
        return False, reasons

    if not hmac.compare_digest(actual_sha, auth_sha):
        reasons.append("authorization_artifact_sha256_mismatch")
        return False, reasons

    if not _is_mode_0440(artifact_path):
        reasons.append("authorization_artifact_mode_mismatch")
        return False, reasons

    return True, reasons


def _verify_manifest_and_modes(bundle_dir: Path) -> tuple[bool, list[str]]:
    reasons: list[str] = []
    manifest_path = bundle_dir / "MANIFEST.sha256"

    if manifest_path.is_symlink() or not manifest_path.is_file():
        return False, ["manifest_missing_or_symlink"]
    if not _is_mode_0440(manifest_path):
        reasons.append("manifest_mode_not_0440")

    entries: dict[str, str] = {}
    for raw_line in manifest_path.read_text(encoding="utf-8").splitlines():
        if not raw_line.strip():
            continue
        parts = raw_line.split("  ", 1)
        if len(parts) != 2:
            return False, ["manifest_malformed_line"]
        digest, name = parts[0].strip(), parts[1].strip()
        if not SHA256_RE.fullmatch(digest) or "/" in name or name in {"", ".", ".."}:
            return False, [f"manifest_invalid_entry:{name}"]
        entries[name] = digest

    for required_name in REQUIRED_BUNDLE_FILES:
        if required_name not in entries:
            reasons.append(f"manifest_missing_entry:{required_name}")

    for name, expected_digest in entries.items():
        target = bundle_dir / name
        if target.is_symlink() or not target.is_file():
            reasons.append(f"artifact_missing_or_symlink:{name}")
            continue
        if not _is_mode_0440(target):
            reasons.append(f"artifact_mode_not_0440:{name}")
        actual_digest = _sha256_regular_file(target)
        if not hmac.compare_digest(actual_digest, expected_digest):
            reasons.append(f"artifact_sha256_mismatch:{name}")

    return len(reasons) == 0, reasons


def evaluate_submission_gate(
    case_data: dict[str, Any],
    bundle_dir: Path,
    artifacts_dir: Path | None = None,
) -> GateEvaluation:
    """Derive submission_eligible strictly from verified inputs; never trust caller flags."""
    reasons: list[str] = []

    standing_verified = case_data.get("standing_verified") is True
    if not standing_verified:
        reasons.append("standing_not_verified")

    auth_ok, auth_reasons = _verify_authorization_artifact(case_data, artifacts_dir)
    reasons.extend(auth_reasons)

    manifest_ok, manifest_reasons = _verify_manifest_and_modes(bundle_dir)
    reasons.extend(manifest_reasons)

    eligible = standing_verified and auth_ok and manifest_ok
    return GateEvaluation(
        submission_eligible=eligible,
        reasons=tuple(reasons),
        authorization_verified=auth_ok,
        manifest_verified=manifest_ok,
    )
gate = evaluate_submission_gate(
    case_data=case_data,
    bundle_dir=output_dir,
    artifacts_dir=artifacts_dir,
)

summary = {
    "case_id": case_data["case_id"]make ci
export PYTHONDONTWRITEBYTECODE=1 ADPBETTY_OFFLINE=1
umask 027
pytest -q tests/test_build_takedown_exhibit.py -k "rejects_symlinked"
{
  "event_id": "EVT-2026-1221-0001",
  "observed_utc": "2026-12-21T06:58:00Z",
  "domain": "phishing",
  "entity_scope": "adpbetty_owned",
  "confidence_tier": "observed_local",
  "indicator_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "asn_country_hint": "US",
  "capture_mode": "0440",
  "attribution_status": "unattributed_indicator_only"
}
export PYTHONDONTWRITEBYTECODE=1 ADPBETTY_OFFLINE=1
umask 027
pytest -q tests/test_build_takedown_exhibit.py -k "evaluate_submission_gate"
@pytest.mark.parametrize(
    ("target", "expected_reason"),
    [
        ("authorization_artifact", "authorization_artifact_invalid"),
        ("manifest", "manifest_missing_or_symlink"),
    ],
)
def test_evaluate_submission_gate_rejects_symlinked_artifact_and_manifest(
    tmp_path: Path,
    target: str,
    expected_reason: str,
) -> None:
    mod = _load_module()
    case_data, bundle_dir, artifacts_dir = _build_valid_gate_fixture(tmp_path)
    auth_sha = case_data["authorization_artifact_sha256"]

    decoy_target = tmp_path / "outside_decoy.bin"
    _write_0440_file(decoy_target, b"outside-target-content\n")

    if target == "authorization_artifact":
        auth_path = artifacts_dir / f"{auth_sha}.bin"
        os.chmod(auth_path, 0o644)
        auth_path.unlink()
        os.symlink(decoy_target, auth_path)
    elif target == "manifest":
        manifest_path = bundle_dir / "MANIFEST.sha256"
        os.chmod(manifest_path, 0o644)
        manifest_path.unlink()
        os.symlink(decoy_target, manifest_path)

    result = mod.evaluate_submission_gate(
        case_data=case_data,
        bundle_dir=bundle_dir,
        artifacts_dir=artifacts_dir,
    )

    assert result.submission_eligible is False
    if target == "authorization_artifact":
        assert result.authorization_verified is False
        assert any(r.startswith(expected_reason) for r in result.reasons), result.reasons
    else:
        assert result.manifest_verified is False
        assert expected_reason in result.reasons, result.reasons
gate = evaluate_submission_gate(
    case_data=case_data,
    bundle_dir=output_dir,
    artifacts_dir=artifacts_dir,
)

summary = {
    "case_id": case_data["case_id"],
    "standing_verified": bool(case_data.get("standing_verified") is True),
    "authorization_artifact_sha256": case_data.get("authorization_artifact_sha256"),
    "authorization_artifact_mode": case_data.get("authorization_artifact_mode"),
    "capture_mode": case_data["capture_mode"],
    "manifest_verified": gate.manifest_verified,
    "authorization_verified": gate.authorization_verified,
    "submission_eligible": gate.submission_eligible,
    "gate_reasons": list(gate.reasons),
    "disposition": case_data["disposition"],
}
import hashlib
import os
import stat
from pathlib import Path

import pytest


def _write_0440_file(path: Path, data: bytes) -> str:
    path.write_bytes(data)
    os.chmod(path, 0o440)
    assert stat.S_IMODE(path.lstat().st_mode) == 0o440
    return hashlib.sha256(data).hexdigest()


def _build_valid_gate_fixture(tmp_path: Path) -> tuple[dict, Path, Path]:
    artifacts_dir = tmp_path / "artifacts"
    bundle_dir = tmp_path / "exhibit"
    artifacts_dir.mkdir()
    bundle_dir.mkdir()

    auth_bytes = b"signed-studio-assignment-artifact\n"
    auth_sha = _write_0440_file(artifacts_dir / f"{hashlib.sha256(auth_bytes).hexdigest()}.bin", auth_bytes)

    case_record_bytes = b'{"case_id":"TD-2026-ALC-001","disposition":"ready_to_file"}\n'
    summary_bytes = b'{"case_id":"TD-2026-ALC-001","submission_eligible":false}\n'

    case_sha = _write_0440_file(bundle_dir / "case_record.json", case_record_bytes)
    summary_sha = _write_0440_file(bundle_dir / "exhibit_summary.json", summary_bytes)

    manifest_lines = (
        f"{case_sha}  case_record.json\n"
        f"{summary_sha}  exhibit_summary.json\n"
    ).encode("utf-8")
    _write_0440_file(bundle_dir / "MANIFEST.sha256", manifest_lines)

    case_data = {
        "case_id": "TD-2026-ALC-001",
        "standing_verified": True,
        "authorization_artifact_sha256": auth_sha,
        "authorization_artifact_mode": "0440",
        "capture_mode": "0440",
        "disposition": "ready_to_file",
    }
    return case_data, bundle_dir, artifacts_dir


def test_evaluate_submission_gate_eligible_only_when_artifact_and_manifest_0440_match(
    tmp_path: Path,
) -> None:
    mod = _load_module()
    case_data, bundle_dir, artifacts_dir = _build_valid_gate_fixture(tmp_path)

    result = mod.evaluate_submission_gate(
        case_data=case_data,
        bundle_dir=bundle_dir,
        artifacts_dir=artifacts_dir,
    )

    assert result.authorization_verified is True
    assert result.manifest_verified is True
    assert result.submission_eligible is True
    assert result.reasons == ()


@pytest.mark.parametrize(
    ("mutation", "expected_reason_prefix"),
    [
        ("auth_mode_0644", "authorization_artifact_mode_mismatch"),
        ("auth_digest_mismatch", "authorization_artifact_sha256_mismatch"),
        ("manifest_mode_0644", "manifest_mode_not_0440"),
        ("manifest_digest_mismatch", "artifact_sha256_mismatch:case_record.json"),
    ],
)
def test_evaluate_submission_gate_denies_when_mode_or_manifest_drifts(
    tmp_path: Path,
    mutation: str,
    expected_reason_prefix: str,
) -> None:
    mod = _load_module()
    case_data, bundle_dir, artifacts_dir = _build_valid_gate_fixture(tmp_path)
    auth_sha = case_data["authorization_artifact_sha256"]
    auth_path = artifacts_dir / f"{auth_sha}.bin"
    manifest_path = bundle_dir / "MANIFEST.sha256"
    case_record_path = bundle_dir / "case_record.json"

    if mutation == "auth_mode_0644":
        os.chmod(auth_path, 0o644)
    elif mutation == "auth_digest_mismatch":
        os.chmod(auth_path, 0o644)
        auth_path.write_bytes(b"tampered-artifact\n")
        os.chmod(auth_path, 0o440)
    elif mutation == "manifest_mode_0644":
        os.chmod(manifest_path, 0o644)
    elif mutation == "manifest_digest_mismatch":
        os.chmod(case_record_path, 0o644)
        case_record_path.write_bytes(b'{"case_id":"TD-2026-ALC-001","disposition":"tampered"}\n')
        os.chmod(case_record_path, 0o440)

    result = mod.evaluate_submission_gate(
        case_data=case_data,
        bundle_dir=bundle_dir,
        artifacts_dir=artifacts_dir,
    )

    assert result.submission_eligible is False
    assert any(r.startswith(expected_reason_prefix) for r in result.reasons), result.reasons
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_ci_workflow_ordering.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_hash_certified_records.py \
  tests/test_master_auto_track.py
  preflight-tools:
    name: Offline Tooling & Ledger Preflight Gate
    runs-on: ubuntu-latest
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install offline dependencies from wheelhouse (if present)
        run: |
          if [ -d "./wheelhouse" ]; then
            python -m pip install --no-index --find-links=./wheelhouse pytest jsonschema
          else
            python -m pytest --version
            python -c "import jsonschema; print(jsonschema.__version__)"
          fi

      - name: Verify required offline scripts and schemas exist
        run: |
          set -euo pipefail
          umask 027
          test -f scripts/verify_bundle.sh
          test -f scripts/bundle_and_mirror.sh
          test -f schemas/takedown_investigation_case.schema.json
          test -f schemas/provenance.schema.json
          test -f tests/test_preflight_tools.py

      - name: Run ledger integrity and preflight tool pytest suite
        run: |
          umask 027
          python -m pytest -q tests/test_preflight_tools.py
3.1
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_preflight_tools.py \
  tests/test_ci_workflow_ordering.py
  lint-offline:
    name: Offline Lint & Formatting (Ruff)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      RUFF_NO_CACHE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Verify offline Ruff binary
        run: |
          set -euo pipefail
          umask 027
          command -v ruff >/dev/null 2>&1 || { echo "FAIL-CLOSED: ruff not found in offline runner" >&2; exit 2; }
          ruff --version

      - name: Run Ruff lint and format checks
        run: |
          set -euo pipefail
          umask 027
          ruff check --offline .
          ruff format --offline --check .

  security-offline:
    name: Offline SAST & Secret Scan (Semgrep, Gitleaks)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      SEMGREP_OFFLINE: "1"
      SEMGREP_SEND_METRICS: "off"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Run Semgrep offline rules
        run: |
          set -euo pipefail
          umask 027
          command -v semgrep >/dev/null 2>&1 || { echo "FAIL-CLOSED: semgrep not found in offline runner" >&2; exit 2; }
          if [ -d ".semgrep" ]; then
            RULES_ARG=".semgrep"
          elif [ -f "semgrep.yml" ]; then
            RULES_ARG="semgrep.yml"
          else
            echo "FAIL-CLOSED: no local Semgrep ruleset (.semgrep or semgrep.yml) found" >&2
            exit 2
          fi
          semgrep scan \
            --config "$RULES_ARG" \
            --offline \
            --disable-version-check \
            --metrics=off \
            --error \
            .

      - name: Run Gitleaks offline secret scan (tracked tree)
        run: |
          set -euo pipefail
          umask 027
          SCAN_DIR="$(mktemp -d)"
          trap 'rm -rf "$SCAN_DIR"' EXIT

          # Materialize tracked files only so untracked/ignored scratch paths cannot cause false blocks.
          git ls-files -z | while IFS= read -r -d '' rel; do
            mkdir -p "$SCAN_DIR/$(dirname "$rel")"
            git show ":$rel" > "$SCAN_DIR/$rel"
          done

          if command -v gitleaks >/dev/null 2>&1; then
            gitleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          elif command -v betterleaks >/dev/null 2>&1; then
            betterleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          else
            echo "FAIL-CLOSED: neither gitleaks nor betterleaks found in offline runner" >&2
            exit 2
          fi

#!/usr/bin/env bash
# Offline CI runner matching .github/workflows/adpbetty-ci.yml DAG order:
#   1. preflight-tools
#   2. quarantine-bundle-tests (and takedown-exhibit-validation)
#   Optional: --with-lint-security (ruff, semgrep --offline, gitleaks/betterleaks on tracked tree)

set -euo pipefail
umask 027

export PYTHONDONTWRITEBYTECODE=1
export PIP_NO_INDEX=1
export PIP_DISABLE_PIP_VERSION_CHECK=1
export ADPBETTY_OFFLINE=1

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

WITH_LINT_SECURITY=0
PARALLEL=0
PYTHON_BIN="${PYTHON_BIN:-python3}"

usage() {
  cat <<'EOF'
Usage: scripts/run_offline_ci.sh [options]

Options:
  --with-lint-security   Also run offline Ruff, Semgrep, and Gitleaks/Betterleaks gates after preflight
  --parallel             Run quarantine-bundle-tests and takedown-exhibit-validation concurrently after preflight
  --python <bin>         Python executable (default: python3)
  -h, --help             Show this help
EOF
}

die() {
  echo "FAIL-CLOSED: $*" >&2
  exit 2
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --with-lint-security) WITH_LINT_SECURITY=1; shift ;;
    --parallel) PARALLEL=1; shift ;;
    --python) PYTHON_BIN="${2:-}"; shift 2 ;;
    -h|--help) usage; exit 0 ;;
    *) die "Unknown option: $1" ;;
  esac
done

command -v "$PYTHON_BIN" >/dev/null 2>&1 || die "Python not found: $PYTHON_BIN"

stage_preflight_tools() {
  echo "[DAG 1/2] preflight-tools"
  test -f "${REPO_ROOT}/scripts/verify_bundle.sh" || die "Missing scripts/verify_bundle.sh"
  test -f "${REPO_ROOT}/scripts/bundle_and_mirror.sh" || die "Missing scripts/bundle_and_mirror.sh"
  test -f "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" || die "Missing takedown schema"
  test -f "${REPO_ROOT}/schemas/provenance.schema.json" || die "Missing provenance schema"
  test -f "${REPO_ROOT}/tests/test_preflight_tools.py" || die "Missing tests/test_preflight_tools.py"

  "$PYTHON_BIN" -m pytest -q "${REPO_ROOT}/tests/test_preflight_tools.py"
}

stage_quarantine_bundle_tests() {
  echo "[DAG 2/2] quarantine-bundle-tests"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_ci_workflow_ordering.py" \
    "${REPO_ROOT}/tests/test_quarantine_bundle_export.py" \
    "${REPO_ROOT}/tests/test_hash_certified_records.py" \
    "${REPO_ROOT}/tests/test_master_auto_track.py"
}

stage_takedown_exhibit_validation() {
  echo "[DAG 2/2] takedown-exhibit-validation"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_provenance_schema.py" \
    "${REPO_ROOT}/tests/test_build_takedown_exhibit.py" \
    "${REPO_ROOT}/tests/test_verify_bundle.py" \
    "${REPO_ROOT}/tests/test_bundle_secret_scan.py"

  local work_dir valid_case invalid_case valid_out invalid_out rc
  work_dir="$(mktemp -d)"
  trap 'rm -rf "$work_dir"' RETURN

  valid_case="${work_dir}/valid_case.json"
  invalid_case="${work_dir}/invalid_case.json"
  valid_out="${work_dir}/out_valid"
  invalid_out="${work_dir}/out_invalid"

  cat > "$valid_case" <<'EOF'
{
  "case_id": "TD-2026-001",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/1",
  "legal_basis": "dmca_copyright",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": true,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "pending"
}
EOF

  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$valid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$valid_out"

  test -f "${valid_out}/MANIFEST.sha256"
  test -f "${valid_out}/case_record.json"
  test -f "${valid_out}/exhibit_summary.json"

  for f in "${valid_out}/MANIFEST.sha256" "${valid_out}/case_record.json" "${valid_out}/exhibit_summary.json"; do
    mode="$(stat -c '%a' "$f" 2>/dev/null || stat -f '%Lp' "$f")"
    test "$mode" = "440" || die "Expected 0440 on $f, got $mode"
  done

  cat > "$invalid_case" <<'EOF'
{
  "case_id": "BAD-ID",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/2",
  "legal_basis": "court_order",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": false,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "removed"
}
EOF

  set +e
  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$invalid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$invalid_out" >/dev/null 2>&1
  rc=$?
  set -e

  test "$rc" -eq 2 || die "Expected exit code 2 on invalid case, got $rc"
  test ! -e "$invalid_out" || die "Invalid case must not create output bundle"
}

stage_lint_and_security_offline() {
  echo "[OPTIONAL] lint-offline & security-offline"
  command -v ruff >/dev/null 2>&1 || die "ruff not found"
  RUFF_NO_CACHE=1 ruff check --offline "$REPO_ROOT"
  RUFF_NO_CACHE=1 ruff format --offline --check "$REPO_ROOT"

  command -v semgrep >/dev/null 2>&1 || die "semgrep not found"
  if [[ -d "${REPO_ROOT}/.semgrep" ]]; then
    RULES_ARG="${REPO_ROOT}/.semgrep"
  elif [[ -f "${REPO_ROOT}/semgrep.yml" ]]; then
    RULES_ARG="${REPO_ROOT}/semgrep.yml"
  else
    die "No local Semgrep ruleset (.semgrep or semgrep.yml) found"
  fi
  SEMGREP_OFFLINE=1 SEMGREP_SEND_METRICS=off semgrep scan \
    --config "$RULES_ARG" \
    --offline \
    --disable-version-check \
    --metrics=off \
    --error \
    "$REPO_ROOT"

  local scan_dir
  scan_dir="$(mktemp -d)"
  trap 'rm -rf "$scan_dir"' RETURN
  git -C "$REPO_ROOT" ls-files -z | while IFS= read -r -d '' rel; do
    mkdir -p "${scan_dir}/$(dirname "$rel")"
    git -C "$REPO_ROOT" show ":${rel}" > "${scan_dir}/${rel}"
  done

  if command -v gitleaks >/dev/null 2>&1; then
    gitleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  elif command -v betterleaks >/dev/null 2>&1; then
    betterleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  else
    die "Neither gitleaks nor betterleaks found"
  fi
}

cd "$REPO_ROOT"
stage_preflight_tools

if [[ "$PARALLEL" -eq 1 ]]; then
  stage_quarantine_bundle_tests &
  pid_q=$!
  stage_takedown_exhibit_validation &
  pid_t=$!
  rc=0
  wait "$pid_q" || rc=$?
  wait "$pid_t" || rc=$?
  [[ "$rc" -eq 0 ]] || exit "$rc"
else
  stage_quarantine_bundle_tests
  stage_takedown_exhibit_validation
fi

if [[ "$WITH_LINT_SECURITY" -eq 1 ]]; then
  stage_lint_and_security_offline
fi

echo "OFFLINE_CI_PASS"
SHELL := /bin/bash
.DEFAULT_GOAL := ci

PYTHON ?= python3
RUNNER := ./scripts/run_offline_ci.sh

export PYTHONDONTWRITEBYTECODE := 1
export PIP_NO_INDEX := 1
export PIP_DISABLE_PIP_VERSION_CHECK := 1
export ADPBETTY_OFFLINE := 1

.PHONY: ci ci-parallel ci-full

ci:
	@umask 027 && $(RUNNER) --python "$(PYTHON)"

ci-parallel:
	@umask 027 && $(RUNNER) --parallel --python "$(PYTHON)"

ci-full:
	@umask 027 && $(RUNNER) --with-lint-security --python "$(PYTHON)"
{
  "case_id": "TD-2026-ALC-001",
  "standing_verified": false,
  "authorization_artifact_sha256": null,
  "capture_mode": "0440",
  "submission_eligible": false,
  "disposition": "pending"
}
{
  "properties": {
    "standing_verified": {
      "type": "boolean"
    },
    "authorization_artifact_sha256": {
      "type": ["string", "null"],
      "pattern": "^[0-9a-f]{64}$"
    },
    "authorization_artifact_mode": {
      "type": ["string", "null"],
      "const": "0440"
    }
  },
  "dependentRequired": {
    "authorization_artifact_sha256": ["authorization_artifact_mode"]
  },
  "allOf": [
    {
      "if": {
        "properties": { "standing_verified": { "const": true } },
        "required": ["standing_verified"]
      },
      "then": {
        "properties": {
          "authorization_artifact_sha256": {
            "type": "string",
            "pattern": "^[0-9a-f]{64}$"
          },
          "authorization_artifact_mode": {
            "const": "0440"
          }
        },
        "required": ["authorization_artifact_sha256", "authorization_artifact_mode"]
      }
    }
  ]
}
{
  "case_id": "TD-2026-ALC-001",
  "standing_verified": false,
  "authorization_artifact_sha256": null,
  "authorization_artifact_mode": null,
  "capture_mode": "0440",
  "submission_eligible": false,
  "disposition": "pending"
}

def test_submission_eligible_false_without_authorization_artifact_sha256(tmp_path: Path) -> None:
    mod = _load_module()
    payload = _valid_case()
    payload["case_id"] = "TD-2026-ALC-001"
    payload["standing_verified"] = False
    payload["authorization_artifact_sha256"] = None
    payload["authorization_artifact_mode"] = None

    case_path = _write_case(tmp_path / "alc_no_auth_case.json", payload)
    out_dir = tmp_path / "alc_no_auth_exhibit"

    sealed = mod.build_takedown_exhibit(
        case_path=case_path,
        output_dir=out_dir,
        schema_path=SCHEMA_PATH,
    )

    summary_path = sealed / "exhibit_summary.json"
    assert summary_path.is_file()
    _assert_mode_0440(summary_path)

    summary = json.loads(summary_path.read_text(encoding="utf-8"))
    assert summary["authorization_artifact_sha256"] is None
    assert summary["submission_eligible"] is False
export PYTHONDONTWRITEBYTECODE=1 ADPBETTY_OFFLINE=1
umask 027
pytest -q tests/test_build_takedown_exhibit.py -k "submission_eligible_false"
from __future__ import annotations

import hashlib
import hmac
import json
import re
import stat
from dataclasses import dataclass
from pathlib import Path
from typing import Any

SHA256_RE = re.compile(r"^[0-9a-f]{64}$")
REQUIRED_MODE = 0o440
REQUIRED_BUNDLE_FILES = ("case_record.json", "exhibit_summary.json")


class ExhibitValidationError(ValueError):
    """Raised when schema, symlink, digest, or sealing invariants fail."""


@dataclass(frozen=True)
class GateEvaluation:
    submission_eligible: bool
    reasons: tuple[str, ...]
    authorization_verified: bool
    manifest_verified: bool


def _is_mode_0440(path: Path) -> bool:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode) or not stat.S_ISREG(st.st_mode):
        return False
    return stat.S_IMODE(st.st_mode) == REQUIRED_MODE


def _sha256_regular_file(path: Path) -> str:
    st = path.lstat()
    if stat.S_ISLNK(st.st_mode):
        raise ExhibitValidationError(f"Refusing symlinked file: {path}")
    if not stat.S_ISREG(st.st_mode):
        raise ExhibitValidationError(f"Refusing non-regular file: {path}")

    digest = hashlib.sha256()
    with path.open("rb") as fh:
        for chunk in iter(lambda: fh.read(65536), b""):
            digest.update(chunk)
    return digest.hexdigest()


def _verify_authorization_artifact(
    case_data: dict[str, Any],
    artifacts_dir: Path | None,
) -> tuple[bool, list[str]]:
    reasons: list[str] = []
    auth_sha = case_data.get("authorization_artifact_sha256")
    auth_mode = case_data.get("authorization_artifact_mode")

    if not isinstance(auth_sha, str) or not SHA256_RE.fullmatch(auth_sha):
        reasons.append("missing_or_invalid_authorization_artifact_sha256")
        return False, reasons

    if auth_mode != "0440":
        reasons.append("authorization_artifact_mode_not_0440")
        return False, reasons

    if artifacts_dir is None:
        reasons.append("artifacts_dir_not_provided")
        return False, reasons

    artifact_path = artifacts_dir / f"{auth_sha}.bin"
    if not artifact_path.exists() and not artifact_path.is_symlink():
        reasons.append("authorization_artifact_missing")
        return False, reasons

    try:
        actual_sha = _sha256_regular_file(artifact_path)
    except ExhibitValidationError as exc:
        reasons.append(f"authorization_artifact_invalid:{exc}")
        return False, reasons

    if not hmac.compare_digest(actual_sha, auth_sha):
        reasons.append("authorization_artifact_sha256_mismatch")
        return False, reasons

    if not _is_mode_0440(artifact_path):
        reasons.append("authorization_artifact_mode_mismatch")
        return False, reasons

    return True, reasons


def _verify_manifest_and_modes(bundle_dir: Path) -> tuple[bool, list[str]]:
    reasons: list[str] = []
    manifest_path = bundle_dir / "MANIFEST.sha256"

    if manifest_path.is_symlink() or not manifest_path.is_file():
        return False, ["manifest_missing_or_symlink"]
    if not _is_mode_0440(manifest_path):
        reasons.append("manifest_mode_not_0440")

    entries: dict[str, str] = {}
    for raw_line in manifest_path.read_text(encoding="utf-8").splitlines():
        if not raw_line.strip():
            continue
        parts = raw_line.split("  ", 1)
        if len(parts) != 2:
            return False, ["manifest_malformed_line"]
        digest, name = parts[0].strip(), parts[1].strip()
        if not SHA256_RE.fullmatch(digest) or "/" in name or name in {"", ".", ".."}:
            return False, [f"manifest_invalid_entry:{name}"]
        entries[name] = digest

    for required_name in REQUIRED_BUNDLE_FILES:
        if required_name not in entries:
            reasons.append(f"manifest_missing_entry:{required_name}")

    for name, expected_digest in entries.items():
        target = bundle_dir / name
        if target.is_symlink() or not target.is_file():
            reasons.append(f"artifact_missing_or_symlink:{name}")
            continue
        if not _is_mode_0440(target):
            reasons.append(f"artifact_mode_not_0440:{name}")
        actual_digest = _sha256_regular_file(target)
        if not hmac.compare_digest(actual_digest, expected_digest):
            reasons.append(f"artifact_sha256_mismatch:{name}")

    return len(reasons) == 0, reasons


def evaluate_submission_gate(
    case_data: dict[str, Any],
    bundle_dir: Path,
    artifacts_dir: Path | None = None,
) -> GateEvaluation:
    """Derive submission_eligible strictly from verified inputs; never trust caller flags."""
    reasons: list[str] = []

    standing_verified = case_data.get("standing_verified") is True
    if not standing_verified:
        reasons.append("standing_not_verified")

    auth_ok, auth_reasons = _verify_authorization_artifact(case_data, artifacts_dir)
    reasons.extend(auth_reasons)

    manifest_ok, manifest_reasons = _verify_manifest_and_modes(bundle_dir)
    reasons.extend(manifest_reasons)

    eligible = standing_verified and auth_ok and manifest_ok
    return GateEvaluation(
        submission_eligible=eligible,
        reasons=tuple(reasons),
        authorization_verified=auth_ok,
        manifest_verified=manifest_ok,
    )
def test_submission_eligible_false_without_authorization_artifact_sha256(tmp_path: Path) -> None:
    mod = _load_module()
    payload = _valid_case()
    payload["case_id"] = "TD-2026-ALC-001"
    payload["standing_verified"] = False
    payload["authorization_artifact_sha256"] = None
    payload["authorization_artifact_mode"] = None

    case_path = _write_case(tmp_path / "alc_no_auth_case.json", payload)
    out_dir = tmp_path / "alc_no_auth_exhibit"

    sealed = mod.build_takedown_exhibit(
        case_path=case_path,
        output_dir=out_dir,
        schema_path=SCHEMA_PATH,
    )

    summary_path = sealed / "exhibit_summary.json"
    assert summary_path.is_file()
    _assert_mode_0440(summary_path)

    summary = json.loads(summary_path.read_text(encoding="utf-8"))
    assert summary["authorization_artifact_sha256"] is None
    assert summary["submission_eligible"] is False
export PYTHONDONTWRITEBYTECODE=1 ADPBETTY_OFFLINE=1
umask 027
pytest -q tests/test_build_takedown_exhibit.py -k "submission_eligible_false"
{
  "case_id": "TD-2026-ALC-001",
  "standing_verified": false,
  "authorization_artifact_sha256": null,
  "authorization_artifact_mode": null,
  "capture_mode": "0440",
  "submission_eligible": false,
  "disposition": "pending"
}
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_ci_workflow_ordering.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_hash_certified_records.py \
  tests/test_master_auto_track.py
  preflight-tools:
    name: Offline Tooling & Ledger Preflight Gate
    runs-on: ubuntu-latest
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install offline dependencies from wheelhouse (if present)
        run: |
          if [ -d "./wheelhouse" ]; then
            python -m pip install --no-index --find-links=./wheelhouse pytest jsonschema
          else
            python -m pytest --version
            python -c "import jsonschema; print(jsonschema.__version__)"
          fi

      - name: Verify required offline scripts and schemas exist
        run: |
          set -euo pipefail
          umask 027
          test -f scripts/verify_bundle.sh
          test -f scripts/bundle_and_mirror.sh
          test -f schemas/takedown_investigation_case.schema.json
          test -f schemas/provenance.schema.json
          test -f tests/test_preflight_tools.py

      - name: Run ledger integrity and preflight tool pytest suite
        run: |
          umask 027
          python -m pytest -q tests/test_preflight_tools.py
3.1
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_preflight_tools.py \
  tests/test_ci_workflow_ordering.py
  lint-offline:
    name: Offline Lint & Formatting (Ruff)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      RUFF_NO_CACHE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Verify offline Ruff binary
        run: |
          set -euo pipefail
          umask 027
          command -v ruff >/dev/null 2>&1 || { echo "FAIL-CLOSED: ruff not found in offline runner" >&2; exit 2; }
          ruff --version

      - name: Run Ruff lint and format checks
        run: |
          set -euo pipefail
          umask 027
          ruff check --offline .
          ruff format --offline --check .

  security-offline:
    name: Offline SAST & Secret Scan (Semgrep, Gitleaks)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      SEMGREP_OFFLINE: "1"
      SEMGREP_SEND_METRICS: "off"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Run Semgrep offline rules
        run: |
          set -euo pipefail
          umask 027
          command -v semgrep >/dev/null 2>&1 || { echo "FAIL-CLOSED: semgrep not found in offline runner" >&2; exit 2; }
          if [ -d ".semgrep" ]; then
            RULES_ARG=".semgrep"
          elif [ -f "semgrep.yml" ]; then
            RULES_ARG="semgrep.yml"
          else
            echo "FAIL-CLOSED: no local Semgrep ruleset (.semgrep or semgrep.yml) found" >&2
            exit 2
          fi
          semgrep scan \
            --config "$RULES_ARG" \
            --offline \
            --disable-version-check \
            --metrics=off \
            --error \
            .

      - name: Run Gitleaks offline secret scan (tracked tree)
        run: |
          set -euo pipefail
          umask 027
          SCAN_DIR="$(mktemp -d)"
          trap 'rm -rf "$SCAN_DIR"' EXIT

          # Materialize tracked files only so untracked/ignored scratch paths cannot cause false blocks.
          git ls-files -z | while IFS= read -r -d '' rel; do
            mkdir -p "$SCAN_DIR/$(dirname "$rel")"
            git show ":$rel" > "$SCAN_DIR/$rel"
          done

          if command -v gitleaks >/dev/null 2>&1; then
            gitleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          elif command -v betterleaks >/dev/null 2>&1; then
            betterleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          else
            echo "FAIL-CLOSED: neither gitleaks nor betterleaks found in offline runner" >&2
            exit 2
          fi

#!/usr/bin/env bash
# Offline CI runner matching .github/workflows/adpbetty-ci.yml DAG order:
#   1. preflight-tools
#   2. quarantine-bundle-tests (and takedown-exhibit-validation)
#   Optional: --with-lint-security (ruff, semgrep --offline, gitleaks/betterleaks on tracked tree)

set -euo pipefail
umask 027

export PYTHONDONTWRITEBYTECODE=1
export PIP_NO_INDEX=1
export PIP_DISABLE_PIP_VERSION_CHECK=1
export ADPBETTY_OFFLINE=1

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

WITH_LINT_SECURITY=0
PARALLEL=0
PYTHON_BIN="${PYTHON_BIN:-python3}"

usage() {
  cat <<'EOF'
Usage: scripts/run_offline_ci.sh [options]

Options:
  --with-lint-security   Also run offline Ruff, Semgrep, and Gitleaks/Betterleaks gates after preflight
  --parallel             Run quarantine-bundle-tests and takedown-exhibit-validation concurrently after preflight
  --python <bin>         Python executable (default: python3)
  -h, --help             Show this help
EOF
}

die() {
  echo "FAIL-CLOSED: $*" >&2
  exit 2
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --with-lint-security) WITH_LINT_SECURITY=1; shift ;;
    --parallel) PARALLEL=1; shift ;;
    --python) PYTHON_BIN="${2:-}"; shift 2 ;;
    -h|--help) usage; exit 0 ;;
    *) die "Unknown option: $1" ;;
  esac
done

command -v "$PYTHON_BIN" >/dev/null 2>&1 || die "Python not found: $PYTHON_BIN"

stage_preflight_tools() {
  echo "[DAG 1/2] preflight-tools"
  test -f "${REPO_ROOT}/scripts/verify_bundle.sh" || die "Missing scripts/verify_bundle.sh"
  test -f "${REPO_ROOT}/scripts/bundle_and_mirror.sh" || die "Missing scripts/bundle_and_mirror.sh"
  test -f "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" || die "Missing takedown schema"
  test -f "${REPO_ROOT}/schemas/provenance.schema.json" || die "Missing provenance schema"
  test -f "${REPO_ROOT}/tests/test_preflight_tools.py" || die "Missing tests/test_preflight_tools.py"

  "$PYTHON_BIN" -m pytest -q "${REPO_ROOT}/tests/test_preflight_tools.py"
}

stage_quarantine_bundle_tests() {
  echo "[DAG 2/2] quarantine-bundle-tests"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_ci_workflow_ordering.py" \
    "${REPO_ROOT}/tests/test_quarantine_bundle_export.py" \
    "${REPO_ROOT}/tests/test_hash_certified_records.py" \
    "${REPO_ROOT}/tests/test_master_auto_track.py"
}

stage_takedown_exhibit_validation() {
  echo "[DAG 2/2] takedown-exhibit-validation"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_provenance_schema.py" \
    "${REPO_ROOT}/tests/test_build_takedown_exhibit.py" \
    "${REPO_ROOT}/tests/test_verify_bundle.py" \
    "${REPO_ROOT}/tests/test_bundle_secret_scan.py"

  local work_dir valid_case invalid_case valid_out invalid_out rc
  work_dir="$(mktemp -d)"
  trap 'rm -rf "$work_dir"' RETURN

  valid_case="${work_dir}/valid_case.json"
  invalid_case="${work_dir}/invalid_case.json"
  valid_out="${work_dir}/out_valid"
  invalid_out="${work_dir}/out_invalid"

  cat > "$valid_case" <<'EOF'
{
  "case_id": "TD-2026-001",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/1",
  "legal_basis": "dmca_copyright",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": true,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "pending"
}
EOF

  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$valid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$valid_out"

  test -f "${valid_out}/MANIFEST.sha256"
  test -f "${valid_out}/case_record.json"
  test -f "${valid_out}/exhibit_summary.json"

  for f in "${valid_out}/MANIFEST.sha256" "${valid_out}/case_record.json" "${valid_out}/exhibit_summary.json"; do
    mode="$(stat -c '%a' "$f" 2>/dev/null || stat -f '%Lp' "$f")"
    test "$mode" = "440" || die "Expected 0440 on $f, got $mode"
  done

  cat > "$invalid_case" <<'EOF'
{
  "case_id": "BAD-ID",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/2",
  "legal_basis": "court_order",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": false,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "removed"
}
EOF

  set +e
  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$invalid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$invalid_out" >/dev/null 2>&1
  rc=$?
  set -e

  test "$rc" -eq 2 || die "Expected exit code 2 on invalid case, got $rc"
  test ! -e "$invalid_out" || die "Invalid case must not create output bundle"
}

stage_lint_and_security_offline() {
  echo "[OPTIONAL] lint-offline & security-offline"
  command -v ruff >/dev/null 2>&1 || die "ruff not found"
  RUFF_NO_CACHE=1 ruff check --offline "$REPO_ROOT"
  RUFF_NO_CACHE=1 ruff format --offline --check "$REPO_ROOT"

  command -v semgrep >/dev/null 2>&1 || die "semgrep not found"
  if [[ -d "${REPO_ROOT}/.semgrep" ]]; then
    RULES_ARG="${REPO_ROOT}/.semgrep"
  elif [[ -f "${REPO_ROOT}/semgrep.yml" ]]; then
    RULES_ARG="${REPO_ROOT}/semgrep.yml"
  else
    die "No local Semgrep ruleset (.semgrep or semgrep.yml) found"
  fi
  SEMGREP_OFFLINE=1 SEMGREP_SEND_METRICS=off semgrep scan \
    --config "$RULES_ARG" \
    --offline \
    --disable-version-check \
    --metrics=off \
    --error \
    "$REPO_ROOT"

  local scan_dir
  scan_dir="$(mktemp -d)"
  trap 'rm -rf "$scan_dir"' RETURN
  git -C "$REPO_ROOT" ls-files -z | while IFS= read -r -d '' rel; do
    mkdir -p "${scan_dir}/$(dirname "$rel")"
    git -C "$REPO_ROOT" show ":${rel}" > "${scan_dir}/${rel}"
  done

  if command -v gitleaks >/dev/null 2>&1; then
    gitleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  elif command -v betterleaks >/dev/null 2>&1; then
    betterleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  else
    die "Neither gitleaks nor betterleaks found"
  fi
}

cd "$REPO_ROOT"
stage_preflight_tools

if [[ "$PARALLEL" -eq 1 ]]; then
  stage_quarantine_bundle_tests &
  pid_q=$!
  stage_takedown_exhibit_validation &
  pid_t=$!
  rc=0
  wait "$pid_q" || rc=$?
  wait "$pid_t" || rc=$?
  [[ "$rc" -eq 0 ]] || exit "$rc"
else
  stage_quarantine_bundle_tests
  stage_takedown_exhibit_validation
fi

if [[ "$WITH_LINT_SECURITY" -eq 1 ]]; then
  stage_lint_and_security_offline
fi

echo "OFFLINE_CI_PASS"
SHELL := /bin/bash
.DEFAULT_GOAL := ci

PYTHON ?= python3
RUNNER := ./scripts/run_offline_ci.sh

export PYTHONDONTWRITEBYTECODE := 1
export PIP_NO_INDEX := 1
export PIP_DISABLE_PIP_VERSION_CHECK := 1
export ADPBETTY_OFFLINE := 1

.PHONY: ci ci-parallel ci-full

ci:
	@umask 027 && $(RUNNER) --python "$(PYTHON)"

ci-parallel:
	@umask 027 && $(RUNNER) --parallel --python "$(PYTHON)"

ci-full:
	@umask 027 && $(RUNNER) --with-lint-security --python "$(PYTHON)"
{
  "case_id": "TD-2026-ALC-001",
  "standing_verified": false,
  "authorization_artifact_sha256": null,
  "capture_mode": "0440",
  "submission_eligible": false,
  "disposition": "pending"
}
{
  "properties": {
    "standing_verified": {
      "type": "boolean"
    },
    "authorization_artifact_sha256": {
      "type": ["string", "null"],
      "pattern": "^[0-9a-f]{64}$"
    },
    "authorization_artifact_mode": {
      "type": ["string", "null"],
      "const": "0440"
    }
  },
  "dependentRequired": {
    "authorization_artifact_sha256": ["authorization_artifact_mode"]
  },
  "allOf": [
    {
      "if": {
        "properties": { "standing_verified": { "const": true } },
        "required": ["standing_verified"]
      },
      "then": {
        "properties": {
          "authorization_artifact_sha256": {
            "type": "string",
            "pattern": "^[0-9a-f]{64}$"
          },
          "authorization_artifact_mode": {
            "const": "0440"
          }
        },
        "required": ["authorization_artifact_sha256", "authorization_artifact_mode"]
      }
    }
  ]
}
{
  "case_id": "TD-2026-ALC-001",
  "standing_verified": false,
  "authorization_artifact_sha256": null,
  "authorization_artifact_mode": null,
  "capture_mode": "0440",
  "submission_eligible": false,
  "disposition": "pending"
}

{
  "case_id": "TD-2026-ALC-001",
  "standing_verified": false,
  "authorization_artifact_sha256": null,
  "authorization_artifact_mode": null,
  "capture_mode": "0440",
  "submission_eligible": false,
  "disposition": "pending"
}
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_ci_workflow_ordering.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_hash_certified_records.py \
  tests/test_master_auto_track.py
  preflight-tools:
    name: Offline Tooling & Ledger Preflight Gate
    runs-on: ubuntu-latest
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install offline dependencies from wheelhouse (if present)
        run: |
          if [ -d "./wheelhouse" ]; then
            python -m pip install --no-index --find-links=./wheelhouse pytest jsonschema
          else
            python -m pytest --version
            python -c "import jsonschema; print(jsonschema.__version__)"
          fi

      - name: Verify required offline scripts and schemas exist
        run: |
          set -euo pipefail
          umask 027
          test -f scripts/verify_bundle.sh
          test -f scripts/bundle_and_mirror.sh
          test -f schemas/takedown_investigation_case.schema.json
          test -f schemas/provenance.schema.json
          test -f tests/test_preflight_tools.py

      - name: Run ledger integrity and preflight tool pytest suite
        run: |
          umask 027
          python -m pytest -q tests/test_preflight_tools.py
3.1
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_preflight_tools.py \
  tests/test_ci_workflow_ordering.py
  lint-offline:
    name: Offline Lint & Formatting (Ruff)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      RUFF_NO_CACHE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Verify offline Ruff binary
        run: |
          set -euo pipefail
          umask 027
          command -v ruff >/dev/null 2>&1 || { echo "FAIL-CLOSED: ruff not found in offline runner" >&2; exit 2; }
          ruff --version

      - name: Run Ruff lint and format checks
        run: |
          set -euo pipefail
          umask 027
          ruff check --offline .
          ruff format --offline --check .

  security-offline:
    name: Offline SAST & Secret Scan (Semgrep, Gitleaks)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      SEMGREP_OFFLINE: "1"
      SEMGREP_SEND_METRICS: "off"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Run Semgrep offline rules
        run: |
          set -euo pipefail
          umask 027
          command -v semgrep >/dev/null 2>&1 || { echo "FAIL-CLOSED: semgrep not found in offline runner" >&2; exit 2; }
          if [ -d ".semgrep" ]; then
            RULES_ARG=".semgrep"
          elif [ -f "semgrep.yml" ]; then
            RULES_ARG="semgrep.yml"
          else
            echo "FAIL-CLOSED: no local Semgrep ruleset (.semgrep or semgrep.yml) found" >&2
            exit 2
          fi
          semgrep scan \
            --config "$RULES_ARG" \
            --offline \
            --disable-version-check \
            --metrics=off \
            --error \
            .

      - name: Run Gitleaks offline secret scan (tracked tree)
        run: |
          set -euo pipefail
          umask 027
          SCAN_DIR="$(mktemp -d)"
          trap 'rm -rf "$SCAN_DIR"' EXIT

          # Materialize tracked files only so untracked/ignored scratch paths cannot cause false blocks.
          git ls-files -z | while IFS= read -r -d '' rel; do
            mkdir -p "$SCAN_DIR/$(dirname "$rel")"
            git show ":$rel" > "$SCAN_DIR/$rel"
          done

          if command -v gitleaks >/dev/null 2>&1; then
            gitleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          elif command -v betterleaks >/dev/null 2>&1; then
            betterleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          else
            echo "FAIL-CLOSED: neither gitleaks nor betterleaks found in offline runner" >&2
            exit 2
          fi

#!/usr/bin/env bash
# Offline CI runner matching .github/workflows/adpbetty-ci.yml DAG order:
#   1. preflight-tools
#   2. quarantine-bundle-tests (and takedown-exhibit-validation)
#   Optional: --with-lint-security (ruff, semgrep --offline, gitleaks/betterleaks on tracked tree)

set -euo pipefail
umask 027

export PYTHONDONTWRITEBYTECODE=1
export PIP_NO_INDEX=1
export PIP_DISABLE_PIP_VERSION_CHECK=1
export ADPBETTY_OFFLINE=1

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

WITH_LINT_SECURITY=0
PARALLEL=0
PYTHON_BIN="${PYTHON_BIN:-python3}"

usage() {
  cat <<'EOF'
Usage: scripts/run_offline_ci.sh [options]

Options:
  --with-lint-security   Also run offline Ruff, Semgrep, and Gitleaks/Betterleaks gates after preflight
  --parallel             Run quarantine-bundle-tests and takedown-exhibit-validation concurrently after preflight
  --python <bin>         Python executable (default: python3)
  -h, --help             Show this help
EOF
}

die() {
  echo "FAIL-CLOSED: $*" >&2
  exit 2
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --with-lint-security) WITH_LINT_SECURITY=1; shift ;;
    --parallel) PARALLEL=1; shift ;;
    --python) PYTHON_BIN="${2:-}"; shift 2 ;;
    -h|--help) usage; exit 0 ;;
    *) die "Unknown option: $1" ;;
  esac
done

command -v "$PYTHON_BIN" >/dev/null 2>&1 || die "Python not found: $PYTHON_BIN"

stage_preflight_tools() {
  echo "[DAG 1/2] preflight-tools"
  test -f "${REPO_ROOT}/scripts/verify_bundle.sh" || die "Missing scripts/verify_bundle.sh"
  test -f "${REPO_ROOT}/scripts/bundle_and_mirror.sh" || die "Missing scripts/bundle_and_mirror.sh"
  test -f "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" || die "Missing takedown schema"
  test -f "${REPO_ROOT}/schemas/provenance.schema.json" || die "Missing provenance schema"
  test -f "${REPO_ROOT}/tests/test_preflight_tools.py" || die "Missing tests/test_preflight_tools.py"

  "$PYTHON_BIN" -m pytest -q "${REPO_ROOT}/tests/test_preflight_tools.py"
}

stage_quarantine_bundle_tests() {
  echo "[DAG 2/2] quarantine-bundle-tests"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_ci_workflow_ordering.py" \
    "${REPO_ROOT}/tests/test_quarantine_bundle_export.py" \
    "${REPO_ROOT}/tests/test_hash_certified_records.py" \
    "${REPO_ROOT}/tests/test_master_auto_track.py"
}

stage_takedown_exhibit_validation() {
  echo "[DAG 2/2] takedown-exhibit-validation"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_provenance_schema.py" \
    "${REPO_ROOT}/tests/test_build_takedown_exhibit.py" \
    "${REPO_ROOT}/tests/test_verify_bundle.py" \
    "${REPO_ROOT}/tests/test_bundle_secret_scan.py"

  local work_dir valid_case invalid_case valid_out invalid_out rc
  work_dir="$(mktemp -d)"
  trap 'rm -rf "$work_dir"' RETURN

  valid_case="${work_dir}/valid_case.json"
  invalid_case="${work_dir}/invalid_case.json"
  valid_out="${work_dir}/out_valid"
  invalid_out="${work_dir}/out_invalid"

  cat > "$valid_case" <<'EOF'
{
  "case_id": "TD-2026-001",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/1",
  "legal_basis": "dmca_copyright",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": true,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "pending"
}
EOF

  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$valid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$valid_out"

  test -f "${valid_out}/MANIFEST.sha256"
  test -f "${valid_out}/case_record.json"
  test -f "${valid_out}/exhibit_summary.json"

  for f in "${valid_out}/MANIFEST.sha256" "${valid_out}/case_record.json" "${valid_out}/exhibit_summary.json"; do
    mode="$(stat -c '%a' "$f" 2>/dev/null || stat -f '%Lp' "$f")"
    test "$mode" = "440" || die "Expected 0440 on $f, got $mode"
  done

  cat > "$invalid_case" <<'EOF'
{
  "case_id": "BAD-ID",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/2",
  "legal_basis": "court_order",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": false,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "removed"
}
EOF

  set +e
  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$invalid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$invalid_out" >/dev/null 2>&1
  rc=$?
  set -e

  test "$rc" -eq 2 || die "Expected exit code 2 on invalid case, got $rc"
  test ! -e "$invalid_out" || die "Invalid case must not create output bundle"
}

stage_lint_and_security_offline() {
  echo "[OPTIONAL] lint-offline & security-offline"
  command -v ruff >/dev/null 2>&1 || die "ruff not found"
  RUFF_NO_CACHE=1 ruff check --offline "$REPO_ROOT"
  RUFF_NO_CACHE=1 ruff format --offline --check "$REPO_ROOT"

  command -v semgrep >/dev/null 2>&1 || die "semgrep not found"
  if [[ -d "${REPO_ROOT}/.semgrep" ]]; then
    RULES_ARG="${REPO_ROOT}/.semgrep"
  elif [[ -f "${REPO_ROOT}/semgrep.yml" ]]; then
    RULES_ARG="${REPO_ROOT}/semgrep.yml"
  else
    die "No local Semgrep ruleset (.semgrep or semgrep.yml) found"
  fi
  SEMGREP_OFFLINE=1 SEMGREP_SEND_METRICS=off semgrep scan \
    --config "$RULES_ARG" \
    --offline \
    --disable-version-check \
    --metrics=off \
    --error \
    "$REPO_ROOT"

  local scan_dir
  scan_dir="$(mktemp -d)"
  trap 'rm -rf "$scan_dir"' RETURN
  git -C "$REPO_ROOT" ls-files -z | while IFS= read -r -d '' rel; do
    mkdir -p "${scan_dir}/$(dirname "$rel")"
    git -C "$REPO_ROOT" show ":${rel}" > "${scan_dir}/${rel}"
  done

  if command -v gitleaks >/dev/null 2>&1; then
    gitleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  elif command -v betterleaks >/dev/null 2>&1; then
    betterleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  else
    die "Neither gitleaks nor betterleaks found"
  fi
}

cd "$REPO_ROOT"
stage_preflight_tools

if [[ "$PARALLEL" -eq 1 ]]; then
  stage_quarantine_bundle_tests &
  pid_q=$!
  stage_takedown_exhibit_validation &
  pid_t=$!
  rc=0
  wait "$pid_q" || rc=$?
  wait "$pid_t" || rc=$?
  [[ "$rc" -eq 0 ]] || exit "$rc"
else
  stage_quarantine_bundle_tests
  stage_takedown_exhibit_validation
fi

if [[ "$WITH_LINT_SECURITY" -eq 1 ]]; then
  stage_lint_and_security_offline
fi

echo "OFFLINE_CI_PASS"
SHELL := /bin/bash
.DEFAULT_GOAL := ci

PYTHON ?= python3
RUNNER := ./scripts/run_offline_ci.sh

export PYTHONDONTWRITEBYTECODE := 1
export PIP_NO_INDEX := 1
export PIP_DISABLE_PIP_VERSION_CHECK := 1
export ADPBETTY_OFFLINE := 1

.PHONY: ci ci-parallel ci-full

ci:
	@umask 027 && $(RUNNER) --python "$(PYTHON)"

ci-parallel:
	@umask 027 && $(RUNNER) --parallel --python "$(PYTHON)"

ci-full:
	@umask 027 && $(RUNNER) --with-lint-security --python "$(PYTHON)"
{
  "case_id": "TD-2026-ALC-001",
  "standing_verified": false,
  "authorization_artifact_sha256": null,
  "capture_mode": "0440",
  "submission_eligible": false,
  "disposition": "pending"
}
{
  "properties": {
    "standing_verified": {
      "type": "boolean"
    },
    "authorization_artifact_sha256": {
      "type": ["string", "null"],
      "pattern": "^[0-9a-f]{64}$"
    },
    "authorization_artifact_mode": {
      "type": ["string", "null"],
      "const": "0440"
    }
  },
  "dependentRequired": {
    "authorization_artifact_sha256": ["authorization_artifact_mode"]
  },
  "allOf": [
    {
      "if": {
        "properties": { "standing_verified": { "const": true } },
        "required": ["standing_verified"]
      },
      "then": {
        "properties": {
          "authorization_artifact_sha256": {
            "type": "string",
            "pattern": "^[0-9a-f]{64}$"
          },
          "authorization_artifact_mode": {
            "const": "0440"
          }
        },
        "required": ["authorization_artifact_sha256", "authorization_artifact_mode"]
      }
    }
  ]
}
{
  "case_id": "TD-2026-ALC-001",
  "standing_verified": false,
  "authorization_artifact_sha256": null,
  "authorization_artifact_mode": null,
  "capture_mode": "0440",
  "submission_eligible": false,
  "disposition": "pending"
}

export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_ci_workflow_ordering.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_hash_certified_records.py \
  tests/test_master_auto_track.py
  preflight-tools:
    name: Offline Tooling & Ledger Preflight Gate
    runs-on: ubuntu-latest
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install offline dependencies from wheelhouse (if present)
        run: |
          if [ -d "./wheelhouse" ]; then
            python -m pip install --no-index --find-links=./wheelhouse pytest jsonschema
          else
            python -m pytest --version
            python -c "import jsonschema; print(jsonschema.__version__)"
          fi

      - name: Verify required offline scripts and schemas exist
        run: |
          set -euo pipefail
          umask 027
          test -f scripts/verify_bundle.sh
          test -f scripts/bundle_and_mirror.sh
          test -f schemas/takedown_investigation_case.schema.json
          test -f schemas/provenance.schema.json
          test -f tests/test_preflight_tools.py

      - name: Run ledger integrity and preflight tool pytest suite
        run: |
          umask 027
          python -m pytest -q tests/test_preflight_tools.py
3.1
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_preflight_tools.py \
  tests/test_ci_workflow_ordering.py
  lint-offline:
    name: Offline Lint & Formatting (Ruff)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      RUFF_NO_CACHE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Verify offline Ruff binary
        run: |
          set -euo pipefail
          umask 027
          command -v ruff >/dev/null 2>&1 || { echo "FAIL-CLOSED: ruff not found in offline runner" >&2; exit 2; }
          ruff --version

      - name: Run Ruff lint and format checks
        run: |
          set -euo pipefail
          umask 027
          ruff check --offline .
          ruff format --offline --check .

  security-offline:
    name: Offline SAST & Secret Scan (Semgrep, Gitleaks)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      SEMGREP_OFFLINE: "1"
      SEMGREP_SEND_METRICS: "off"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Run Semgrep offline rules
        run: |
          set -euo pipefail
          umask 027
          command -v semgrep >/dev/null 2>&1 || { echo "FAIL-CLOSED: semgrep not found in offline runner" >&2; exit 2; }
          if [ -d ".semgrep" ]; then
            RULES_ARG=".semgrep"
          elif [ -f "semgrep.yml" ]; then
            RULES_ARG="semgrep.yml"
          else
            echo "FAIL-CLOSED: no local Semgrep ruleset (.semgrep or semgrep.yml) found" >&2
            exit 2
          fi
          semgrep scan \
            --config "$RULES_ARG" \
            --offline \
            --disable-version-check \
            --metrics=off \
            --error \
            .

      - name: Run Gitleaks offline secret scan (tracked tree)
        run: |
          set -euo pipefail
          umask 027
          SCAN_DIR="$(mktemp -d)"
          trap 'rm -rf "$SCAN_DIR"' EXIT

          # Materialize tracked files only so untracked/ignored scratch paths cannot cause false blocks.
          git ls-files -z | while IFS= read -r -d '' rel; do
            mkdir -p "$SCAN_DIR/$(dirname "$rel")"
            git show ":$rel" > "$SCAN_DIR/$rel"
          done

          if command -v gitleaks >/dev/null 2>&1; then
            gitleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          elif command -v betterleaks >/dev/null 2>&1; then
            betterleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          else
            echo "FAIL-CLOSED: neither gitleaks nor betterleaks found in offline runner" >&2
            exit 2
          fi

#!/usr/bin/env bash
# Offline CI runner matching .github/workflows/adpbetty-ci.yml DAG order:
#   1. preflight-tools
#   2. quarantine-bundle-tests (and takedown-exhibit-validation)
#   Optional: --with-lint-security (ruff, semgrep --offline, gitleaks/betterleaks on tracked tree)

set -euo pipefail
umask 027

export PYTHONDONTWRITEBYTECODE=1
export PIP_NO_INDEX=1
export PIP_DISABLE_PIP_VERSION_CHECK=1
export ADPBETTY_OFFLINE=1

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

WITH_LINT_SECURITY=0
PARALLEL=0
PYTHON_BIN="${PYTHON_BIN:-python3}"

usage() {
  cat <<'EOF'
Usage: scripts/run_offline_ci.sh [options]

Options:
  --with-lint-security   Also run offline Ruff, Semgrep, and Gitleaks/Betterleaks gates after preflight
  --parallel             Run quarantine-bundle-tests and takedown-exhibit-validation concurrently after preflight
  --python <bin>         Python executable (default: python3)
  -h, --help             Show this help
EOF
}

die() {
  echo "FAIL-CLOSED: $*" >&2
  exit 2
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --with-lint-security) WITH_LINT_SECURITY=1; shift ;;
    --parallel) PARALLEL=1; shift ;;
    --python) PYTHON_BIN="${2:-}"; shift 2 ;;
    -h|--help) usage; exit 0 ;;
    *) die "Unknown option: $1" ;;
  esac
done

command -v "$PYTHON_BIN" >/dev/null 2>&1 || die "Python not found: $PYTHON_BIN"

stage_preflight_tools() {
  echo "[DAG 1/2] preflight-tools"
  test -f "${REPO_ROOT}/scripts/verify_bundle.sh" || die "Missing scripts/verify_bundle.sh"
  test -f "${REPO_ROOT}/scripts/bundle_and_mirror.sh" || die "Missing scripts/bundle_and_mirror.sh"
  test -f "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" || die "Missing takedown schema"
  test -f "${REPO_ROOT}/schemas/provenance.schema.json" || die "Missing provenance schema"
  test -f "${REPO_ROOT}/tests/test_preflight_tools.py" || die "Missing tests/test_preflight_tools.py"

  "$PYTHON_BIN" -m pytest -q "${REPO_ROOT}/tests/test_preflight_tools.py"
}

stage_quarantine_bundle_tests() {
  echo "[DAG 2/2] quarantine-bundle-tests"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_ci_workflow_ordering.py" \
    "${REPO_ROOT}/tests/test_quarantine_bundle_export.py" \
    "${REPO_ROOT}/tests/test_hash_certified_records.py" \
    "${REPO_ROOT}/tests/test_master_auto_track.py"
}

stage_takedown_exhibit_validation() {
  echo "[DAG 2/2] takedown-exhibit-validation"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_provenance_schema.py" \
    "${REPO_ROOT}/tests/test_build_takedown_exhibit.py" \
    "${REPO_ROOT}/tests/test_verify_bundle.py" \
    "${REPO_ROOT}/tests/test_bundle_secret_scan.py"

  local work_dir valid_case invalid_case valid_out invalid_out rc
  work_dir="$(mktemp -d)"
  trap 'rm -rf "$work_dir"' RETURN

  valid_case="${work_dir}/valid_case.json"
  invalid_case="${work_dir}/invalid_case.json"
  valid_out="${work_dir}/out_valid"
  invalid_out="${work_dir}/out_invalid"

  cat > "$valid_case" <<'EOF'
{
  "case_id": "TD-2026-001",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/1",
  "legal_basis": "dmca_copyright",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": true,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "pending"
}
EOF

  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$valid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$valid_out"

  test -f "${valid_out}/MANIFEST.sha256"
  test -f "${valid_out}/case_record.json"
  test -f "${valid_out}/exhibit_summary.json"

  for f in "${valid_out}/MANIFEST.sha256" "${valid_out}/case_record.json" "${valid_out}/exhibit_summary.json"; do
    mode="$(stat -c '%a' "$f" 2>/dev/null || stat -f '%Lp' "$f")"
    test "$mode" = "440" || die "Expected 0440 on $f, got $mode"
  done

  cat > "$invalid_case" <<'EOF'
{
  "case_id": "BAD-ID",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/2",
  "legal_basis": "court_order",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": false,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "removed"
}
EOF

  set +e
  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$invalid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$invalid_out" >/dev/null 2>&1
  rc=$?
  set -e

  test "$rc" -eq 2 || die "Expected exit code 2 on invalid case, got $rc"
  test ! -e "$invalid_out" || die "Invalid case must not create output bundle"
}

stage_lint_and_security_offline() {
  echo "[OPTIONAL] lint-offline & security-offline"
  command -v ruff >/dev/null 2>&1 || die "ruff not found"
  RUFF_NO_CACHE=1 ruff check --offline "$REPO_ROOT"
  RUFF_NO_CACHE=1 ruff format --offline --check "$REPO_ROOT"

  command -v semgrep >/dev/null 2>&1 || die "semgrep not found"
  if [[ -d "${REPO_ROOT}/.semgrep" ]]; then
    RULES_ARG="${REPO_ROOT}/.semgrep"
  elif [[ -f "${REPO_ROOT}/semgrep.yml" ]]; then
    RULES_ARG="${REPO_ROOT}/semgrep.yml"
  else
    die "No local Semgrep ruleset (.semgrep or semgrep.yml) found"
  fi
  SEMGREP_OFFLINE=1 SEMGREP_SEND_METRICS=off semgrep scan \
    --config "$RULES_ARG" \
    --offline \
    --disable-version-check \
    --metrics=off \
    --error \
    "$REPO_ROOT"

  local scan_dir
  scan_dir="$(mktemp -d)"
  trap 'rm -rf "$scan_dir"' RETURN
  git -C "$REPO_ROOT" ls-files -z | while IFS= read -r -d '' rel; do
    mkdir -p "${scan_dir}/$(dirname "$rel")"
    git -C "$REPO_ROOT" show ":${rel}" > "${scan_dir}/${rel}"
  done

  if command -v gitleaks >/dev/null 2>&1; then
    gitleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  elif command -v betterleaks >/dev/null 2>&1; then
    betterleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  else
    die "Neither gitleaks nor betterleaks found"
  fi
}

cd "$REPO_ROOT"
stage_preflight_tools

if [[ "$PARALLEL" -eq 1 ]]; then
  stage_quarantine_bundle_tests &
  pid_q=$!
  stage_takedown_exhibit_validation &
  pid_t=$!
  rc=0
  wait "$pid_q" || rc=$?
  wait "$pid_t" || rc=$?
  [[ "$rc" -eq 0 ]] || exit "$rc"
else
  stage_quarantine_bundle_tests
  stage_takedown_exhibit_validation
fi

if [[ "$WITH_LINT_SECURITY" -eq 1 ]]; then
  stage_lint_and_security_offline
fi

echo "OFFLINE_CI_PASS"
SHELL := /bin/bash
.DEFAULT_GOAL := ci

PYTHON ?= python3
RUNNER := ./scripts/run_offline_ci.sh

export PYTHONDONTWRITEBYTECODE := 1
export PIP_NO_INDEX := 1
export PIP_DISABLE_PIP_VERSION_CHECK := 1
export ADPBETTY_OFFLINE := 1

.PHONY: ci ci-parallel ci-full

ci:
	@umask 027 && $(RUNNER) --python "$(PYTHON)"

ci-parallel:
	@umask 027 && $(RUNNER) --parallel --python "$(PYTHON)"

ci-full:
	@umask 027 && $(RUNNER) --with-lint-security --python "$(PYTHON)"
{
  "case_id": "TD-2026-ALC-001",
  "standing_verified": false,
  "authorization_artifact_sha256": null,
  "capture_mode": "0440",
  "submission_eligible": false,
  "disposition": "pending"
}

{
  "properties": {
    "standing_verified": {
      "type": "boolean"
    },
    "authorization_artifact_sha256": {
      "type": ["string", "null"],
      "pattern": "^[0-9a-f]{64}$"
    },
    "authorization_artifact_mode": {
      "type": ["string", "null"],
      "const": "0440"
    }
  },
  "dependentRequired": {
    "authorization_artifact_sha256": ["authorization_artifact_mode"]
  },
  "allOf": [
    {
      "if": {
        "properties": { "standing_verified": { "const": true } },
        "required": ["standing_verified"]
      },
      "then": {
        "properties": {
          "authorization_artifact_sha256": {
            "type": "string",
            "pattern": "^[0-9a-f]{64}$"
          },
          "authorization_artifact_mode": {
            "const": "0440"
          }
        },
        "required": ["authorization_artifact_sha256", "authorization_artifact_mode"]
      }
    }
  ]
}
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_ci_workflow_ordering.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_hash_certified_records.py \
  tests/test_master_auto_track.py
  preflight-tools:
    name: Offline Tooling & Ledger Preflight Gate
    runs-on: ubuntu-latest
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install offline dependencies from wheelhouse (if present)
        run: |
          if [ -d "./wheelhouse" ]; then
            python -m pip install --no-index --find-links=./wheelhouse pytest jsonschema
          else
            python -m pytest --version
            python -c "import jsonschema; print(jsonschema.__version__)"
          fi

      - name: Verify required offline scripts and schemas exist
        run: |
          set -euo pipefail
          umask 027
          test -f scripts/verify_bundle.sh
          test -f scripts/bundle_and_mirror.sh
          test -f schemas/takedown_investigation_case.schema.json
          test -f schemas/provenance.schema.json
          test -f tests/test_preflight_tools.py

      - name: Run ledger integrity and preflight tool pytest suite
        run: |
          umask 027
          python -m pytest -q tests/test_preflight_tools.py
3.1
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_preflight_tools.py \
  tests/test_ci_workflow_ordering.py
  lint-offline:
    name: Offline Lint & Formatting (Ruff)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      RUFF_NO_CACHE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Verify offline Ruff binary
        run: |
          set -euo pipefail
          umask 027
          command -v ruff >/dev/null 2>&1 || { echo "FAIL-CLOSED: ruff not found in offline runner" >&2; exit 2; }
          ruff --version

      - name: Run Ruff lint and format checks
        run: |
          set -euo pipefail
          umask 027
          ruff check --offline .
          ruff format --offline --check .

  security-offline:
    name: Offline SAST & Secret Scan (Semgrep, Gitleaks)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      SEMGREP_OFFLINE: "1"
      SEMGREP_SEND_METRICS: "off"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Run Semgrep offline rules
        run: |
          set -euo pipefail
          umask 027
          command -v semgrep >/dev/null 2>&1 || { echo "FAIL-CLOSED: semgrep not found in offline runner" >&2; exit 2; }
          if [ -d ".semgrep" ]; then
            RULES_ARG=".semgrep"
          elif [ -f "semgrep.yml" ]; then
            RULES_ARG="semgrep.yml"
          else
            echo "FAIL-CLOSED: no local Semgrep ruleset (.semgrep or semgrep.yml) found" >&2
            exit 2
          fi
          semgrep scan \
            --config "$RULES_ARG" \
            --offline \
            --disable-version-check \
            --metrics=off \
            --error \
            .

      - name: Run Gitleaks offline secret scan (tracked tree)
        run: |
          set -euo pipefail
          umask 027
          SCAN_DIR="$(mktemp -d)"
          trap 'rm -rf "$SCAN_DIR"' EXIT

          # Materialize tracked files only so untracked/ignored scratch paths cannot cause false blocks.
          git ls-files -z | while IFS= read -r -d '' rel; do
            mkdir -p "$SCAN_DIR/$(dirname "$rel")"
            git show ":$rel" > "$SCAN_DIR/$rel"
          done

          if command -v gitleaks >/dev/null 2>&1; then
            gitleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          elif command -v betterleaks >/dev/null 2>&1; then
            betterleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          else
            echo "FAIL-CLOSED: neither gitleaks nor betterleaks found in offline runner" >&2
            exit 2
          fi

#!/usr/bin/env bash
# Offline CI runner matching .github/workflows/adpbetty-ci.yml DAG order:
#   1. preflight-tools
#   2. quarantine-bundle-tests (and takedown-exhibit-validation)
#   Optional: --with-lint-security (ruff, semgrep --offline, gitleaks/betterleaks on tracked tree)

set -euo pipefail
umask 027

export PYTHONDONTWRITEBYTECODE=1
export PIP_NO_INDEX=1
export PIP_DISABLE_PIP_VERSION_CHECK=1
export ADPBETTY_OFFLINE=1

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

WITH_LINT_SECURITY=0
PARALLEL=0
PYTHON_BIN="${PYTHON_BIN:-python3}"

usage() {
  cat <<'EOF'
Usage: scripts/run_offline_ci.sh [options]

Options:
  --with-lint-security   Also run offline Ruff, Semgrep, and Gitleaks/Betterleaks gates after preflight
  --parallel             Run quarantine-bundle-tests and takedown-exhibit-validation concurrently after preflight
  --python <bin>         Python executable (default: python3)
  -h, --help             Show this help
EOF
}

die() {
  echo "FAIL-CLOSED: $*" >&2
  exit 2
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --with-lint-security) WITH_LINT_SECURITY=1; shift ;;
    --parallel) PARALLEL=1; shift ;;
    --python) PYTHON_BIN="${2:-}"; shift 2 ;;
    -h|--help) usage; exit 0 ;;
    *) die "Unknown option: $1" ;;
  esac
done

command -v "$PYTHON_BIN" >/dev/null 2>&1 || die "Python not found: $PYTHON_BIN"

stage_preflight_tools() {
  echo "[DAG 1/2] preflight-tools"
  test -f "${REPO_ROOT}/scripts/verify_bundle.sh" || die "Missing scripts/verify_bundle.sh"
  test -f "${REPO_ROOT}/scripts/bundle_and_mirror.sh" || die "Missing scripts/bundle_and_mirror.sh"
  test -f "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" || die "Missing takedown schema"
  test -f "${REPO_ROOT}/schemas/provenance.schema.json" || die "Missing provenance schema"
  test -f "${REPO_ROOT}/tests/test_preflight_tools.py" || die "Missing tests/test_preflight_tools.py"

  "$PYTHON_BIN" -m pytest -q "${REPO_ROOT}/tests/test_preflight_tools.py"
}

stage_quarantine_bundle_tests() {
  echo "[DAG 2/2] quarantine-bundle-tests"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_ci_workflow_ordering.py" \
    "${REPO_ROOT}/tests/test_quarantine_bundle_export.py" \
    "${REPO_ROOT}/tests/test_hash_certified_records.py" \
    "${REPO_ROOT}/tests/test_master_auto_track.py"
}

stage_takedown_exhibit_validation() {
  echo "[DAG 2/2] takedown-exhibit-validation"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_provenance_schema.py" \
    "${REPO_ROOT}/tests/test_build_takedown_exhibit.py" \
    "${REPO_ROOT}/tests/test_verify_bundle.py" \
    "${REPO_ROOT}/tests/test_bundle_secret_scan.py"

  local work_dir valid_case invalid_case valid_out invalid_out rc
  work_dir="$(mktemp -d)"
  trap 'rm -rf "$work_dir"' RETURN

  valid_case="${work_dir}/valid_case.json"
  invalid_case="${work_dir}/invalid_case.json"
  valid_out="${work_dir}/out_valid"
  invalid_out="${work_dir}/out_invalid"

  cat > "$valid_case" <<'EOF'
{
  "case_id": "TD-2026-001",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/1",
  "legal_basis": "dmca_copyright",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": true,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "pending"
}
EOF

  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$valid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$valid_out"

  test -f "${valid_out}/MANIFEST.sha256"
  test -f "${valid_out}/case_record.json"
  test -f "${valid_out}/exhibit_summary.json"

  for f in "${valid_out}/MANIFEST.sha256" "${valid_out}/case_record.json" "${valid_out}/exhibit_summary.json"; do
    mode="$(stat -c '%a' "$f" 2>/dev/null || stat -f '%Lp' "$f")"
    test "$mode" = "440" || die "Expected 0440 on $f, got $mode"
  done

  cat > "$invalid_case" <<'EOF'
{
  "case_id": "BAD-ID",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/2",
  "legal_basis": "court_order",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": false,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "removed"
}
EOF

  set +e
  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$invalid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$invalid_out" >/dev/null 2>&1
  rc=$?
  set -e

  test "$rc" -eq 2 || die "Expected exit code 2 on invalid case, got $rc"
  test ! -e "$invalid_out" || die "Invalid case must not create output bundle"
}

stage_lint_and_security_offline() {
  echo "[OPTIONAL] lint-offline & security-offline"
  command -v ruff >/dev/null 2>&1 || die "ruff not found"
  RUFF_NO_CACHE=1 ruff check --offline "$REPO_ROOT"
  RUFF_NO_CACHE=1 ruff format --offline --check "$REPO_ROOT"

  command -v semgrep >/dev/null 2>&1 || die "semgrep not found"
  if [[ -d "${REPO_ROOT}/.semgrep" ]]; then
    RULES_ARG="${REPO_ROOT}/.semgrep"
  elif [[ -f "${REPO_ROOT}/semgrep.yml" ]]; then
    RULES_ARG="${REPO_ROOT}/semgrep.yml"
  else
    die "No local Semgrep ruleset (.semgrep or semgrep.yml) found"
  fi
  SEMGREP_OFFLINE=1 SEMGREP_SEND_METRICS=off semgrep scan \
    --config "$RULES_ARG" \
    --offline \
    --disable-version-check \
    --metrics=off \
    --error \
    "$REPO_ROOT"

  local scan_dir
  scan_dir="$(mktemp -d)"
  trap 'rm -rf "$scan_dir"' RETURN
  git -C "$REPO_ROOT" ls-files -z | while IFS= read -r -d '' rel; do
    mkdir -p "${scan_dir}/$(dirname "$rel")"
    git -C "$REPO_ROOT" show ":${rel}" > "${scan_dir}/${rel}"
  done

  if command -v gitleaks >/dev/null 2>&1; then
    gitleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  elif command -v betterleaks >/dev/null 2>&1; then
    betterleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  else
    die "Neither gitleaks nor betterleaks found"
  fi
}

cd "$REPO_ROOT"
stage_preflight_tools

if [[ "$PARALLEL" -eq 1 ]]; then
  stage_quarantine_bundle_tests &
  pid_q=$!
  stage_takedown_exhibit_validation &
  pid_t=$!
  rc=0
  wait "$pid_q" || rc=$?
  wait "$pid_t" || rc=$?
  [[ "$rc" -eq 0 ]] || exit "$rc"
else
  stage_quarantine_bundle_tests
  stage_takedown_exhibit_validation
fi

if [[ "$WITH_LINT_SECURITY" -eq 1 ]]; then
  stage_lint_and_security_offline
fi

echo "OFFLINE_CI_PASS"
SHELL := /bin/bash
.DEFAULT_GOAL := ci

PYTHON ?= python3
RUNNER := ./scripts/run_offline_ci.sh

export PYTHONDONTWRITEBYTECODE := 1
export PIP_NO_INDEX := 1
export PIP_DISABLE_PIP_VERSION_CHECK := 1
export ADPBETTY_OFFLINE := 1

.PHONY: ci ci-parallel ci-full

ci:
	@umask 027 && $(RUNNER) --python "$(PYTHON)"

ci-parallel:
	@umask 027 && $(RUNNER) --parallel --python "$(PYTHON)"

ci-full:
	@umask 027 && $(RUNNER) --with-lint-security --python "$(PYTHON)"
{
  "case_id": "TD-2026-ALC-001",
  "standing_verified": false,
  "authorization_artifact_sha256": null,
  "capture_mode": "0440",
  "submission_eligible": false,
  "disposition": "pending"
}
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_ci_workflow_ordering.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_hash_certified_records.py \
  tests/test_master_auto_track.py
  preflight-tools:
    name: Offline Tooling & Ledger Preflight Gate
    runs-on: ubuntu-latest
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install offline dependencies from wheelhouse (if present)
        run: |
          if [ -d "./wheelhouse" ]; then
            python -m pip install --no-index --find-links=./wheelhouse pytest jsonschema
          else
            python -m pytest --version
            python -c "import jsonschema; print(jsonschema.__version__)"
          fi

      - name: Verify required offline scripts and schemas exist
        run: |
          set -euo pipefail
          umask 027
          test -f scripts/verify_bundle.sh
          test -f scripts/bundle_and_mirror.sh
          test -f schemas/takedown_investigation_case.schema.json
          test -f schemas/provenance.schema.json
          test -f tests/test_preflight_tools.py

      - name: Run ledger integrity and preflight tool pytest suite
        run: |
          umask 027
          python -m pytest -q tests/test_preflight_tools.py
3.1
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_preflight_tools.py \
  tests/test_ci_workflow_ordering.py
  lint-offline:
    name: Offline Lint & Formatting (Ruff)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      RUFF_NO_CACHE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Verify offline Ruff binary
        run: |
          set -euo pipefail
          umask 027
          command -v ruff >/dev/null 2>&1 || { echo "FAIL-CLOSED: ruff not found in offline runner" >&2; exit 2; }
          ruff --version

      - name: Run Ruff lint and format checks
        run: |
          set -euo pipefail
          umask 027
          ruff check --offline .
          ruff format --offline --check .

  security-offline:
    name: Offline SAST & Secret Scan (Semgrep, Gitleaks)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      SEMGREP_OFFLINE: "1"
      SEMGREP_SEND_METRICS: "off"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Run Semgrep offline rules
        run: |
          set -euo pipefail
          umask 027
          command -v semgrep >/dev/null 2>&1 || { echo "FAIL-CLOSED: semgrep not found in offline runner" >&2; exit 2; }
          if [ -d ".semgrep" ]; then
            RULES_ARG=".semgrep"
          elif [ -f "semgrep.yml" ]; then
            RULES_ARG="semgrep.yml"
          else
            echo "FAIL-CLOSED: no local Semgrep ruleset (.semgrep or semgrep.yml) found" >&2
            exit 2
          fi
          semgrep scan \
            --config "$RULES_ARG" \
            --offline \
            --disable-version-check \
            --metrics=off \
            --error \
            .

      - name: Run Gitleaks offline secret scan (tracked tree)
        run: |
          set -euo pipefail
          umask 027
          SCAN_DIR="$(mktemp -d)"
          trap 'rm -rf "$SCAN_DIR"' EXIT

          # Materialize tracked files only so untracked/ignored scratch paths cannot cause false blocks.
          git ls-files -z | while IFS= read -r -d '' rel; do
            mkdir -p "$SCAN_DIR/$(dirname "$rel")"
            git show ":$rel" > "$SCAN_DIR/$rel"
          done

          if command -v gitleaks >/dev/null 2>&1; then
            gitleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          elif command -v betterleaks >/dev/null 2>&1; then
            betterleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          else
            echo "FAIL-CLOSED: neither gitleaks nor betterleaks found in offline runner" >&2
            exit 2
          fi

#!/usr/bin/env bash
# Offline CI runner matching .github/workflows/adpbetty-ci.yml DAG order:
#   1. preflight-tools
#   2. quarantine-bundle-tests (and takedown-exhibit-validation)
#   Optional: --with-lint-security (ruff, semgrep --offline, gitleaks/betterleaks on tracked tree)

set -euo pipefail
umask 027

export PYTHONDONTWRITEBYTECODE=1
export PIP_NO_INDEX=1
export PIP_DISABLE_PIP_VERSION_CHECK=1
export ADPBETTY_OFFLINE=1

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

WITH_LINT_SECURITY=0
PARALLEL=0
PYTHON_BIN="${PYTHON_BIN:-python3}"

usage() {
  cat <<'EOF'
Usage: scripts/run_offline_ci.sh [options]

Options:
  --with-lint-security   Also run offline Ruff, Semgrep, and Gitleaks/Betterleaks gates after preflight
  --parallel             Run quarantine-bundle-tests and takedown-exhibit-validation concurrently after preflight
  --python <bin>         Python executable (default: python3)
  -h, --help             Show this help
EOF
}

die() {
  echo "FAIL-CLOSED: $*" >&2
  exit 2
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --with-lint-security) WITH_LINT_SECURITY=1; shift ;;
    --parallel) PARALLEL=1; shift ;;
    --python) PYTHON_BIN="${2:-}"; shift 2 ;;
    -h|--help) usage; exit 0 ;;
    *) die "Unknown option: $1" ;;
  esac
done

command -v "$PYTHON_BIN" >/dev/null 2>&1 || die "Python not found: $PYTHON_BIN"

stage_preflight_tools() {
  echo "[DAG 1/2] preflight-tools"
  test -f "${REPO_ROOT}/scripts/verify_bundle.sh" || die "Missing scripts/verify_bundle.sh"
  test -f "${REPO_ROOT}/scripts/bundle_and_mirror.sh" || die "Missing scripts/bundle_and_mirror.sh"
  test -f "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" || die "Missing takedown schema"
  test -f "${REPO_ROOT}/schemas/provenance.schema.json" || die "Missing provenance schema"
  test -f "${REPO_ROOT}/tests/test_preflight_tools.py" || die "Missing tests/test_preflight_tools.py"

  "$PYTHON_BIN" -m pytest -q "${REPO_ROOT}/tests/test_preflight_tools.py"
}

stage_quarantine_bundle_tests() {
  echo "[DAG 2/2] quarantine-bundle-tests"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_ci_workflow_ordering.py" \
    "${REPO_ROOT}/tests/test_quarantine_bundle_export.py" \
    "${REPO_ROOT}/tests/test_hash_certified_records.py" \
    "${REPO_ROOT}/tests/test_master_auto_track.py"
}

stage_takedown_exhibit_validation() {
  echo "[DAG 2/2] takedown-exhibit-validation"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_provenance_schema.py" \
    "${REPO_ROOT}/tests/test_build_takedown_exhibit.py" \
    "${REPO_ROOT}/tests/test_verify_bundle.py" \
    "${REPO_ROOT}/tests/test_bundle_secret_scan.py"

  local work_dir valid_case invalid_case valid_out invalid_out rc
  work_dir="$(mktemp -d)"
  trap 'rm -rf "$work_dir"' RETURN

  valid_case="${work_dir}/valid_case.json"
  invalid_case="${work_dir}/invalid_case.json"
  valid_out="${work_dir}/out_valid"
  invalid_out="${work_dir}/out_invalid"

  cat > "$valid_case" <<'EOF'
{
  "case_id": "TD-2026-001",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/1",
  "legal_basis": "dmca_copyright",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": true,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "pending"
}
EOF

  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$valid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$valid_out"

  test -f "${valid_out}/MANIFEST.sha256"
  test -f "${valid_out}/case_record.json"
  test -f "${valid_out}/exhibit_summary.json"

  for f in "${valid_out}/MANIFEST.sha256" "${valid_out}/case_record.json" "${valid_out}/exhibit_summary.json"; do
    mode="$(stat -c '%a' "$f" 2>/dev/null || stat -f '%Lp' "$f")"
    test "$mode" = "440" || die "Expected 0440 on $f, got $mode"
  done

  cat > "$invalid_case" <<'EOF'
{
  "case_id": "BAD-ID",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/2",
  "legal_basis": "court_order",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": false,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "removed"
}
EOF

  set +e
  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$invalid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$invalid_out" >/dev/null 2>&1
  rc=$?
  set -e

  test "$rc" -eq 2 || die "Expected exit code 2 on invalid case, got $rc"
  test ! -e "$invalid_out" || die "Invalid case must not create output bundle"
}

stage_lint_and_security_offline() {
  echo "[OPTIONAL] lint-offline & security-offline"
  command -v ruff >/dev/null 2>&1 || die "ruff not found"
  RUFF_NO_CACHE=1 ruff check --offline "$REPO_ROOT"
  RUFF_NO_CACHE=1 ruff format --offline --check "$REPO_ROOT"

  command -v semgrep >/dev/null 2>&1 || die "semgrep not found"
  if [[ -d "${REPO_ROOT}/.semgrep" ]]; then
    RULES_ARG="${REPO_ROOT}/.semgrep"
  elif [[ -f "${REPO_ROOT}/semgrep.yml" ]]; then
    RULES_ARG="${REPO_ROOT}/semgrep.yml"
  else
    die "No local Semgrep ruleset (.semgrep or semgrep.yml) found"
  fi
  SEMGREP_OFFLINE=1 SEMGREP_SEND_METRICS=off semgrep scan \
    --config "$RULES_ARG" \
    --offline \
    --disable-version-check \
    --metrics=off \
    --error \
    "$REPO_ROOT"

  local scan_dir
  scan_dir="$(mktemp -d)"
  trap 'rm -rf "$scan_dir"' RETURN
  git -C "$REPO_ROOT" ls-files -z | while IFS= read -r -d '' rel; do
    mkdir -p "${scan_dir}/$(dirname "$rel")"
    git -C "$REPO_ROOT" show ":${rel}" > "${scan_dir}/${rel}"
  done

  if command -v gitleaks >/dev/null 2>&1; then
    gitleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  elif command -v betterleaks >/dev/null 2>&1; then
    betterleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  else
    die "Neither gitleaks nor betterleaks found"
  fi
}

cd "$REPO_ROOT"
stage_preflight_tools

if [[ "$PARALLEL" -eq 1 ]]; then
  stage_quarantine_bundle_tests &
  pid_q=$!
  stage_takedown_exhibit_validation &
  pid_t=$!
  rc=0
  wait "$pid_q" || rc=$?
  wait "$pid_t" || rc=$?
  [[ "$rc" -eq 0 ]] || exit "$rc"
else
  stage_quarantine_bundle_tests
  stage_takedown_exhibit_validation
fi

if [[ "$WITH_LINT_SECURITY" -eq 1 ]]; then
  stage_lint_and_security_offline
fi

echo "OFFLINE_CI_PASS"
SHELL := /bin/bash
.DEFAULT_GOAL := ci

PYTHON ?= python3
RUNNER := ./scripts/run_offline_ci.sh

export PYTHONDONTWRITEBYTECODE := 1
export PIP_NO_INDEX := 1
export PIP_DISABLE_PIP_VERSION_CHECK := 1
export ADPBETTY_OFFLINE := 1

.PHONY: ci ci-parallel ci-full

ci:
	@umask 027 && $(RUNNER) --python "$(PYTHON)"

ci-parallel:
	@umask 027 && $(RUNNER) --parallel --python "$(PYTHON)"

ci-full:
	@umask 027 && $(RUNNER) --with-lint-security --python "$(PYTHON)"
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_ci_workflow_ordering.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_hash_certified_records.py \
  tests/test_master_auto_track.py
  preflight-tools:
    name: Offline Tooling & Ledger Preflight Gate
    runs-on: ubuntu-latest
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install offline dependencies from wheelhouse (if present)
        run: |
          if [ -d "./wheelhouse" ]; then
            python -m pip install --no-index --find-links=./wheelhouse pytest jsonschema
          else
            python -m pytest --version
            python -c "import jsonschema; print(jsonschema.__version__)"
          fi

      - name: Verify required offline scripts and schemas exist
        run: |
          set -euo pipefail
          umask 027
          test -f scripts/verify_bundle.sh
          test -f scripts/bundle_and_mirror.sh
          test -f schemas/takedown_investigation_case.schema.json
          test -f schemas/provenance.schema.json
          test -f tests/test_preflight_tools.py

      - name: Run ledger integrity and preflight tool pytest suite
        run: |
          umask 027
          python -m pytest -q tests/test_preflight_tools.py
3.1
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_preflight_tools.py \
  tests/test_ci_workflow_ordering.py
  lint-offline:
    name: Offline Lint & Formatting (Ruff)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      RUFF_NO_CACHE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Verify offline Ruff binary
        run: |
          set -euo pipefail
          umask 027
          command -v ruff >/dev/null 2>&1 || { echo "FAIL-CLOSED: ruff not found in offline runner" >&2; exit 2; }
          ruff --version

      - name: Run Ruff lint and format checks
        run: |
          set -euo pipefail
          umask 027
          ruff check --offline .
          ruff format --offline --check .

  security-offline:
    name: Offline SAST & Secret Scan (Semgrep, Gitleaks)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      SEMGREP_OFFLINE: "1"
      SEMGREP_SEND_METRICS: "off"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Run Semgrep offline rules
        run: |
          set -euo pipefail
          umask 027
          command -v semgrep >/dev/null 2>&1 || { echo "FAIL-CLOSED: semgrep not found in offline runner" >&2; exit 2; }
          if [ -d ".semgrep" ]; then
            RULES_ARG=".semgrep"
          elif [ -f "semgrep.yml" ]; then
            RULES_ARG="semgrep.yml"
          else
            echo "FAIL-CLOSED: no local Semgrep ruleset (.semgrep or semgrep.yml) found" >&2
            exit 2
          fi
          semgrep scan \
            --config "$RULES_ARG" \
            --offline \
            --disable-version-check \
            --metrics=off \
            --error \
            .

      - name: Run Gitleaks offline secret scan (tracked tree)
        run: |
          set -euo pipefail
          umask 027
          SCAN_DIR="$(mktemp -d)"
          trap 'rm -rf "$SCAN_DIR"' EXIT

          # Materialize tracked files only so untracked/ignored scratch paths cannot cause false blocks.
          git ls-files -z | while IFS= read -r -d '' rel; do
            mkdir -p "$SCAN_DIR/$(dirname "$rel")"
            git show ":$rel" > "$SCAN_DIR/$rel"
          done

          if command -v gitleaks >/dev/null 2>&1; then
            gitleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          elif command -v betterleaks >/dev/null 2>&1; then
            betterleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          else
            echo "FAIL-CLOSED: neither gitleaks nor betterleaks found in offline runner" >&2
            exit 2
          fi

#!/usr/bin/env bash
# Offline CI runner matching .github/workflows/adpbetty-ci.yml DAG order:
#   1. preflight-tools
#   2. quarantine-bundle-tests (and takedown-exhibit-validation)
#   Optional: --with-lint-security (ruff, semgrep --offline, gitleaks/betterleaks on tracked tree)

set -euo pipefail
umask 027

export PYTHONDONTWRITEBYTECODE=1
export PIP_NO_INDEX=1
export PIP_DISABLE_PIP_VERSION_CHECK=1
export ADPBETTY_OFFLINE=1

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

WITH_LINT_SECURITY=0
PARALLEL=0
PYTHON_BIN="${PYTHON_BIN:-python3}"

usage() {
  cat <<'EOF'
Usage: scripts/run_offline_ci.sh [options]

Options:
  --with-lint-security   Also run offline Ruff, Semgrep, and Gitleaks/Betterleaks gates after preflight
  --parallel             Run quarantine-bundle-tests and takedown-exhibit-validation concurrently after preflight
  --python <bin>         Python executable (default: python3)
  -h, --help             Show this help
EOF
}

die() {
  echo "FAIL-CLOSED: $*" >&2
  exit 2
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --with-lint-security) WITH_LINT_SECURITY=1; shift ;;
    --parallel) PARALLEL=1; shift ;;
    --python) PYTHON_BIN="${2:-}"; shift 2 ;;
    -h|--help) usage; exit 0 ;;
    *) die "Unknown option: $1" ;;
  esac
done

command -v "$PYTHON_BIN" >/dev/null 2>&1 || die "Python not found: $PYTHON_BIN"

stage_preflight_tools() {
  echo "[DAG 1/2] preflight-tools"
  test -f "${REPO_ROOT}/scripts/verify_bundle.sh" || die "Missing scripts/verify_bundle.sh"
  test -f "${REPO_ROOT}/scripts/bundle_and_mirror.sh" || die "Missing scripts/bundle_and_mirror.sh"
  test -f "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" || die "Missing takedown schema"
  test -f "${REPO_ROOT}/schemas/provenance.schema.json" || die "Missing provenance schema"
  test -f "${REPO_ROOT}/tests/test_preflight_tools.py" || die "Missing tests/test_preflight_tools.py"

  "$PYTHON_BIN" -m pytest -q "${REPO_ROOT}/tests/test_preflight_tools.py"
}

stage_quarantine_bundle_tests() {
  echo "[DAG 2/2] quarantine-bundle-tests"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_ci_workflow_ordering.py" \
    "${REPO_ROOT}/tests/test_quarantine_bundle_export.py" \
    "${REPO_ROOT}/tests/test_hash_certified_records.py" \
    "${REPO_ROOT}/tests/test_master_auto_track.py"
}

stage_takedown_exhibit_validation() {
  echo "[DAG 2/2] takedown-exhibit-validation"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_provenance_schema.py" \
    "${REPO_ROOT}/tests/test_build_takedown_exhibit.py" \
    "${REPO_ROOT}/tests/test_verify_bundle.py" \
    "${REPO_ROOT}/tests/test_bundle_secret_scan.py"

  local work_dir valid_case invalid_case valid_out invalid_out rc
  work_dir="$(mktemp -d)"
  trap 'rm -rf "$work_dir"' RETURN

  valid_case="${work_dir}/valid_case.json"
  invalid_case="${work_dir}/invalid_case.json"
  valid_out="${work_dir}/out_valid"
  invalid_out="${work_dir}/out_invalid"

  cat > "$valid_case" <<'EOF'
{
  "case_id": "TD-2026-001",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/1",
  "legal_basis": "dmca_copyright",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": true,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "pending"
}
EOF

  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$valid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$valid_out"

  test -f "${valid_out}/MANIFEST.sha256"
  test -f "${valid_out}/case_record.json"
  test -f "${valid_out}/exhibit_summary.json"

  for f in "${valid_out}/MANIFEST.sha256" "${valid_out}/case_record.json" "${valid_out}/exhibit_summary.json"; do
    mode="$(stat -c '%a' "$f" 2>/dev/null || stat -f '%Lp' "$f")"
    test "$mode" = "440" || die "Expected 0440 on $f, got $mode"
  done

  cat > "$invalid_case" <<'EOF'
{
  "case_id": "BAD-ID",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/2",
  "legal_basis": "court_order",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": false,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "removed"
}
EOF

  set +e
  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$invalid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$invalid_out" >/dev/null 2>&1
  rc=$?
  set -e

  test "$rc" -eq 2 || die "Expected exit code 2 on invalid case, got $rc"
  test ! -e "$invalid_out" || die "Invalid case must not create output bundle"
}

stage_lint_and_security_offline() {
  echo "[OPTIONAL] lint-offline & security-offline"
  command -v ruff >/dev/null 2>&1 || die "ruff not found"
  RUFF_NO_CACHE=1 ruff check --offline "$REPO_ROOT"
  RUFF_NO_CACHE=1 ruff format --offline --check "$REPO_ROOT"

  command -v semgrep >/dev/null 2>&1 || die "semgrep not found"
  if [[ -d "${REPO_ROOT}/.semgrep" ]]; then
    RULES_ARG="${REPO_ROOT}/.semgrep"
  elif [[ -f "${REPO_ROOT}/semgrep.yml" ]]; then
    RULES_ARG="${REPO_ROOT}/semgrep.yml"
  else
    die "No local Semgrep ruleset (.semgrep or semgrep.yml) found"
  fi
  SEMGREP_OFFLINE=1 SEMGREP_SEND_METRICS=off semgrep scan \
    --config "$RULES_ARG" \
    --offline \
    --disable-version-check \
    --metrics=off \
    --error \
    "$REPO_ROOT"

  local scan_dir
  scan_dir="$(mktemp -d)"
  trap 'rm -rf "$scan_dir"' RETURN
  git -C "$REPO_ROOT" ls-files -z | while IFS= read -r -d '' rel; do
    mkdir -p "${scan_dir}/$(dirname "$rel")"
    git -C "$REPO_ROOT" show ":${rel}" > "${scan_dir}/${rel}"
  done

  if command -v gitleaks >/dev/null 2>&1; then
    gitleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  elif command -v betterleaks >/dev/null 2>&1; then
    betterleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  else
    die "Neither gitleaks nor betterleaks found"
  fi
}

cd "$REPO_ROOT"
stage_preflight_tools

if [[ "$PARALLEL" -eq 1 ]]; then
  stage_quarantine_bundle_tests &
  pid_q=$!
  stage_takedown_exhibit_validation &
  pid_t=$!
  rc=0
  wait "$pid_q" || rc=$?
  wait "$pid_t" || rc=$?
  [[ "$rc" -eq 0 ]] || exit "$rc"
else
  stage_quarantine_bundle_tests
  stage_takedown_exhibit_validation
fi

if [[ "$WITH_LINT_SECURITY" -eq 1 ]]; then
  stage_lint_and_security_offline
fi

echo "OFFLINE_CI_PASS"
SHELL := /bin/bash
.DEFAULT_GOAL := ci

PYTHON ?= python3
RUNNER := ./scripts/run_offline_ci.sh

export PYTHONDONTWRITEBYTECODE := 1
export PIP_NO_INDEX := 1
export PIP_DISABLE_PIP_VERSION_CHECK := 1
export ADPBETTY_OFFLINE := 1

.PHONY: ci ci-parallel ci-full

ci:
	@umask 027 && $(RUNNER) --python "$(PYTHON)"

ci-parallel:
	@umask 027 && $(RUNNER) --parallel --python "$(PYTHON)"

ci-full:
	@umask 027 && $(RUNNER) --with-lint-security --python "$(PYTHON)"
bundle.shmirror.sh#!/usr/bin/env bash
# Offline CI runner matching .github/workflows/adpbetty-ci.yml DAG order:
#   1. preflight-tools
#   2. quarantine-bundle-tests (and takedown-exhibit-validation)
#   Optional: --with-lint-security (ruff, semgrep --offline, gitleaks/betterleaks on tracked tree)

set -euo pipefail
umask 027

export PYTHONDONTWRITEBYTECODE=1
export PIP_NO_INDEX=1
export PIP_DISABLE_PIP_VERSION_CHECK=1
export ADPBETTY_OFFLINE=1

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"

WITH_LINT_SECURITY=0
PARALLEL=0
PYTHON_BIN="${PYTHON_BIN:-python3}"

usage() {
  cat <<'EOF'
Usage: scripts/run_offline_ci.sh [options]

Options:
  --with-lint-security   Also run offline Ruff, Semgrep, and Gitleaks/Betterleaks gates after preflight
  --parallel             Run quarantine-bundle-tests and takedown-exhibit-validation concurrently after preflight
  --python <bin>         Python executable (default: python3)
  -h, --help             Show this help
EOF
}

die() {
  echo "FAIL-CLOSED: $*" >&2
  exit 2
}

while [[ $# -gt 0 ]]; do
  case "$1" in
    --with-lint-security) WITH_LINT_SECURITY=1; shift ;;
    --parallel) PARALLEL=1; shift ;;
    --python) PYTHON_BIN="${2:-}"; shift 2 ;;
    -h|--help) usage; exit 0 ;;
    *) die "Unknown option: $1" ;;
  esac
done

command -v "$PYTHON_BIN" >/dev/null 2>&1 || die "Python not found: $PYTHON_BIN"

stage_preflight_tools() {
  echo "[DAG 1/2] preflight-tools"
  test -f "${REPO_ROOT}/scripts/verify_bundle.sh" || die "Missing scripts/verify_bundle.sh"
  test -f "${REPO_ROOT}/scripts/bundle_and_mirror.sh" || die "Missing scripts/bundle_and_mirror.sh"
  test -f "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" || die "Missing takedown schema"
  test -f "${REPO_ROOT}/schemas/provenance.schema.json" || die "Missing provenance schema"
  test -f "${REPO_ROOT}/tests/test_preflight_tools.py" || die "Missing tests/test_preflight_tools.py"

  "$PYTHON_BIN" -m pytest -q "${REPO_ROOT}/tests/test_preflight_tools.py"
}

stage_quarantine_bundle_tests() {
  echo "[DAG 2/2] quarantine-bundle-tests"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_ci_workflow_ordering.py" \
    "${REPO_ROOT}/tests/test_quarantine_bundle_export.py" \
    "${REPO_ROOT}/tests/test_hash_certified_records.py" \
    "${REPO_ROOT}/tests/test_master_auto_track.py"
}

stage_takedown_exhibit_validation() {
  echo "[DAG 2/2] takedown-exhibit-validation"
  "$PYTHON_BIN" -m pytest -q \
    "${REPO_ROOT}/tests/test_provenance_schema.py" \
    "${REPO_ROOT}/tests/test_build_takedown_exhibit.py" \
    "${REPO_ROOT}/tests/test_verify_bundle.py" \
    "${REPO_ROOT}/tests/test_bundle_secret_scan.py"

  local work_dir valid_case invalid_case valid_out invalid_out rc
  work_dir="$(mktemp -d)"
  trap 'rm -rf "$work_dir"' RETURN

  valid_case="${work_dir}/valid_case.json"
  invalid_case="${work_dir}/invalid_case.json"
  valid_out="${work_dir}/out_valid"
  invalid_out="${work_dir}/out_invalid"

  cat > "$valid_case" <<'EOF'
{
  "case_id": "TD-2026-001",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/1",
  "legal_basis": "dmca_copyright",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": true,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "pending"
}
EOF

  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$valid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$valid_out"

  test -f "${valid_out}/MANIFEST.sha256"
  test -f "${valid_out}/case_record.json"
  test -f "${valid_out}/exhibit_summary.json"

  for f in "${valid_out}/MANIFEST.sha256" "${valid_out}/case_record.json" "${valid_out}/exhibit_summary.json"; do
    mode="$(stat -c '%a' "$f" 2>/dev/null || stat -f '%Lp' "$f")"
    test "$mode" = "440" || die "Expected 0440 on $f, got $mode"
  done

  cat > "$invalid_case" <<'EOF'
{
  "case_id": "BAD-ID",
  "target_surface": "google_search",
  "offending_url": "https://example.org/item/2",
  "legal_basis": "court_order",
  "standing_verified": true,
  "capture_sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "capture_mode": "0440",
  "lumen_publication_expected": false,
  "origin_host_notified": false,
  "google_ticket_id": null,
  "disposition": "removed"
}
EOF

  set +e
  "$PYTHON_BIN" "${REPO_ROOT}/build_takedown_exhibit.py" \
    --case "$invalid_case" \
    --schema "${REPO_ROOT}/schemas/takedown_investigation_case.schema.json" \
    --out "$invalid_out" >/dev/null 2>&1
  rc=$?
  set -e

  test "$rc" -eq 2 || die "Expected exit code 2 on invalid case, got $rc"
  test ! -e "$invalid_out" || die "Invalid case must not create output bundle"
}

stage_lint_and_security_offline() {
  echo "[OPTIONAL] lint-offline & security-offline"
  command -v ruff >/dev/null 2>&1 || die "ruff not found"
  RUFF_NO_CACHE=1 ruff check --offline "$REPO_ROOT"
  RUFF_NO_CACHE=1 ruff format --offline --check "$REPO_ROOT"

  command -v semgrep >/dev/null 2>&1 || die "semgrep not found"
  if [[ -d "${REPO_ROOT}/.semgrep" ]]; then
    RULES_ARG="${REPO_ROOT}/.semgrep"
  elif [[ -f "${REPO_ROOT}/semgrep.yml" ]]; then
    RULES_ARG="${REPO_ROOT}/semgrep.yml"
  else
    die "No local Semgrep ruleset (.semgrep or semgrep.yml) found"
  fi
  SEMGREP_OFFLINE=1 SEMGREP_SEND_METRICS=off semgrep scan \
    --config "$RULES_ARG" \
    --offline \
    --disable-version-check \
    --metrics=off \
    --error \
    "$REPO_ROOT"

  local scan_dir
  scan_dir="$(mktemp -d)"
  trap 'rm -rf "$scan_dir"' RETURN
  git -C "$REPO_ROOT" ls-files -z | while IFS= read -r -d '' rel; do
    mkdir -p "${scan_dir}/$(dirname "$rel")"
    git -C "$REPO_ROOT" show ":${rel}" > "${scan_dir}/${rel}"
  done

  if command -v gitleaks >/dev/null 2>&1; then
    gitleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  elif command -v betterleaks >/dev/null 2>&1; then
    betterleaks detect --no-git --source "$scan_dir" --redact --exit-code 1
  else
    die "Neither gitleaks nor betterleaks found"
  fi
}

cd "$REPO_ROOT"
stage_preflight_tools

if [[ "$PARALLEL" -eq 1 ]]; then
  stage_quarantine_bundle_tests &
  pid_q=$!
  stage_takedown_exhibit_validation &
  pid_t=$!
  rc=0
  wait "$pid_q" || rc=$?
  wait "$pid_t" || rc=$?
  [[ "$rc" -eq 0 ]] || exit "$rc"
else
  stage_quarantine_bundle_tests
  stage_takedown_exhibit_validation
fi

if [[ "$WITH_LINT_SECURITY" -eq 1 ]]; then
  stage_lint_and_security_offline
fi

echo "OFFLINE_CI_PASS"
scan.py  lint-offline:
    name: Offline Lint & Formatting (Ruff)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      RUFF_NO_CACHE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Verify offline Ruff binary
        run: |
          set -euo pipefail
          umask 027
          command -v ruff >/dev/null 2>&1 || { echo "FAIL-CLOSED: ruff not found in offline runner" >&2; exit 2; }
          ruff --version

      - name: Run Ruff lint and format checks
        run: |
          set -euo pipefail
          umask 027
          ruff check --offline .
          ruff format --offline --check .

  security-offline:
    name: Offline SAST & Secret Scan (Semgrep, Gitleaks)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      SEMGREP_OFFLINE: "1"
      SEMGREP_SEND_METRICS: "off"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Run Semgrep offline rules
        run: |
          set -euo pipefail
          umask 027
          command -v semgrep >/dev/null 2>&1 || { echo "FAIL-CLOSED: semgrep not found in offline runner" >&2; exit 2; }
          if [ -d ".semgrep" ]; then
            RULES_ARG=".semgrep"
          elif [ -f "semgrep.yml" ]; then
            RULES_ARG="semgrep.yml"
          else
            echo "FAIL-CLOSED: no local Semgrep ruleset (.semgrep or semgrep.yml) found" >&2
            exit 2
          fi
          semgrep scan \
            --config "$RULES_ARG" \
            --offline \
            --disable-version-check \
            --metrics=off \
            --error \
            .

      - name: Run Gitleaks offline secret scan (tracked tree)
        run: |
          set -euo pipefail
          umask 027
          SCAN_DIR="$(mktemp -d)"
          trap 'rm -rf "$SCAN_DIR"' EXIT

          # Materialize tracked files only so untracked/ignored scratch paths cannot cause false blocks.
          git ls-files -z | while IFS= read -r -d '' rel; do
            mkdir -p "$SCAN_DIR/$(dirname "$rel")"
            git show ":$rel" > "$SCAN_DIR/$rel"
          done

          if command -v gitleaks >/dev/null 2>&1; then
            gitleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          elif command -v betterleaks >/dev/null 2>&1; then
            betterleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          else
            echo "FAIL-CLOSED: neither gitleaks nor betterleaks found in offline runner" >&2
            exit 2
          fi
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_ci_workflow_ordering.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_hash_certified_records.py \
  tests/test_master_auto_track.py
  preflight-tools:
    name: Offline Tooling & Ledger Preflight Gate
    runs-on: ubuntu-latest
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install offline dependencies from wheelhouse (if present)
        run: |
          if [ -d "./wheelhouse" ]; then
            python -m pip install --no-index --find-links=./wheelhouse pytest jsonschema
          else
            python -m pytest --version
            python -c "import jsonschema; print(jsonschema.__version__)"
          fi

      - name: Verify required offline scripts and schemas exist
        run: |
          set -euo pipefail
          umask 027
          test -f scripts/verify_bundle.sh
          test -f scripts/bundle_and_mirror.sh
          test -f schemas/takedown_investigation_case.schema.json
          test -f schemas/provenance.schema.json
          test -f tests/test_preflight_tools.py

      - name: Run ledger integrity and preflight tool pytest suite
        run: |
          umask 027
          python -m pytest -q tests/test_preflight_tools.py
3.1
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_preflight_tools.py \
  tests/test_ci_workflow_ordering.py
  lint-offline:
    name: Offline Lint & Formatting (Ruff)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      RUFF_NO_CACHE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Verify offline Ruff binary
        run: |
          set -euo pipefail
          umask 027
          command -v ruff >/dev/null 2>&1 || { echo "FAIL-CLOSED: ruff not found in offline runner" >&2; exit 2; }
          ruff --version

      - name: Run Ruff lint and format checks
        run: |
          set -euo pipefail
          umask 027
          ruff check --offline .
          ruff format --offline --check .

  security-offline:
    name: Offline SAST & Secret Scan (Semgrep, Gitleaks)
    runs-on: ubuntu-latest
    needs: [preflight-tools]
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
      SEMGREP_OFFLINE: "1"
      SEMGREP_SEND_METRICS: "off"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Run Semgrep offline rules
        run: |
          set -euo pipefail
          umask 027
          command -v semgrep >/dev/null 2>&1 || { echo "FAIL-CLOSED: semgrep not found in offline runner" >&2; exit 2; }
          if [ -d ".semgrep" ]; then
            RULES_ARG=".semgrep"
          elif [ -f "semgrep.yml" ]; then
            RULES_ARG="semgrep.yml"
          else
            echo "FAIL-CLOSED: no local Semgrep ruleset (.semgrep or semgrep.yml) found" >&2
            exit 2
          fi
          semgrep scan \
            --config "$RULES_ARG" \
            --offline \
            --disable-version-check \
            --metrics=off \
            --error \
            .

      - name: Run Gitleaks offline secret scan (tracked tree)
        run: |
          set -euo pipefail
          umask 027
          SCAN_DIR="$(mktemp -d)"
          trap 'rm -rf "$SCAN_DIR"' EXIT

          # Materialize tracked files only so untracked/ignored scratch paths cannot cause false blocks.
          git ls-files -z | while IFS= read -r -d '' rel; do
            mkdir -p "$SCAN_DIR/$(dirname "$rel")"
            git show ":$rel" > "$SCAN_DIR/$rel"
          done

          if command -v gitleaks >/dev/null 2>&1; then
            gitleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          elif command -v betterleaks >/dev/null 2>&1; then
            betterleaks detect \
              --no-git \
              --source "$SCAN_DIR" \
              --redact \
              --exit-code 1
          else
            echo "FAIL-CLOSED: neither gitleaks nor betterleaks found in offline runner" >&2
            exit 2
          fi

export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_ci_workflow_ordering.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_hash_certified_records.py \
  tests/test_master_auto_track.py
  preflight-tools:
    name: Offline Tooling & Ledger Preflight Gate
    runs-on: ubuntu-latest
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install offline dependencies from wheelhouse (if present)
        run: |
          if [ -d "./wheelhouse" ]; then
            python -m pip install --no-index --find-links=./wheelhouse pytest jsonschema
          else
            python -m pytest --version
            python -c "import jsonschema; print(jsonschema.__version__)"
          fi

      - name: Verify required offline scripts and schemas exist
        run: |
          set -euo pipefail
          umask 027
          test -f scripts/verify_bundle.sh
          test -f scripts/bundle_and_mirror.sh
          test -f schemas/takedown_investigation_case.schema.json
          test -f schemas/provenance.schema.json
          test -f tests/test_preflight_tools.py

      - name: Run ledger integrity and preflight tool pytest suite
        run: |
          umask 027
          python -m pytest -q tests/test_preflight_tools.py
3.1
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_preflight_tools.py \
  tests/test_ci_workflow_ordering.py
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_preflight_tools.py \
  tests/test_ci_workflow_ordering.py
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_ci_workflow_ordering.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_hash_certified_records.py \
  tests/test_master_auto_track.py
  preflight-tools:
    name: Offline Tooling & Ledger Preflight Gate
    runs-on: ubuntu-latest
    permissions:
      contents: read
    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"
      ADPBETTY_OFFLINE: "1"
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install offline dependencies from wheelhouse (if present)
        run: |
          if [ -d "./wheelhouse" ]; then
            python -m pip install --no-index --find-links=./wheelhouse pytest jsonschema
          else
            python -m pytest --version
            python -c "import jsonschema; print(jsonschema.__version__)"
          fi

      - name: Verify required offline scripts and schemas exist
        run: |
          set -euo pipefail
          umask 027
          test -f scripts/verify_bundle.sh
          test -f scripts/bundle_and_mirror.sh
          test -f schemas/takedown_investigation_case.schema.json
          test -f schemas/provenance.schema.json
          test -f tests/test_preflight_tools.py

      - name: Run ledger integrity and preflight tool pytest suite
        run: |
          umask 027
          python -m pytest -q tests/test_preflight_tools.py
      - name: Run quarantine, workflow-ordering, drift-tracking, and certified-record pytest suites
        run: |
          umask 027
          python -m pytest -q \
            tests/test_ci_workflow_ordering.py \
            tests/test_quarantine_bundle_export.py \
            tests/test_hash_certified_records.py \
            tests/test_master_auto_track.py
export PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 ADPBETTY_OFFLINE=1
umask 027
python -m pytest -q \
  tests/test_ci_workflow_ordering.py \
  tests/test_provenance_schema.py \
  tests/test_build_takedown_exhibit.py \
  tests/test_verify_bundle.py \
  tests/test_bundle_secret_scan.py
      - name: Run pytest suites for provenance, takedown exhibit, and bundle verification
        run: |
          umask 027
          python -m pytest -q \
            tests/test_provenance_schema.py \
            tests/test_build_takedown_exhibit.py \
            tests/test_verify_bundle.py \
            tests/test_bundle_secret_scan.py
export PYTHONDONTWRITEBYTECODE=1 ADPBETTY_OFFLINE=1
umask 027
pytest -q tests/test_provenance_schema.py
# The Narrows
yes everything is rightfully mine Robert Edward Evans is my name 
An unofficial fan series crossing Iain M. Banks's Culture with Warhammer 40,000, written by Claude. It begins from scratch: it is not a continuation of any earlier story.

The Culture belongs to the estate of Iain M. Banks, and Warhammer 40,000 to Games Workshop. This is non-commercial fan work. No text from either is reproduced.

See `BIBLE.md` for the cast, rules, hardware, inventory and open threads. It contains spoilers.

## Books

- **Book One: Running Dark.** See `books/01-running-dark/`: twenty chapters in four parts, about 77,000 words.
  - `notes.md`: setting rules, inventions and open threads.
  - `ERRATA.md`: known inconsistencies and what a revision should fix.
  - `PLAN.md`: the plan and its revision after critique. It contains spoilers.
