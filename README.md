# aymrnlac

I build small developer tools and Claude Code skills in Rust, TypeScript, and Python.

Everything here runs offline with zero third-party packages. No accounts, no API keys, and no giant dependency installs just to run one command. Every project is MIT licensed and tested on Linux and Windows (plus macOS for the Rust binaries).

## 48-second walkthrough

Watch how all seven tools work together in under a minute:

https://github.com/user-attachments/assets/3174f9c0-a9b6-4846-af2a-9958787c93bb

## Command-line tools

If you are new to any of these, start with `ghostbytes`. You can download a ready-to-run file and test it in ten seconds without installing a programming language.

| Tool | Language | What it helps you do |
| :--- | :--- | :--- |
| [**ghostbytes**](https://github.com/aymrnlac/ghostbytes) | Rust | Checks photos, PDFs, Word/ZIP files, and SQLite databases for old cropped or deleted data still hiding inside before you share them. |
| [**globproof**](https://github.com/aymrnlac/globproof) | Rust | Finds broken or overridden rules in `.gitignore`, `.dockerignore`, and `CODEOWNERS` files, and shows an exact example path that breaks. |
| [**import-dom**](https://github.com/aymrnlac/import-dom) | TypeScript / Node | Tells you how many packages or kilobytes you will actually delete if you remove one dependency from a JavaScript or TypeScript project. |
| [**retrystorm**](https://github.com/aymrnlac/retrystorm) | Python 3.12 | Simulates what happens when microservices retry each other during a short outage, and tests whether adding a retry budget stops the crash. |

## Skills for Claude Code

These add small local Python scripts to Claude Code so Claude checks facts directly instead of guessing from memory.

| Skill | What it catches |
| :--- | :--- |
| [**yaml-coerce**](https://github.com/aymrnlac/yaml-coerce) | Unquoted YAML values that silently change type (like `3.10` turning into `3.1` or `NO` turning into `false`). |
| [**winlinux-parity**](https://github.com/aymrnlac/winlinux-parity) | Files that work fine on Windows but break on Linux CI (wrong letter case in imports, missing execute bits, Windows CRLF line endings). |
| [**timebomb**](https://github.com/aymrnlac/timebomb) | Expired dates in comments, expired JWT tokens, expiring SSL certificates, and old GitHub Actions runners checked against today's real UTC date. |

To add any skill in Claude Code, run:

```bash
npx skills add aymrnlac/<repo>
```

You can also add it inside Claude Code with `/plugin marketplace add aymrnlac/<repo>`, or just copy the `skills/<name>/` folder into `~/.claude/skills/`.

## Quick previews

<details open>
<summary><strong>ghostbytes</strong> — check 5 demo files and scrub the JPEG/PNG leaks</summary>

```text
$ ghostbytes demo --scrub
ghostbytes X-Ray Report
==============================================================================
SEV    KIND    GHOST      FILE                          CODES
------------------------------------------------------------------------------
[HIGH] SQLITE  4.1 KB     app_export.sqlite             SQLITE_FREEBLOCK_CARVE, SQLITE_FREE...
[HIGH] PDF     742 B      contract_redacted.pdf         PDF_INC_REV, PDF_UNFLATTENED_ANNOT,...
[HIGH] JPEG    341 B      cropped_badge.jpg             JPG_EXIF_GPS, JPG_EXIF_THUMB, JPG_P...
[HIGH] ZIP     286 B      quarterly_report.docx         ZIP_DUPLICATE_ENTRY, ZIP_GHOST_LFH
[HIGH] PNG     312 B      screenshot_acropalypse.png    PNG_POST_IEND, PNG_META_CHUNK
==============================================================================
Summary: files scanned=5 | files with ghost data=5 | findings=13 | total ghost bytes=5857 (5.7 KB) | elapsed_ms=0

[SCRUB] cropped_badge.jpg          -> scrubbed/cropped_badge.jpg          (-431 B, remaining_scrubbable=0)
[SCRUB] screenshot_acropalypse.png -> scrubbed/screenshot_acropalypse.png (-312 B, remaining_scrubbable=0)
```

</details>

<details>
<summary><strong>globproof</strong> — find overridden rules in CODEOWNERS</summary>

```text
$ cargo run --quiet -- check examples/CODEOWNERS.sample   # exit 1
globproof check: examples/CODEOWNERS.sample (codeowners, 7 rules)

[shadowed] line 5: /docs/*.md @docs-team
  reason:  overridden by line 9 (*.md @tech-writers)
  witness: docs/.md

[shadowed] line 6: /services/payments/ @payments-team
  reason:  overridden by lines 10, 13; witness matched by line 10 (/services/** @platform-eng)
  witness: services/payments/a

found 2 hazard(s) (2 shadowed, 0 unreachable_negation, 0 redundant)
```

</details>

<details>
<summary><strong>import-dom</strong> — see how many packages one removal really deletes</summary>

```text
$ node src/cli.ts --lock examples/sample-lock.json --top 5
import-dom | mode: lockfile (v3) | source: examples/sample-lock.json
Reachable packages: 15 | Direct roots: 4 | Unreachable: 0

Rank | Package            | Exclusive Cut | Reachable | Share
-----+--------------------+---------------+-----------+------
   1 | pdf-exporter@2.1.0 |        6 pkgs |    8 pkgs | 40.0%
   2 | font-kit@1.5.0     |        3 pkgs |    3 pkgs | 20.0%
   3 | legacy-auth@1.2.0  |        3 pkgs |    3 pkgs | 20.0%
   4 | http-client@3.0.0  |        2 pkgs |    4 pkgs | 13.3%
   5 | graph-a@1.0.0      |        2 pkgs |    2 pkgs | 13.3%
```

</details>

<details>
<summary><strong>retrystorm</strong> — watch a 5-second fault snowball, then test the fix</summary>

```text
$ python -m retrystorm check examples/checkout_cascade.json --seed 42 --compare-fix
[analytical] max amplification: 27x (gateway -> checkout -> payment -> ledger)
[baseline]   status=COLLAPSED (metastable)  29.4% goodput  end-backlog=1482
  load:      |+====@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@|  (._-=+#@ = 0..100% peak worker util)
[compare-fix: retry_budget=0.10, jitter=full] status=RECOVERED (stable)  84.4% goodput  end-backlog=0
  load:      |+====@@@@@+=+=+++++===++=++===+=+=+|  (._-=+#@ = 0..100% peak worker util)
```

</details>

## How I build these

I stick to standard libraries whenever I can, test core logic against brute-force reference checks, and keep every tool offline so it works the same way on your laptop as it does in CI.
