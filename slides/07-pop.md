## gwmock-pop — the forward populations engine

<div class="two-col">
<div>

The **forward counterpart** to `gwpopulation`: where it _infers_
hyper-parameters, `gwmock-pop` _draws_ synthetic catalogues from configurable
priors.

- a **`GraphSimulator`** compiles a declarative parameter graph → a
  topologically ordered sampling pipeline, executed with **JAX**
- ready-made **CBC** simulators (BBH / BNS / NSBH), mixtures, Poisson-rate
  composition
- catalogue loaders fetch + cache remote datasets (HTTP, S3, Zenodo)
- presets reflecting recent observed populations (**GWTC-3**)

</div>
<div>

<div class="highlight-box">

**Declarative graph over free-form Python:** costs some expressiveness, but buys
**validation without execution**, serialisable **provenance**, and
reproducibility.

</div>

<div class="takeaway">Arbitrary parameter-dependency structures, declared in YAML/TOML.</div>

</div>
</div>

Notes: Populations are where reproducibility usually breaks — free-form sampling
scripts. The graph is the key idea: you declare dependencies, gwmock
topologically sorts and samples them. Because it's declarative, you can validate
and serialise it as provenance without running it. JAX under the hood for speed.
