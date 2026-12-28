<h1 align="center">Resonance Null Ø</h1>

<p align="center">
  <strong>Independent private R&amp;D lab</strong><br>
  AI agents · Numerical computing · Formal verification
</p>

<h3 align="center">Doubt us. Run the evidence.</h3>

<p align="center">
  <a href="https://resonance-null.github.io/evidence-gated-workflows/#failure-traces">Try the demo</a> ·
  <a href="https://github.com/resonance-null-backend/audits">Audits</a> ·
  <a href="https://github.com/resonance-null-backend/open-source-contributions">Contributions</a> ·
  <a href="https://resonance-null.github.io/">Lab</a> ·
  <a href="https://resonance-null.github.io/uk/">Українською</a>
</p>

## What can a passing test miss?

**[A SWAP gate that never swapped.](https://resonance-null.github.io/research/swap/)** Unitarity and two successive swaps both check out. Try one swap on `|01⟩`, then follow the Lean proof. [Four quantum software notes](https://resonance-null.github.io/research/) · [Run the audit](https://github.com/resonance-null-backend/quantum-audit/blob/main/reproduce/README.md)

**A vanishing gradient.** In NVIDIA Warp, multiplying both inputs to `atan2` by 256 left the angle unchanged. The gradient with respect to the original point went from `[-0.5, 0.5]` to `[0, 0]`. [Reproduce it on CPU or CUDA →](https://github.com/NVIDIA/warp/pull/2245)

**[Two formulas that disagree at exactly one point.](https://github.com/resonance-null/universe-level-tests/blob/main/Example.lean)** For two-variable universe level expressions with at most two nested successors, we proved in Lean 4 that eight well-chosen inputs suffice to test equality everywhere. Every set of seven misses a pair. [Read the proof →](https://github.com/resonance-null/universe-level-tests/blob/main/Minimum.lean)

<details>
<summary><strong>Run the seven-point challenge</strong> · Python 3.10+, standard library only</summary>

From the root of [universe-level-tests](https://github.com/resonance-null/universe-level-tests), run

```sh
python3 -I -S -B challenge.py 0,0 1,0 0,1 4,0 0,4 4,1 1,4
```

The two expressions agree on all seven inputs. At `(1, 1)` one returns `1` and the other returns `2`. Add `1,1` to the command to complete the suite, or try seven points of your own.

</details>

## Inside the lab

- **[AI agent workflows](https://github.com/resonance-null/evidence-gated-workflows)** · Remove a required record and watch an agent switch from `draft` to `hold`. Seven runnable examples cover evidence, retries and handoffs.
- **[Engineering audits](https://github.com/resonance-null-backend/sales-review)** · Both documents total €21. Why does one line end up at −€9? Replay the synthetic order or inspect the [Lean proofs and SAT checks](https://github.com/resonance-null-backend/sales-review/blob/main/proof/README.md).
- **[AI Ontology](https://github.com/resonance-null/ai-ontology)** · How can a reviewer tell why an agent changed its mind? Explore the experiments behind the book. [English and Ukrainian editions](https://github.com/resonance-null/editions)

## Code merged upstream

- [NVIDIA Warp #2245](https://github.com/NVIDIA/warp/pull/2245) · Use wider intermediate values for `float16` gradients in `atan2`.
- [ONNX IR #533](https://github.com/onnx/ir-py/pull/533) · Keep independent Dropout samples separate during graph optimization.
- [JAX ml_dtypes #429](https://github.com/jax-ml/ml_dtypes/pull/429) · Restore NumPy's ordering of complex values containing NaN.

[**From code review to a stronger test**](https://github.com/cornellius-gp/gpytorch/pull/2836#issuecomment-7998583885) · How a single `.detach()` in GPyTorch could leave every forward value unchanged.

---

We use AI agents to investigate, implement and test changes. [Contact the lab](mailto:resonancenull@proton.me)
