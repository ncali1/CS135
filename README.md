# CS 135 - Discrete Structures (Racket / EOPL)

Labs on recursion, lists, logic, sets, relations, Euler's method, the Chinese Remainder Theorem, RSA and topological sort, written in `#lang eopl`.

## How to run

Requires Racket with the `eopl` language (included in the standard Racket distribution).

```bash
racket lab_crt.rkt
```

Each lab lists example calls with expected results in its comments.

## Projects

| Project | Changes | Checked |
|---|---|---|
| lab_crt.rkt | 3 fixes | All 23 examples in the lab pass. |
| lab_relations_2.rkt | 2 fixes | All 17 examples pass (compared as sets, as the lab specifies), plus a test for the transitive case above. |
| lab_lists.rkt | 1 fix | - |
| lab_recursion_intro.rkt | 3 fixes | - |
| Other labs | 1 fix | Every example in their comments was run: euler 50/50, sets 49/49, RSA 10/10, topological sort 19/19, truth tables checked by hand; relations_1 differs only in element order, which that lab says is fine. |

## Changes in detail

The original code and structure were kept; each item below says what was wrong and what was done.

### lab_crt.rkt - Chinese Remainder Theorem

GCD, modular inverses and a CRT solver.

- The final `CRT` function was left inside a string (with a typo, `CRT-exits?`), so it was never defined; implemented it.
- `euclid-gcd` returned 0 whenever its first argument was 0 (gcd(0, 5) is 5).
- `mul-inv` took the second element of `euclid-gcd`'s result, which is a number, and crashed; it now uses `pulverize`, which returns the coefficients.

*Checked:* All 23 examples in the lab pass.

### lab_relations_2.rkt - composition, powers, transitive closure

Relation composition and closure.

- `transitive?` required R o R to *equal* R; a relation is transitive when R o R is a *subset* of R (e.g. ((1 2) (2 3) (1 3)) was wrongly rejected).
- `compose` compared vertices with `eq?`; changed to `equal?`.

*Checked:* All 17 examples pass (compared as sets, as the lab specifies), plus a test for the transitive case above.

### lab_lists.rkt - lists and nested lists

List access with car/cdr.

- `last-name` returned the list `("Bhatt")` instead of the string `"Bhatt"`.

### lab_recursion_intro.rkt - recursion

nth, sum, product, map, filter.

- Removed the duplicate copy `lab_recursion_intro (1).rkt` (identical file).
- `nth` compared numbers with `eq?`; changed to `=`.
- Note: one of the lab's own examples is wrong: (sum '(75050 344 0 -70 125 -9999999 6 0)) is -9924544, which is what the code returns, not 10075454.

### Other labs

`lab_euler.rkt`, `lab_sets.rkt`, `lab_rsa.rkt`, `lab_topological-sort.rkt`, `lab_truth_table-1.rkt`, `lab_relations_1.rkt`.

- No changes needed.

*Checked:* Every example in their comments was run: euler 50/50, sets 49/49, RSA 10/10, topological sort 19/19, truth tables checked by hand; relations_1 differs only in element order, which that lab says is fine.
