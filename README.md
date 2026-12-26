# CounterSignReceipt

[配布ZIPをダウンロード](./CounterSignReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline migration planner for signed Python Counter operations, ordering and alias effects.** Python 3.10+ standard library · MIT · no network, paid service, package installation or real inventory data.

日本語（配布ZIP内: `README.ja.md`） · Verification and sources（配布ZIP内: `VALIDATION.md`）

## Why

In Python, Counter.update and Counter.subtract preserve signed counts and explicit zero entries. The multiset arithmetic +, -, | and & (and their in-place forms) drop nonpositive results. Missing key lookup returns zero, yet an explicit zero key is still present, affects iteration order and may appear in most_common. Counter equality treats missing and zero as equal. Also, rebinding a variable with a binary operation differs from mutating a shared object: another register referring to that object may keep its previous values or observe the mutation.

The planner models a restricted sequence of operations on three named registers A/B/C that may refer to the same Counter. It receives old policies, allowed candidate choices, synthetic fixtures and explicitly declared targets, finds a minimum changed-step layout and verifies each evaluated sequence against actual stdlib Counter. It reports exact ordered items, signed totals, bounded elements-prefix, most_common, key probes, rich comparisons and alias groups at every stage.

## Quick start

From the extracted folder with fresh outputs:

    python -B counter_sign.py plan examples/01-subtract-retains-zero-negative-vs-binary.json --out receipt.json --export reviewed
    python -B counter_sign.py check examples/01-subtract-retains-zero-negative-vs-binary.json receipt.json
    python -B reviewed/replay.py reviewed/recipe.json

Example 01: A and C share one Counter with x=2, y=-1, z=0; B has x=2, y=1, w=3. Old A.subtract(B) leaves x=0, y=-2, z=0, w=-3 in the shared object. Candidate A=A-B produces a new empty positive-only Counter and C still sees the original object. Restoring one permitted operation preserves signed counts, explicit keys and alias partition. Example 13 preserves a zero entry whose lookup equals a missing entry. Example 28 chooses an in-place signed update over a binary rebind when both meet the hard value and only the former preserves soft alias grouping.

Export includes recipe.json, standalone replay.py, trace.json and observations.json. No actual application counters or files are modified. Adapt selected operation choices only after review.

## Contract

Small complete example:

    {
      "version":1,
      "steps":[
        {
          "old":{"op":"subtract","dst":"A","src":"B"},
          "choices":[
            {"op":"sub","dst":"A","src":"B"},
            {"op":"subtract","dst":"A","src":"B"}
          ]
        }
      ],
      "fixtures":{
        "Main":{
          "objects":{"One":[["x",2]],"Two":[["x",2]]},
          "bindings":{"A":"One","B":"Two","C":"One"},
          "batches":[{"mapping":[],"items":[],"key":"x","value":0}],
          "probe_keys":["x"]
        }
      },
      "views":[{"id":"items","fixture":"Main","stage":1,"metric":"items","register":"A","target":"old"}]
    }

- Fixtures 1–6. objects has 1–3 named initial Counter mappings, each an ordered array of distinct [key,count] pairs; bindings maps exactly A,B,C to defined object IDs (every object referenced). Thus A/C can alias from stage 0. Keys are letter-led ASCII letters/digits/underscore/hyphen ≤16 characters; inputs integer -64..64, no booleans/floats. Objects and batch mappings have ≤24 distinct keys. Total fixture key universe (objects, batches, probes) ≤24. Probe keys ordered unique, ≤24.
- Each fixture supplies one batch per step with mapping (ordered pairs), items (ordered key iterable, ≤32 occurrences, duplicates allowed), key and value (assign/drop scalar). Any unused fields remain valid explicit inputs. One batch per step allows source alternatives without generating new data.
- Steps 1–48, each old operation and 1–5 distinct allowed choices; choice zero candidate. Each operation contains op, dst register A/B/C, src. Binary/source ops update, subtract, add, sub, union, intersection, iadd, isub, iunion, iintersection may read another register (including itself), batch_map or batch_items. For update/subtract batch_map is a mapping of signed counts, batch_items is an iterable of occurrences. For multiset arithmetic external operand is converted to a Counter first (not dict union). Register operands are actual Counter objects, including aliases.
- update/subtract modify destination object and retain nonpositive entries. add/sub/union/intersection use +,-,|,&, keeping positive counts only and rebind dst to new Counter; i-prefixed operations are actual in-place arithmetic and preserve object references, while pruning the same nonpositive counts. Unary pos/neg rebind dst to actual +C/-C (positive part or magnitudes of negative part); assign writes batch.key=value (including explicit zero), drop deletes key if present. These use src "none". copy rebinds dst to independent shallow Counter copy of source; alias rebinds dst to the same source object, both require register source. Counts are integers, so shallow-copy values are immutable. No external alias is modeled.
- Views (1..60 unique IDs) locate fixture and stage 0..N; stage 0 is initial. state = register snapshots, alias_groups = partition of A/B/C by actual object identity (including singleton groups), comparisons = all nine ordered register pair Counter eq/le/lt values. Register metrics items (ordered key/count pairs), keys, total (signed sum), positive_total (total of +C = positive element mass), most_common (full ordered list including nonpositive; ties first encountered), elements_prefix (actual first 32 keys yielded by elements(), zero/negatives skipped), probes (explicit key→count/present), read or present (additional key from fixture probe_keys). Pair metrics equal, subset, strict_subset are Counter ==, <=, < with left/right register fields, treating missing as count zero; they are not ordinary set membership comparisons. Alias groups describe sharing of the three registers, not object identity of a singleton over time or external references.
- Targets old restore original observation; candidate protects choice-zero result; soft may vary and contributes to second cost. Unlisted observations are unprotected. At least one hard view. Unique JSON keys; 6 MB input/receipt, max layout evaluations 15,000; no arbitrary code, callbacks, typed object, user data or malformed values. The bounded 32-element preview prevents enormous elements allocation; full ordered items and positive_total are available to guard the implicit sequence. Count magnitude is checked before consuming any elements; inputs and ≤48 steps keep integer growth bounded in the verified 64-bit runtime.

## Proof and output

Candidate counts as one evaluation. Search visits complete permitted choices by increasing number of changed steps. At first feasible depth completes that depth, then minimizes number of declared observations changed from candidate and lexicographic choice-index vector in step order. If cap interrupts that depth, even if a satisfying alternative was seen, it returns hold_cap without certified result.

Every candidate trace is produced by an independent pure ordered-dictionary/alias model and real Counter methods/operators/comparisons/elements/most_common. Exact mismatch means no certified result. Receipt includes canonical contract SHA-256, Python runtime, all old/current/selected policies and traces, hard targets, native profile and stage count, nominal/evaluated layout count, changes, score and chosen indices. check reruns the entire bounded proof and compares canonical receipt.

Exit 0 match/repair; exit 3 hold_infeasible/hold_cap without selected steps/export; exit 2 malformed/unsupported input, native disagreement, I/O or check failure. Existing output paths refused. An I/O error may leave a new directory incomplete; require successful completion and verified receipt.

## Reproduce and limits

    python -B tests/oracle.py
    python -B tests/matrix.py
    python -B tests/release.py

Verified CPython 3.12.16 (64-bit Linux). Independent oracle uses explicit ordered pair-list cells, alias references, distinct lookup/replace logic and Cartesian enumeration; dense matrix includes signed counts, update versus pruning and self-operand aliases. All program traces cross-check actual Counter. Standalone replay reruns real native methods on fresh synthetic inputs.

This is a bounded signed-count behavioral planner, not a general multiset library, financial/inventory advice, real ledger, transaction/parallel update system, security verifier, application migration guarantee or performance optimizer. Only three local bindings, bounded integer counts, simple ASCII keys, selected operations and explicit fixtures are modeled. Non-integer/custom key equality, concurrent mutation, custom dict methods, subclasses, arbitrary operations, external aliases, dynamic object IDs, full expansion of enormous elements streams and unobserved consumers are excluded. Review real semantics and data separately. No demand claim.
