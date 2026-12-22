---
name: haft
description: >-
  Use this skill when saving, uploading, importing, downloading, reading,
  searching, organizing, or maintaining Pinned Folder Briefs for documents,
  transcripts, plans, proposals, or media on a Haft vault using the `haft` CLI.
version: 1.0.0
---

# Operating Haft (`haft` CLI)

Use the `haft` CLI to read from, publish to, download from, and maintain **Pinned Folder Briefs** on local or configured remote Haft vaults (`https://<remote-slug>.haft.sh`).

For specialized **remote-only media registration** (`POST /api/automation/v1/media-ingest`) and CDN/catalog verification, see `athabasca-ops/haft-remote-media-operations`.

## Environment & Sandbox Note

`haft` reads credentials and remote config from `~/.haft/remotes.json` and connects to configured `https://<remote-slug>.haft.sh` origins. If a `haft` command fails inside a sandbox with `EPERM: operation not permitted`, retry the exact command outside the sandbox.

## 1. Check CLI Version & Discover Remotes

Before live remote operations, verify your installed CLI version and available remotes:

```bash
haft version --json
haft update --check --json
haft remotes
```

Use the `Slug` column (`<remote-slug>`) as the `--remote <remote-slug>` argument in all remote commands (or `--vault <vault-path>` for local vaults).

## 2. Pinned Folder Briefs (`haft brief`)

Pinned Folder Briefs attach durable, concurrent-safe project status, unresolved blockers/decisions/reviews, linked files, and newest-first updates to a marked folder (`<folder>/.haft-brief/`). They appear automatically in both Folder Grid and Reader Viewer for that folder and every descendant folder or file, while strictly preserving vault folder permissions.

### Agent Operating Rhythm
1. **Session start:** Resolve and read the nearest marked ancestor brief for the folder you are working in so you see active blockers, open decisions, linked files, and recent updates from other agents:
   ```bash
   haft brief read --path <project-folder> --remote <remote-slug> --json
   ```
2. **Check what changed since your last report:** Pass the previous `watermark` (`bwm1_...`) or an ISO-8601 timestamp:
   ```bash
   haft brief changes --path <project-folder> --since <watermark-or-iso> --remote <remote-slug> --json
   # Or combine read + delta in one call:
   haft brief read --path <project-folder> --since <watermark-or-iso> --remote <remote-slug> --json
   ```
3. **Record milestones, blockers, decisions, or review requests:** Append an immutable entry (concurrent-safe across parallel agents via per-invocation or explicit `--idempotency-key`). Writes require an **exact marked folder** by default; pass `--nearest` only when intentionally appending to the nearest marked ancestor:
   ```bash
   haft brief append \
     --path <project-folder> \
     --kind update \
     --title "Short headline" \
     --body "Concise summary of what changed and what is ready next." \
     --link <project-folder>/path/to/artifact.md \
     --remote <remote-slug> --json
   ```
   Supported `--kind` values:
   - `update` — progress note or handoff
   - `blocker` — pinned at top until resolved
   - `decision` — open decision pinned at top until resolved
   - `review` — review request pinned at top until resolved
   Use `--body-stdin` for multi-line bodies and `--context-path <subfolder-or-file>` when recording an update from a nested subfolder.
4. **Resolve an open blocker, decision, or review:** Resolution is append-only and permanent:
   ```bash
   haft brief resolve \
     --path <project-folder> \
     --item <entry-id> \
     --note "Outcome and verification summary" \
     --remote <remote-slug> --json
   ```
5. **Initialize or update a brief marker on a folder (editor/owner only):**
   ```bash
   haft brief init --path <project-folder> --title "<Project Title>" --remote <remote-slug> --json
   haft brief set --path <project-folder> --title "<Updated Title>" --status active --remote <remote-slug> --json
   haft brief list --remote <remote-slug> --json
   ```

## 3. Search & Browse Existing Documents

`haft query` requires at least one query text or filter (a bare query exits with code `2`; no matching results exits with code `3`).

