## The gap: a missing _forward_ layer

<div class="two-col">
<div>

The community already has excellent, mature components:

- **LALSuite**, **PyCBC** — waveforms
- **bilby** — inference
- **gwpopulation** — population _inference_
- **GWpy** — data handling

gwmock does **not** compete with these — it **composes** them.

</div>
<div>

### What was missing

A thin, reproducible **forward** layer for MDC generation that:

- keeps population / signal / noise **independently swappable**
- exposes **one configuration surface**
- exploits modern **accelerators** at catalogue scale
- without locking you into one waveform implementation

<div class="takeaway">gwmock fills that gap.</div>

</div>
</div>

Notes: Position in the ecosystem — this is the statement-of-need. Emphasise we
reuse the mature physics codes as backends; the value we add is the uniform
interface, the single config surface, and the accelerated path. "Forward" =
generate data from parameters, as opposed to inference which goes the other way.
