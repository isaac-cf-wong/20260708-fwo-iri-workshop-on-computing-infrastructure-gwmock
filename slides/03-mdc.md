## What is a mock data challenge?

<p class="large-claim">Synthetic detector data containing a <em>known</em> population of injected signals — used to validate detection and inference pipelines before they touch real observations.</p>

<div class="three-col">
<div>

### ① Population

Which astrophysical sources exist, and with what parameters.

</div>
<div>

### ② Signal

The detector-frame strain those sources produce, across the network.

</div>
<div>

### ③ Noise

The instrumental noise the signals are embedded in.

</div>
</div>

<div class="takeaway">Three ingredients, usually three separate tools — assembled reproducibly across a detector network.</div>

Notes: Define the MDC for the mixed audience. The key structural point: an MDC
is always these three ingredients. Historically each lives in a different tool
with a different interface, and gluing them is where reproducibility dies.
gwmock's thesis is that these should be independently swappable stages behind
one config.
