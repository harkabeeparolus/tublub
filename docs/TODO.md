# TODO — unscheduled work

Ideas that are not scheduled and not commitments. See [`design.md`](design.md)
for the architecture they build on and [`decisions.md`](decisions.md) for the
decision log. Each item below needs its own decision entry when it lands.

Multi-sheet input support shipped 2026-08-05 — see `CHANGELOG.md` `[0.6.0]`
for what landed and [`decisions.md`](decisions.md) 016-024 for why. Two
sub-tasks from that roadmap were dropped rather than shipped, noted here
because nothing else records them:

- **Dedicated test fixtures.** They landed incrementally alongside each
  feature, so `tests/conftest.py` already carried every fixture the roadmap's
  fixtures task listed by the time that task came up.
- **A flag table in `README.md`.** Declined — README has never had one and
  `--help` is the single source of truth for the flag surface, so adding one
  would have introduced a second list to keep in sync.

---

## Smaller multi-sheet extensions

- `book.xlsx::Sheet1` per-input selection — the `::` separator stays
  reserved for this (and is why `__` was chosen for expansion titles).
  Unlocks selection in multi-input mode.
- `--exclude-sheet NAME` — "everything but the Notes sheet".
- `--list-sheets -t json` machine-readable listing — would lift the
  `--list-sheets`/`-t` mutual exclusion; don't foreclose it, don't build it
  yet.

---

## Dev tooling and testability

- **nox for multi-version test runs.** The pytest `filterwarnings = ["error"]`
  guard was verified on the 3.10 CI leg with a one-off
  `uv run --isolated --python 3.10 pytest`. If local multi-version runs become
  routine, adopt nox (the standard multi-Python runner, with a uv backend)
  rather than accumulating custom uv invocations; pylendar has no existing
  pattern for this either.
- **csv options entangle load and save at the CLI level.** `-d`/`-q`/`--dialect`
  sit in both `load_args` and `save_args` for csv, so a cli-level test of the
  save side must load from JSON to keep the option out of the parse (see
  `test_csv_save_options_reach_the_writer`), and content detection can reroute
  a fixture to tsv so the option under test is never consulted at all. Worth
  exploring a refactor for testability — e.g. collecting `extra_args` into
  per-phase dicts keyed by the input/output formats — without changing the
  flag surface, which deliberately applies one option to both phases.

---

The three sections below came out of the 2026-08-31 code audit (the fixes
that landed immediately did so with decision 033). Each open item needs its
own analysis before acting — some may turn out to be deliberate or not worth
the churn.

## Release and CI plumbing — DONE

Shipped (unreleased): `python-publish.yml` checks the release tag against
the `pyproject.toml` version, runs `just ci`, and builds with `just build`
instead of re-implementing it; `tests.yml` gained `timeout-minutes` and a
cancel-in-progress concurrency group; mypy config moved to `[tool.mypy]`
(covering `tests/`, with a per-module ignore for tablib only); Beta and
Python 3 classifiers added; `zizmor.yml` triggers normalized to match
`tests.yml`. Two findings resolved as deliberate, no decision entry (CI
tightening is not architecture): the matrix keeps running full `just ci`
because typecheck results vary by interpreter and the duplicated ruff run
costs about a second, and per-version Python classifiers were declined
because `requires-python` already advertises the floor and a version list
rots.

## Test-suite gaps — DONE

Shipped (unreleased): csv's three `save_args` are driven through one real
`-t csv` export from a JSON input (the unix dialect quotes everything, making
each option separately visible; a CSV input would let the same options reshape
the parse) and `-q` through a real load; a new exit-codes section pins parser
rejections at 2 and runtime failures at `sys.exit(message)` (in-process the
code is the message string, which the interpreter maps to status 1); a
two-sheet ODS conversion is asserted through both save and `--list-sheets`,
and HTML/RST book exports keep both sheets with no fallback warning (rst
asserts data, not titles — tablib's rst `export_book` emits none);
`--no-xlsx-optimize` loads a real two-sheet workbook whole, flagged in its
docstring as a tablib-boundary guard because `filter_args`' silent-drop
design leaves no tublub mutation that could fail it; `print_databook`'s
heading-only branch is hit via a selected empty sheet; and
`[tool.pytest.ini_options]` adds `testpaths`, `--strict-markers`, and
`filterwarnings = ["error"]` with no ignores (the suite is warning-clean on
3.10 and 3.14). Declined as over-coverage: a dataset-level ODS test (subsumed
by the book round-trip plus existing binary-path coverage, and the doc claims
are specifically multi-sheet), cli-level and single-sheet `--no-xlsx-optimize`
variants (parse level already covered; no additional failure mode), and a
dedicated exit-0 test (`rc == 0` is asserted throughout). A `--dialect` *load*
test turned out impossible at the time — writing it revealed the flag was
inert on load, fixed since with decision 035 — so only the save side was
covered then.

## Small behavior and docs quirks

- `_is_int_token` accepts every `int()` spelling — `1_0` selects index 10,
  `+1` index 1, padded whitespace parses — looser than 030's bare-decimal
  rule for range endpoints. Any tightening must keep `-s -1` erroring as
  index -1 (the guarantee 030 leans on), and `name:` already rescues titles
  shaped like these.
- `CHANGELOG.md` declares Keep a Changelog but defines no link references,
  so every `[X.Y.Z]` heading renders as literal brackets.
- **Upstream the csv `--dialect` fix to tablib.** Decision 035 works around
  tablib's csv `import_set`/`export_stream_set` running
  `kwargs.setdefault("delimiter", ",")` before `csv.reader`/`csv.writer`,
  which lets the default beat any `dialect=` kwarg. The clean upstream fix is
  to skip that default when a dialect is given (or drop it: the csv module
  defaults to a comma anyway, and tsv could pass its tab as `delimiter=`).
  Worth an issue or PR against tablib; tublub's explicit delimiter stays
  correct and harmless whether or not it lands, so nothing here depends on it.
- **Upstream `skip_lines` on the workbook readers.** Tablib's `import_book`
  for xlsx, xls and ods takes `headers=` but not `skip_lines=`, while every
  per-sheet `import_sheet` already accepts it — `import_book` just never
  forwards it. If it did, `--skip-lines` would work whole-book like `-H`
  and the probe path of decisions 032/037 would go dead — including 038's
  refusal of an ODS file whose first sheet has a banner line narrower than
  the table, the one `--skip-lines` use that still does not work.
- **Tablib's ODS reader ignores `number-rows-repeated`** (found in the
  2026-12-22 review, reproduced on tablib 3.10.0). `import_sheet` counts
  `table-row` elements, and consecutive identical rows are stored once with
  a repeat count. So `--skip-lines 2` over two identical banner rows skips
  three lines and promotes a data row to the header, and — with no option at
  all — three identical data rows load as one. Not fixable in tublub without
  reimplementing the reader; needs an upstream issue.
- **A ragged ODS sheet without load options is still a traceback.** Plain
  `tublub banner.ods` (rows of unequal width) dies with Tablib's
  `InvalidDimensions`; 038 only converts it on the option-probe path. A
  clean message at the load boundary would cover this and a `--skip-lines`
  count too small to clear the banner.
