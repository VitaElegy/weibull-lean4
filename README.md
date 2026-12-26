# Weibull ordering in Lean 4

[Download the proof archive](https://raw.githubusercontent.com/VitaElegy/weibull-lean4/bb96fabf4f60c6889766b8eb4a1dc683e9a06ad1/Weibull-Lean4-strict-candidate.zip) · [View the pinned file](https://github.com/VitaElegy/weibull-lean4/blob/bb96fabf4f60c6889766b8eb4a1dc683e9a06ad1/Weibull-Lean4-strict-candidate.zip) · [SHA-256 checksum](SHA256SUMS)

For the Bellman recursion in `Stopping.lean`, sorting values in nonincreasing order is optimal for every finite list of real values and every real terminal value exactly when the positive Weibull shape $k$ satisfies $k \le k_0$. Ties are allowed. The unique positive threshold satisfies

$$
\Gamma(1 + 1/k_0)^{k_0} = \log 2,
\qquad 3.439540618 < k_0 < 3.439540620.
$$

## Find the main results

The [pinned archive](https://github.com/VitaElegy/weibull-lean4/blob/bb96fabf4f60c6889766b8eb4a1dc683e9a06ad1/Weibull-Lean4-strict-candidate.zip) contains 1,248 Lean modules. The paths below are relative to its extracted root.

| Question | File | Declaration |
| --- | --- | --- |
| Where is the Bellman recursion defined? | `Stopping.lean` | `Bellman`, `Evaluate` |
| Why is the crossing unique? | `RootUnique.lean` | `unique_gamma_crossing` |
| How does the pair inequality extend to all permutations? | `Stopping.lean` | `pair_iff_global` |
| Where is the critical certificate assembled? | `FullNamedCertificate.lean` | `node_root` |
| Where is the sharp threshold proved? | `FullNamedCertificate.lean` | `exact_classification`, `exact_global_classification` |

The certificate combines 8,995 base entries, 33,869 derived bounds and 15,045 leaves across 110 shards. The final geometric argument requires the critical equality `RootBracket.M k = 1` as well as the shape bounds.

## Verify the archive

Use the file named `Weibull-Lean4-strict-candidate.zip` from [commit `bb96fabf4f60`](https://github.com/VitaElegy/weibull-lean4/commit/bb96fabf4f60c6889766b8eb4a1dc683e9a06ad1). GitHub's automatically generated repository ZIP has a different checksum.

```text
fb12473f678579e5be3a89bb9dea8438fa0b4267fadbb8fd5246fed854f08d3d  Weibull-Lean4-strict-candidate.zip
```

From the directory containing the archive and [SHA256SUMS](SHA256SUMS), extract into a new directory and verify the individual files.

```sh
shasum -a 256 -c SHA256SUMS || exit 1
unzip -q Weibull-Lean4-strict-candidate.zip -d weibull-proof || exit 1
cd weibull-proof || exit 1
shasum -a 256 -c SHA256SUMS.txt || exit 1
```

## Reproduce the strict build

Use Python 3, Lean 4.19.0 and the matching Lake executable. Prepare a separate [mathlib4 checkout](https://github.com/leanprover-community/mathlib4/tree/c44e0c8ee63ca166450922a373c7409c5d26b00b) with its locked dependencies and matching compiled cache. Adjust `MATHLIB` to point to that checkout. The planning command should list 1,248 local modules and 11 roots.

```sh
MATHLIB=../mathlib4
test "$(git -C "$MATHLIB" rev-parse HEAD)" = c44e0c8ee63ca166450922a373c7409c5d26b00b || exit 1
cmp lean-toolchain "$MATHLIB/lean-toolchain" || exit 1
cmp dependencies/mathlib4/lake-manifest.json "$MATHLIB/lake-manifest.json" || exit 1
lean --version
lake --version
python3 -I -B -S reproduce.py --mathlib "$MATHLIB" --mode strict --jobs 1 --plan-only
```

For a fresh project build, use an absent or empty `.reproduce-strict` directory. In the same shell, run

```sh
python3 -I -B -S reproduce.py --mathlib "$MATHLIB" --mode strict --jobs 1
```

Inspect `.reproduce-strict/verification.json` for the source hashes and 30 distinct audited declarations. The strict axiom allowlist consists of `propext`, `Classical.choice` and `Quot.sound`. The log `.reproduce-strict/AuditFinalStrict.log` prints the types and axiom dependencies of ten representative results.

The optional command `python3 -I -B -S check-hybrid-rational.py` checks arithmetic and coverage in the JSON data. Lean checks the supplied proof sources directly. This distribution includes strict mode only and omits the search and generation scripts. See the README inside the archive for the full reproduction notes and the scope of the upstream mathlib license.
