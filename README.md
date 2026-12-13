# Erdős Problem #137 (variant): k primes that divide m+1, …, m+n exactly once

Lean-checked proof of the formal-conjectures variant `Erdos137.erdos_137.variants.multiple_powerful_factors`, for every k, with no hypothesis, 12 Dec 2026. The input for large m is OpenAI's: openai/math (commit `0a7d702`, family 383, `lean/OAI/NumberTheory/Vojta/Unbounded/LinearForms/`) proves `OAI.NumberTheory.Vojta.Unbounded.LinearForms.jointRadicalBound`. The input for small m is the Chebyshev estimate θ(x) ~ x, adapted from PrimeNumberTheoremAnd (commit `127b50e`).

**Statement.** Fix k. For all sufficiently large n and all positive integers m, there are k distinct primes p with p ∣ N and p² ∤ N, where N = (m+1)(m+2)⋯(m+n). `Challenge.lean` copies the statement verbatim from formal-conjectures (commit `80b5e12`, `ErdosProblems/137.lean`), without its attributes. The main problem `erdos_137` and the variant `perfect_power` are not covered.

**Proof** (`Solution.lean`, `Transfer137.transfer`).
1. m ≤ 256 n, `Erdos137.smallLinear` (`SmallLinear.lean`): the primes p in the window with 2p > m + n divide N exactly once. `chebyshev_asymptotic` (`Pnt137.lean`) gives at least k of them.
2. 256 n < m ≤ n², `Erdos137.middle` (`Transfer137.lean`): a count with binomial coefficients.
3. m > n², `Erdos137.large` and `Erdos137.sparse` (`Transfer137.lean`): at least n/4 terms have a prime factor that divides no other term, and at most D terms have a square factor p² with p large. The second count is `Erdos145.sparse_large_squares` (`Moments.lean`), from the joint radical bound. `Erdos137.pick` takes a prime that divides N exactly once from each remaining term.
4. `Erdos137.transfer` combines the three ranges.

**Axioms.** `Erdos137.erdos_137.variants.multiple_powerful_factors` depends on propext, Classical.choice and Quot.sound.

**Credit.** Erdős [Er82c] stated the conjecture. The joint radical bound is OpenAI's openai/math result. `AuxPNT.lean` and `Pnt137.lean` adapt `WeakPNT` and `chebyshev_asymptotic` from PrimeNumberTheoremAnd (Kontorovich, Tao and contributors). The Lean here connects them to the formal-conjectures statement.

**Build.** Lean v4.35.0-rc2, Mathlib `065356127b1d`: `lake exe cache get && lake build`. The 646 files under `OAI/` are the import closure of the six `OAI` modules that `Moments.lean` imports, from openai/math. `OAI/PATCHES.md` lists four proof-only changes for Mathlib renames; `OAI/SHA256SUMS` lists the SHA-256 of each of the 646 files as shipped.

**License.** Apache-2.0. The files under `OAI/` are from openai/math, Apache-2.0 (`OAI/LICENSE`). `AuxPNT.lean` and `Pnt137.lean` adapt PrimeNumberTheoremAnd, Apache-2.0. The statement in `Challenge.lean` is from formal-conjectures, Apache-2.0.

AI systems (Codex, OpenAI; Claude, Anthropic) wrote the Lean argument in a research process run by CRX. No human mathematician has yet checked the proofs. Max Guillabert (CRX), 12 December 2026.
