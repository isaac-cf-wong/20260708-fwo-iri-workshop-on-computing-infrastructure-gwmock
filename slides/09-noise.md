## gwmock-noise — realistic detector noise

<div class="two-col">
<div>

Synthesises the environment signals live in:

- **PSD/CSD-driven** colored & **correlated** Gaussian noise
- spectral **lines** and transient **glitches** — incl. GAN-generated _blip_
  glitches via `gengli`
- ships **Einstein Telescope** noise-curve presets
- a **streaming** interface that continues noise _statefully_ across segment
  boundaries

</div>
<div>

<div class="highlight-box">

**Trade-off:** stateful streaming complicates naive parallelisation — but it's
what lets **long, contiguous MDC runs** avoid discontinuities at chunk edges.

</div>

<div class="takeaway">Correlated, ET-realistic noise — continuous across arbitrarily long runs.</div>

</div>
</div>

Notes: For a network like ET's triangle, correlated noise between detectors
matters — gwmock-noise does CSD-driven correlation, not just independent colored
noise per detector. Glitches include GAN blips. The streaming design is a
computing-infra choice: statefulness across segment boundaries is what keeps a
week-long contiguous dataset seamless, at the cost of trickier parallelism.
