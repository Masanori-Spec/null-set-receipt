# NullSetReceipt

[配布ZIPをダウンロード](./NullSetReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline SQLite nullable membership and anti-join migration planner.** Python 3.10+ standard library / SQLite engine · MIT · no network, account, package installation or real database connection.

日本語（配布ZIP内: `README.ja.md`） · Validation and sources（配布ZIP内: `VALIDATION.md`）

## Why

Replacing a nullable `NOT IN` with `NOT EXISTS` may change both selected rows and SQL's unknown (NULL) result. On a composite key, a partial NULL does not necessarily make the entire row comparison unknown: `(2,2)` definitely differs from `(1,NULL)`, while `(1,2)` may match it. An empty right-hand set is a special case: `NOT IN` is true even for NULL on the left. Null-safe `IS` is also different from ordinary equality. Comparing only the WHERE count can miss different row identities, NULL-versus-false, filtering changes, or clause effects hidden by AND/OR.

The tool accepts explicit left rows, two right-hand key sets, old membership clauses, permitted candidate alternatives and consumer views. It finds the fewest allowed changed clauses that restore required old observations and protect required candidate observations, verifies each candidate on the actual SQLite engine, and exports executable SQL experiments plus a reproducible receipt. No application SQL or existing database is executed.

## Quick start

In the extracted folder, use fresh output paths:

    python -B null_set.py plan examples/01-not-in-null-poison-versus-not-exists.json --out receipt.json --export reviewed
    python -B null_set.py check examples/01-not-in-null-poison-versus-not-exists.json receipt.json
    python -B reviewed/replay.py reviewed/recipe.json

Example 01: old ordinary equality NOT EXISTS compares against RHS keys 1 and NULL. The candidate NOT IN changes nonmatching 2 and NULL from true to unknown. Removing the RHS NULL alone does not restore the left NULL case or preserve the protected effective RHS count. The one-clause permitted old form restores required observations. Example 02 shows partial NULL in row-value comparison; Example 17 shows WHERE and scalar-CHECK behavior; Example 28 shows tie-break by collateral observations.

Export includes recipe.json, standalone replay.py, trace.json, observations.json, query.json (generated templates) and one self-contained .sql per fixture. The SQL files contain only synthetic CREATE/INSERT/query statements and must be run in a **new disposable SQLite database**. If the SQLite command-line program is already available, one may start it on :memory:, read the file, and inspect observed, where_observed, check_probe and rhs_counts tables. The product uses Python's compiled SQLite engine and does not require a CLI.

## Contract format

A complete small example:

    {
      "version":1,
      "width":1,
      "combine":"and",
      "fixtures":{
        "Main":{
          "left":[{"id":"a","key":[2]},{"id":"b","key":[null]}],
          "right":{"A":[[1],[null]],"B":[]}
        }
      },
      "steps":[
        {
          "old":{"set":"A","columns":[0],"form":"not_exists_eq","rhs_nonnull":[],"lhs_null":"as_is"},
          "choices":[
            {"set":"A","columns":[0],"form":"not_in","rhs_nonnull":[],"lhs_null":"as_is"},
            {"set":"A","columns":[0],"form":"not_exists_eq","rhs_nonnull":[],"lhs_null":"as_is"}
          ]
        }
      ],
      "views":[{"id":"retained","fixture":"Main","metric":"where","target":"old"}]
    }

- width 1..3, shared by all fixtures. Each fixture has an ordered left row list and two right arrays A and B. Keys are exactly width nullable signed 64-bit integers (null or integer, no floats/text/booleans). Left IDs are unique ASCII letter-led tokens (letters/digits/underscore/hyphen, ≤32) and are preserved even when key values repeat. Right duplicates and empty arrays are permitted. Each left array and each right array ≤60 rows. 1..6 fixtures, distinct ASCII IDs, casefold collisions and reserved recipe/trace/observations/query rejected.
- combine is fixed and/or, applied to the clause results with SQLite three-valued semantics. steps is 1..48 ordered objects containing old and 1..5 distinct permitted choices; choice zero is the candidate. The unit of edit is a whole clause, not generated SQL text.
- Each clause has set A/B, columns (nonempty sorted distinct zero-based projected columns), form, rhs_nonnull (sorted zero-based distinct columns, possibly empty) and lhs_null. The RHS filter requires non-NULL on every listed column, including unprojected columns if explicitly listed. Duplicates remain; rhs_counts observes eligible raw row counts.
- Forms in/not_in are scalar or row-value membership subqueries. exists_eq/not_exists_eq are EXISTS and NOT EXISTS with ordinary equality on all selected columns. exists_is/not_exists_is use SQLite's null-safe IS on those columns. All six implement positive/negative intent explicitly; unknown does not equal false.
- lhs_null as_is uses the native predicate; reject or accept applies the outer CASE guard to return 0 or 1 whenever any *projected* left key is NULL, regardless of set/negation. Otherwise, native predicate result. No arbitrary SQL, schema, type casts or identifiers accepted.
- Comparison: row equality is false if a corresponding pair of known values differs, unknown if no such mismatch but a NULL participates, true if all known values equal. IN is OR over equality comparisons (empty false), NOT IN is three-valued NOT. EXISTS equality accepts only true matches; IS equality treats two NULLs as equal. AND false dominates unknown; OR true dominates unknown.
- Views (1..60, IDs unique): result = ordered row-ID/final value list; clauses = ordered row-ID/per-clause value list; where = ordered IDs passing final WHERE; check = ordered IDs accepted by actual CHECK(v) of the **materialized final scalar value**; where_count, unknown_count; row (final scalar for a specified row ID in field row); clause (specified row ID and zero-based clause field); rhs_counts (eligible RHS row counts), rhs_count (one zero-based clause field). A result 0 differs from 1 and null. WHERE selects only 1. SQLite CHECK(v) accepts 1 and NULL, rejects 0; this is an observed scalar CHECK experiment, **not** a claim membership subqueries may directly appear inside a CHECK constraint.
- Targets old restore original, candidate guard current choices-0 and soft may change but count toward secondary objective. Unlisted observations are not hard-protected. At least one hard view required. Input/receipt cap 4 MB, duplicate JSON keys/nonfinite constants/unknown fields rejected. Max evaluation cap 15,000 (default 15,000), counts clause layouts rather than SQL statements.

## Proof and result

Exit 0 match/repair, exit 3 hold_infeasible or hold_cap (no selected clauses or export), exit 2 malformed/unsupported input, native/model mismatch, I/O or verification failure. Search starts with candidate counted as one eval, enumerates all layouts by increasing changed clause count, and finishes the first feasible depth. Cost is (# edited clauses, # declared observations changed relative to the candidate, lexicographic index tuple). A cap stopping in the same depth yields hold_cap even if a feasible alternative was seen. Old outcomes may themselves be NULL or rejected; the tool preserves the declared contract, not a general notion of desired truth.

Every candidate is computed by a pure model and independently executed in a fresh in-memory SQLite database using fixed schema, parameterized inserts, actual SQL expressions, actual WHERE query, and CHECK(v) probe for materialized 0/1/NULL values. Receipt has input canonical SHA-256, SQLite version, old/candidate/selected traces, targets, evaluation and nominal layout counts, edit witness, selected SQL, score and choice indices. check repeats the whole bounded search and compares the canonical receipt. Existing destination paths are refused; I/O failure may leave a partially written new directory, so require successful completion before using files.

## Reproduce and limits

    python -B tests/oracle.py
    python -B tests/matrix.py
    python -B tests/release.py

Verified SQLite 3.55.0 via Python stdlib. The independent oracle uses an alternate Boolean-possibility representation and complete Cartesian enumeration, with actual SQLite and independently executed generated SQL. All data are synthetic.

The product is only a bounded nullable INTEGER-key membership planner, not a general SQL migration analyzer, schema tool, performance optimizer, security verifier, financial system, real database connection or cross-database SQL equivalence proof. SQL typing/affinity differences (TEXT, REAL, BLOB), collation, expressions, arithmetic, general JOINs, duplicate-producing joins, anti-join left markers, direct subqueries in CHECK, other DB engines, indexes/query plans, concurrent data changes, transactions and unlisted rows/observations are out of scope. No real data should be copied into distributed synthetic examples. Review generated SQL and test your actual application separately. Demand not validated.
