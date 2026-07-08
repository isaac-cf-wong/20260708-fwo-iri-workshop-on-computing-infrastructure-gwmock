## Why: the ET era breaks today's workflow

<div class="two-col">
<div>

- The Einstein Telescope will observe **$\mathcal{O}(10^5)$ compact-binary
  coalescences per year**
- Mock data challenges must scale from a **handful of injections → full
  catalogues**, span a **network** of detectors, and be **regenerated** whenever
  priors, waveforms, or detector configs change
- Today this is stitched from general-purpose libraries with **bespoke scripts**
  — hard to reproduce, slow to iterate

</div>
<div>

<p class="metric"><strong>10⁵</strong><br/><span class="muted">CBCs / year to simulate</span></p>

<p class="metric"><strong>N×</strong><br/><span class="muted">detectors per network</span></p>

<div class="takeaway">Catalogue-scale, network-wide, reproducible simulation is now a routine requirement — not a one-off.</div>

</div>
</div>

Notes: Set up the problem. Current pipelines were designed for a handful of
events per analysis. ET flips that: simulation is continuous, catalogue-scale,
and must be reproducible because you regenerate constantly. Bespoke scripts
don't survive that. This is fundamentally a computing-infrastructure problem —
which is why it belongs at this workshop.
