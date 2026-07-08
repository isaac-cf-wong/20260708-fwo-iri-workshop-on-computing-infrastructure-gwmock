## gwmock-signal — one interface, a batched path

<div class="two-col">
<div>

Does **not** reimplement waveform physics — wraps existing generators behind one
stable boundary:

`GWSimulator.simulate(...) -> DetectorStrainStack`

- backends: **LALSuite** (default / reference), **PyCBC**, **ripple**
- **CPU oracle** — full waveform coverage, the correctness reference
- **GPU-batched path** — many events on a shared frequency grid via
  **`jax.vmap`**, projected with a JAX-native antenna response

</div>
<div>

<div class="highlight-box">

**Trade-off:** serial full-coverage CPU oracle **vs** a GPU-batched path
covering fewer models — the batched path is what makes catalogue-scale
generation tractable.

</div>

<div class="takeaway">Same call, laptop CPU or GPU — validated against LALSuite.</div>

</div>
</div>

Notes: Directly relevant to computing infrastructure. The uniform interface
means users aren't locked into one waveform code. The GPU-batched path is the
scaling lever for ET: instead of generating 10^5 events one at a time, vmap them
on a shared grid on-device. The CPU LALSuite backend stays the oracle — the
batched path is held to it quantitatively (next slide).
