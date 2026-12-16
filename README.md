# aymrnlac

Systems tooling, static analysis, graph algorithms, and reliability simulation.
Small, zero-dependency CLIs verified against independent test oracles.

## Selected Projects

| Project | Stack | Summary |
| :--- | :--- | :--- |
| [`ghostbytes`](https://github.com/aymrnlac/ghostbytes) | Rust (zero deps) | Binary ghost-data X-Ray for JPEG, PNG, PDF, ZIP/DOCX/XLSX, and SQLite with an offline light/dark forensic HTML report and lossless JPEG/PNG scrubber. |
| [`globproof`](https://github.com/aymrnlac/globproof) | Rust (zero deps) | Formal NFA→DFA + BFS witness prover for `.gitignore`, `.dockerignore`, and `CODEOWNERS` shadowing, unreachable negations, and semantic diffs. |
| [`import-dom`](https://github.com/aymrnlac/import-dom) | TypeScript / Node (zero deps) | Cooper-Harvey-Kennedy dominator tree computing exact single-cut removal savings on `package-lock.json` lockfiles and JS/TS import graphs. |
| [`retrystorm`](https://github.com/aymrnlac/retrystorm) | Python 3.12 (stdlib) | Analytical hop-amplification and discrete-event queueing simulator catching deadline overruns and metastable retry-storm collapse. |

## Claude Code Agent Skills

| Skill | Summary |
| :--- | :--- |
| [`yaml-coerce`](https://github.com/aymrnlac/yaml-coerce) | Deterministic YAML 1.1 vs 1.2 scalar coercion scanner (`3.10 -> 3.1`, `NO -> false`, `22:22 -> 1342`, `0755 -> 493`) with `--fix-suggest`. |
| [`winlinux-parity`](https://github.com/aymrnlac/winlinux-parity) | Git-index Windows-to-Linux CI parity checker (case collisions, exact-case imports/links, `100644`/CRLF shebangs, reserved names) with `--fix-commands`. |
| [`timebomb`](https://github.com/aymrnlac/timebomb) | Authoritative UTC clock + expiry sweep for dates, JWT `exp`/`nbf`, PEM cert `notAfter` (stdlib DER), and EOL runners/runtimes. |

Install via `npx skills add aymrnlac/<repo>` (or Claude Code `/plugin marketplace add aymrnlac/<repo>`).

## Snapshots

### `globproof`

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

### `import-dom`

```text
$ node src/cli.ts --lock examples/sample-lock.json --top 8
import-dom | mode: lockfile (v3) | source: examples/sample-lock.json
Reachable packages: 15 | Direct roots: 4 | Unreachable: 0

Rank | Package            | Exclusive Cut | Reachable | Share
-----+--------------------+---------------+-----------+------
   1 | pdf-exporter@2.1.0 |        6 pkgs |    8 pkgs | 40.0%
   2 | font-kit@1.5.0     |        3 pkgs |    3 pkgs | 20.0%
   3 | legacy-auth@1.2.0  |        3 pkgs |    3 pkgs | 20.0%
   4 | http-client@3.0.0  |        2 pkgs |    4 pkgs | 13.3%
   5 | graph-a@1.0.0      |        2 pkgs |    2 pkgs | 13.3%
   6 | shared-utils@1.4.0 |        2 pkgs |    2 pkgs | 13.3%
   7 | zlib-codec@0.9.0   |        2 pkgs |    2 pkgs | 13.3%
   8 | glyph-parser@2.0.1 |         1 pkg |    2 pkgs |  6.7%
... showing top 8 of 15 nodes (use --top N to see more)
```

### `retrystorm`

```text
$ python -m retrystorm check examples/checkout_cascade.json --seed 42 --compare-fix
retrystorm: checkout-cascade (entry=gateway, rps=75, duration=35s)
  fault: ledger [5s..10s] latency=420ms err=0%

[analytical]
  max amplification: 27x (gateway -> checkout -> payment -> ledger)
  per-service amp:   gateway=1x, checkout=3x, payment=9x, ledger=27x
  ! deadline overrun: gateway -> checkout timeout=700ms < callee_worst=1075ms (+375ms)
  ! deadline overrun: checkout -> payment timeout=320ms < callee_worst=520ms (+200ms)

[baseline] status=COLLAPSED (metastable)  seed=42
  requests: 2582 arrived, 346 ok, 832 failed (29.4% goodput)
  retries:  10272 sent, 0 suppressed by budget
  sat:      peak=100.0%  post-fault=100.0%  end-backlog=1482
  load:     |+====@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@|  (._-=+#@ = 0..100% peak worker util)
  ! collapse: sustained saturation on 'gateway' (100.0% >= 85%)
  ! collapse: sustained saturation on 'checkout' (100.0% >= 85%)
  ! collapse: sustained saturation on 'payment' (100.0% >= 85%)
  ! collapse: sustained saturation on 'ledger' (100.0% >= 85%)
  ! collapse: backlog failed to drain (end=1482, min_tail=976)

[compare-fix: retry_budget=0.10, jitter=full] status=RECOVERED (stable)  seed=42
  requests: 2582 arrived, 2170 ok, 401 failed (84.4% goodput)
  retries:  244 sent, 1397 suppressed by budget
  sat:      peak=100.0%  post-fault=59.3%  end-backlog=0
  load:     |+====@@@@@+=+=+++++===++=++===+=+=+|  (._-=+#@ = 0..100% peak worker util)
```

## Engineering Notes

- **Stdlib and zero-dependency first** — reach for the language runtime and a clean algorithm before pulling in a dependency tree.
- **Oracle-verified tests** — cross-check core algorithms against independent brute-force or analytical ground truth rather than relying only on hand-picked fixtures.
- **Deterministic, offline CLIs** — reproducible seeds, machine-readable JSON output, and explicit exit codes designed for CI and local inspection.
