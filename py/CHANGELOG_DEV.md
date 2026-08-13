# Changelog for Unreleased User-facing Updates

**When releasing, move these changelog items to `CHANGELOG.md`.**

- Volume downloads now validate every downloaded block and the total file size. `modal volume get` writes to a
  temporary file and only replaces the destination after validation, preventing short HTTP responses from silently
  creating sparse or truncated files.
