## Reproducibility as infrastructure

<div class="two-col">
<div>

Every run is **defensible**, not just generated:

- a **metadata sidecar** per run — versions, seeds, file hashes → **bit-for-bit
  replay**
- the GPU-batched path is held to the **LALSuite reference** by an **automated
  consistency suite**
- **`gwmock-benchmark`** records consistency + performance across **backends,
  hardware, and versions**, republished as a **versioned static Data API**

</div>
<div>

<div class="highlight-box">

Rather than freezing numbers into a paper, results stay **independently
verifiable and reproducible over time** — a public platform, not a claim.

</div>

<div class="takeaway">Anchor what you generate: accelerated ≠ unverified.</div>

</div>
</div>

Notes: This is the slide for THIS workshop's theme. The message: acceleration is
only useful if it's trustworthy, so trust is built into the infrastructure.
Provenance sidecar → replay. Consistency suite → the fast path is quantitatively
pinned to LALSuite. benchmark → the numbers are published and versioned, not
buried in a PDF that goes stale. Contributors submit tiny metrics-only JSON
records with full hardware/version provenance; a docs pipeline regenerates
figures. This is what "reproducible computing infrastructure" actually means.
