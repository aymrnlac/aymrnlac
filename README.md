# aymrnlac

Zero-dependency developer tools, binary forensics utilities, and deterministic Claude Code agent skills in **Rust**, **TypeScript**, and **Python**.  
Every repository is offline-first, MIT-licensed, verified against independent test oracles, and tested on multi-OS GitHub Actions CI.

## Flagship CLI Tools

| Repository | Stack | Core Problem Solved |
| :--- | :--- | :--- |
| [**`ghostbytes`**](https://github.com/aymrnlac/ghostbytes) | Rust (`#![forbid(unsafe_code)]`, 0 deps) | Binary ghost-data X-Ray for JPEG, PNG, PDF, ZIP/DOCX/XLSX, and SQLite with an offline light/dark forensic HTML report and lossless JPEG/PNG scrubber. |
| [**`globproof`**](https://github.com/aymrnlac/globproof) | Rust (0 deps) | Compiles `.gitignore`, `.dockerignore`, and `CODEOWNERS` into NFA→DFA and synthesizes shortest BFS witness paths for shadowed rules, unreachable negations, and diffs. |
| [**`import-dom`**](https://github.com/aymrnlac/import-dom) | TypeScript / Node (0 deps) | Cooper-Harvey-Kennedy dominator tree computing exact single-cut removal savings across `package-lock.json` lockfiles and local JS/TS import graphs. |
| [**`retrystorm`**](https://github.com/aymrnlac/retrystorm) | Python 3.12 (stdlib) | Analytical hop-amplification & deadline-overrun checker paired with a seeded discrete-event simulator detecting metastable retry-storm collapse. |

## Claude Code Agent Skills

Deterministic, zero-dependency Python 3.12 skills packaged for `npx skills add aymrnlac/<repo>`, Claude Code `/plugin marketplace add aymrnlac/<repo>`, or direct copy into `~/.claude/skills/`.

| Skill | What It Verifies Deterministically |
| :--- | :--- |
| [**`yaml-coerce`**](https://github.com/aymrnlac/yaml-coerce) | YAML 1.1 vs 1.2 scalar coercion traps (`3.10 -> 3.1`, `NO -> false`, `22:22 -> 1342`, `0755 -> 493`, duplicate keys) with `--fix-suggest`. |
| [**`winlinux-parity`**](https://github.com/aymrnlac/winlinux-parity) | Windows-to-Linux CI breaks via the git index (case collisions, exact-case imports/links, `100644`/CRLF shebangs, reserved names, `MAX_PATH`) with `--fix-commands`. |
| [**`timebomb`**](https://github.com/aymrnlac/timebomb) | Authoritative UTC `CLOCK:` check + expiry sweep across dates, JWT `exp`/`nbf`, PEM certificate `notAfter` (stdlib DER), and EOL runners/runtimes. |

## Verified CLI Output

<details open>
<summary><strong><code>ghostbytes</code></strong> — 5-format binary ghost-data X-Ray + lossless scrub (<code>&lt;1ms</code>)</summary>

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
<summary><strong><code>globproof</code></strong> — DFA shadowing &amp; BFS witness prover for <code>CODEOWNERS</code></summary>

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
<summary><strong><code>import-dom</code></strong> — Dominator-tree single-cut savings on <code>package-lock.json</code></summary>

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
<summary><strong><code>retrystorm</code></strong> — Metastable retry-storm collapse vs. retry-budget recovery</summary>

```text
$ python -m retrystorm check examples/checkout_cascade.json --seed 42 --compare-fix
[analytical] max amplification: 27x (gateway -> checkout -> payment -> ledger)
[baseline]   status=COLLAPSED (metastable)  29.4% goodput  end-backlog=1482
  load:      |+====@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@|  (._-=+#@ = 0..100% peak worker util)
[compare-fix: retry_budget=0.10, jitter=full] status=RECOVERED (stable)  84.4% goodput  end-backlog=0
  load:      |+====@@@@@+=+=+++++===++=++===+=+=+|  (._-=+#@ = 0..100% peak worker util)
```

</details>

## Engineering Principles

- **Zero external dependencies by default** — standard library, `#![forbid(unsafe_code)]`, and clean algorithms before pulling in transitive dependency trees.
- **Oracle-verified correctness** — core engines are cross-checked against independent brute-force matchers, analytical bounds, or corrupt-byte fuzz suites.
- **Deterministic & offline** — reproducible seeds, structured JSON output, explicit CI exit codes, and zero runtime network calls.
