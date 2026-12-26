### Chris Hunt (`CoderofTheWest`)

Author by trade, independent researcher by rabbit hole.

I wrote *The Code of the West: A Frontier Guide to Modern Living* (Andrews McMeel, 2026) — a practical epistemology on sorting what is real from what you'd prefer to believe when nobody hands you a clean map — and run the project's editorial essay feed at [@thecodeofthewest](https://www.instagram.com/thecodeofthewest) (350k+ readers). Trying to test whether those same epistemic habits could keep language models from bluffing led into verification-first AI harnesses, on-device Apple Silicon MLX quantization, and machine-checked Lean 4 proofs. Full backstory: [I Never Meant to Build a Local Model](https://research.cotw-comp.com/posts/i-never-meant-to-build-a-local-model/).

Every mathematical proof below is checked in the Lean 4 kernel on standard axioms only (`propext`, `Classical.choice`, `Quot.sound`), with zero `sorry` and zero `native_decide`.

---

#### Formal Mathematics — Erdős Problem #699 (`Lean 4.36.0`)
- **[`erdos-699-i3-runge`](https://github.com/CoderofTheWest/erdos-699-i3-runge)** — Unconditional $i = 3$ Runge elimination bounds ($n < 33 j^{11/9}$ and $n < 10 j^{5/4}$), pure stock Mathlib.
- **[`erdos-699-triangle-closure`](https://github.com/CoderofTheWest/erdos-699-triangle-closure)** — Closure of Erdős #699 for $i = 29$ and all $i \ge 35$ via Master Triangle-Binomial Divisibility and Three-Way Legendre Cancellation (pure-Mathlib for $i \le 1799$; full infinite tail parametric on 4 explicit RS62/Dusart prime bounds).
- **[`erdos-699-subquadratic`](https://github.com/CoderofTheWest/erdos-699-subquadratic)** — Unconditional global sub-quadratic bound $n^{15} < 125^{15} j^{29}$ across all $1 \le i < j \le \lfloor n/2 \rfloor$.

#### Quantum Simulation — Stabilizer Rank (`Lean 4.29.1`)
- **[`vplus-tetrahedral-stabilizer-rank`](https://github.com/CoderofTheWest/vplus-tetrahedral-stabilizer-rank)** — Parity-even qutrit / $|H_3\rangle$ stabilizer rank $< 0.3993$, pure-product verification of Tang et al. Prop. 6, and ternary pair-code obstruction ([Zenodo](https://doi.org/10.5281/zenodo.25641975) · [`unitaryfoundation/stabrank#251`](https://github.com/unitaryfoundation/stabrank/pull/251)).
- **[`norrell-r2-poisson-recursion`](https://github.com/CoderofTheWest/norrell-r2-poisson-recursion)** — Explicit product stabilizer-rank family for the qutrit Norrell state ($\gamma_N < 0.401549$, merged in [`unitaryfoundation/stabrank#228`](https://github.com/unitaryfoundation/stabrank/pull/228)).

#### Complexity Theory, Verification Harnesses & Local MLX
- **[`multi-oracle-sqrt-space`](https://github.com/CoderofTheWest/multi-oracle-sqrt-space)** — 81 Lean 4 theorems on multi-oracle-tape relativization and algebrization thresholds for $\sqrt{t}$-space simulation ([Zenodo](https://doi.org/10.5281/zenodo.25016335)).
- **[`earned-reward-referee`](https://github.com/CoderofTheWest/earned-reward-referee)** — Lightweight, model-agnostic adversarial referee ("Dust Killer") protocol for keeping AI-assisted math and proof-engine loops grounded.
- **[Qwen4-35B-A3B on 24 GB Apple Silicon](https://research.cotw-comp.com/posts/qwen4-35b-a3b-mlx-24gb/)** — Mixed-precision GPTQ + adaptive speculative MLX build of a 56.8B MoE running offline on a 24 GB MacBook Pro ([Hugging Face](https://huggingface.co/lazzyfair/Qwen4-35B-A3B-COTW-MLX-24GB)).

---

[Research Lab](https://research.cotw-comp.com) · [Code of the West](https://thecodeofthewest.us) · [@thecodeofthewest](https://www.instagram.com/thecodeofthewest) · `mrchrishunt@gmail.com`
