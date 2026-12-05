# Changelog

## 0.1.6

- **The header shows the PR7-DB mark alone**, at the left where the word PARAGON was: PARAGON is off every family app's header (the owner's choice). The window's title, the installer and the app's name are unchanged.

## 0.1.5

- **Check for Updates works when GitHub is asked too often.** GitHub answers its update address only 60 times an hour per internet connection, and every family app and PR7-U count against the same 60 (PR7-U asks for all of them at once), so checks stopped at "GitHub couldn’t be reached (rate limit exceeded)". When GitHub says no, the newest release is now read from GitHub's web pages instead (its page, its files list and the notes from its CHANGELOG.md), which that limit doesn't cover; after a "rate limit" answer the pages are used straight away until GitHub resets. A download whose size the pages don't give is checked against its own length, so a broken one is still never run.

## 0.1.4

- The family list (`family.py`) knows the newest Paragon app: PR7-H (batch renamer and media manager),
  so links between the apps and the PR7-U offer find it.

## 0.1.3

- Knows PR7-HW, PR7-BK and PR7-TM (the family list), as 0.1.2 meant to ship; the test run no longer trips over Qt's shutdown on Windows.

## 0.1.2

- The family list (`family.py`) knows the three newest Paragon apps: PR7-HW (hardware information), PR7-BK
  (backups) and PR7-TM (terminal), so links between the apps and the PR7-U offer find them.

## 0.1.1

- The family list (`family.py`) knows the four newest Paragon apps: PR7-HX (hex editor), PR7-DB (SQLite browser),
  PR7-UN (uninstaller) and PR7-LN (launcher), so links between the apps and the PR7-U offer find them.

## 0.1.0

- First release: SQLite databases, the way DB Browser for SQLite works.
- Database Structure, Browse Data (page by page, column filters, Edit Database Cell), Edit Pragmas, Execute SQL
  (highlighting, current statement, errors pointed out, Stop).
- Every change waits for Write Changes; Revert Changes throws it away.
- Create / Modify Table, Create Index; CSV and SQL import / export; Compact, Integrity and Foreign-Key checks.
- Open with for SQLite files; OBSIDIAN and AURORA finishes; Check for Updates.
