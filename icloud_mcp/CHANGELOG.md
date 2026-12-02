# Changelog

## 1.3.3
- `move` only warns when a rename looks accidental: a folder moved into another folder under a new name, or a file whose extension changed or disappeared. Deliberate renames stay quiet

## 1.3.2
- `search` can no longer exhaust the memory of a small host: only one search at a time, at most 150 folders (max 300) and 45 s (max 90 s) per search, and the scanned folder tree is released afterwards. A cut-off search says why (`stopped_by`)
- `move` reports what happened (`action`: moved / renamed / moved_and_renamed) and warns when a missing destination folder turned the move into a rename
- `move` can move items whose current name contains characters like `:` as long as they keep their name

## 1.3.1
- `import_from_mycloud` finds files whose names use another Unicode spelling or old encoding (NFD umlauts, Latin-1 bytes, mojibake like „WÃ¶lk“)

## 1.3.0
- `write_folders`: optionally limit writing and moving to released iCloud folders
- `import_from_mycloud`: copy a file from your network storage (`import_root`, mounted read-only) straight into iCloud – server-side, never overwrites, original untouched, size check after upload

## 1.2.0
- Optional write access (`allow_write`): `write_file` (new files, large files in chunks), `make_dir`, `move` (move/rename)
- Overwriting and deleting stay impossible; every write is logged to `/data/audit.log`

## 1.1.0
- Standalone repository: https://github.com/Jetschin/ha-icloud-mcp
- Sign-in page and notifications in English or German (option `language`)
- Tool descriptions and messages for Claude in English
- Dark mode for the sign-in page

## 1.0.1
- Apple ID may be empty when saving the configuration

## 1.0.0
- First version: read-only iCloud Drive access (list_dir, search, file_info, read_text, render_pdf_page, read_image, read_bytes, status)
- Sign-in with 2FA via the “iCloud” page in the HA sidebar; the password is never stored
- Home Assistant notification when the Apple session needs to be renewed