```bash
# Search by keyword
haft query --remote <remote-slug> "<search-terms>" --limit 20 --json

# List markdown documents or recently updated files
haft query --remote <remote-slug> --source-kind markdown --limit 50 --json
haft query --remote <remote-slug> --updated-after 2026-01-01T00:00:00Z --limit 50 --json

# Filter by folder prefix
haft query --remote <remote-slug> --path-prefix <folder-prefix>/ --limit 50 --json
```

## 4. Read or Download Vault Artifacts

### Read indexed document text (`haft get`)
```bash
# By vault slug (no .md extension), handle, or Reader URL
haft get --remote <remote-slug> <folder>/<document-slug>
haft get --remote <remote-slug> --metadata-only <folder>/<document-slug>
```

### Download raw files, folders, or HTML review packages (`haft download`)
```bash
# Preview without writing local files
haft download --remote <remote-slug> <vault-path> --out ./downloaded --dry-run --json

# Download a file or folder (use --with-assets to fetch relative HTML/CSS media)
haft download --remote <remote-slug> <vault-path> --out ./downloaded --with-assets --json
```

## 5. Upload / Import Files to a Remote Vault

Always pass `--wait --json` so you get the final durable import status and Reader URL.

### Default Naming Convention (`YYYYMMDD-HHMMSS-title`)
By default, prefix every newly uploaded folder name and standalone asset filename with a local creation timestamp in **`YYYYMMDD-HHMMSS-title`** format (e.g., `reports/20261222-071500-summary.md` or `reviews/20261222-071500-cut-v2`).
- Use lowercase hyphenated slugs for `title` (e.g., `$(date +%Y%m%d-%H%M%S)-my-title`).
- Only omit the timestamp prefix when updating an existing path in place (`--overwrite`) or when the user explicitly specifies an exact path without a timestamp.

### Single file to an exact vault path
```bash
haft import --remote <remote-slug> \
  --path <folder>/20261222-071500-report.md \
  --wait --json /path/to/local-file.md
```

### Multiple files into a dedicated folder
```bash
haft import --remote <remote-slug> \
  --target-folder <folder>/20261222-071500-package \
  --wait --json /path/to/doc.md /path/to/preview1.png
```

### HTML review package (HTML page + relative media)
Upload the whole folder with `--recursive` so subdirectories and relative asset links stay intact:
```bash
haft import --remote <remote-slug> \
  --target-folder <folder>/20261222-071500-review \
  --recursive --wait --json ./my-review
```
- `--recursive` is required so subfolders such as `frames/` or `videos/` are preserved.
- Reference media in HTML by relative paths inside the package (`frames/shot01.png`, `videos/clip01.mp4`). Do not use `file://`, absolute `/...`, `../`, or local machine paths.
- Keep review pages scriptless: use native `<audio controls>`, `<video controls>`, and `<img>`.

### Overwriting an existing file
By default `--on-duplicate` is `clone`. To replace an existing file in place:
```bash
haft import --remote <remote-slug> \
  --path <folder>/<existing-file>.md \
  --overwrite --wait --json /path/to/local-file.md
```

### From stdin (single file)
```bash
cat report.md | haft import - --name report.md --remote <remote-slug> --target-folder <folder> --wait --json
```

## 6. Move or Rename Files on a Remote Vault

```bash
# Move/rename one file to an exact path
haft move <old/path.md> <new/path.md> --remote <remote-slug> --wait --create-destination

# Move one or more files into a directory (trailing slash required for single source)
haft move <file1.md> <file2.md> <archive/> --remote <remote-slug> --wait --create-destination
```

## 7. Validation Checklist

After every `haft import`, verify in the JSON response:
1. `"ok": true` and `data.response.job.state == "completed"`
2. `data.response.indexed == true`
3. Extract `data.response.files[*].vaultPath` and `data.response.files[*].page.readerUrl` and report clickable Reader URL(s) back to the user.
