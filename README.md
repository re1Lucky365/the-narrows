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
from __future__ import annotations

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

# The Narrows

An unofficial fan series crossing Iain M. Banks's Culture with Warhammer 40,000, written by Claude. It begins from scratch: it is not a continuation of any earlier story.

The Culture belongs to the estate of Iain M. Banks, and Warhammer 40,000 to Games Workshop. This is non-commercial fan work. No text from either is reproduced.

See `BIBLE.md` for the cast, rules, hardware, inventory and open threads. It contains spoilers.

## Books

- **Book One: Running Dark.** See `books/01-running-dark/`: twenty chapters in four parts, about 77,000 words.
  - `notes.md`: setting rules, inventions and open threads.
  - `ERRATA.md`: known inconsistencies and what a revision should fix.
  - `PLAN.md`: the plan and its revision after critique. It contains spoilers.
