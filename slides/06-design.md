## Design: contracts, not import chains

<p class="large-claim">Each layer is a published <em>contract</em> — not an import dependency.</p>

<div class="two-col">
<div>

- `gwmock` binds stages through adapters satisfying protocols:
  **`GWPopSimulator`**, **`GWSimulator`**, a noise protocol
- backends resolved from **built-in aliases**, **entry points**, or
  **`module:Class`** strings
- third-party population / signal / noise backends plug in through the **public
  protocols**

</div>
<div>

<div class="highlight-box">

**Trade-off:** runtime protocol checking over static typing — admits duck-typed
third-party backends, at the cost of deferring some errors to load time.

</div>

<div class="takeaway">Swap any engine without touching the others.</div>

</div>
</div>

Notes: This is the architectural heart and why "modular" is in the title.
Because each boundary is a protocol, not a hard import, you can bring your own
population model or waveform backend and gwmock will orchestrate it. This is the
extensible computing-infrastructure story: it's a framework, not a monolith.
Mention the honest trade-off — we chose flexibility over compile-time
guarantees.
