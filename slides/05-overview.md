## gwmock: one config → complete MDC

<div class="two-col">
<div>

A small **family of packages**, one **YAML** config, standard **GWF / HDF5**
frames out:

- **`gwmock-pop`** — samples source populations from configurable priors
- **`gwmock-signal`** — source parameters → multi-detector strain (incl. a
  **GPU-batched** path)
- **`gwmock-noise`** — colored, correlated noise + lines + glitches
- **`gwmock`** — orchestrates the three into complete datasets
- **`gwmock-benchmark`** — shared reproducibility infrastructure

</div>
<div>

```yaml
globals: # rate, duration, seed, paths
orchestration:
    population: # the event catalogue
    signal: # detectors, waveform / SGWB
    noise: # the noise model
```

<div class="takeaway">One YAML in → hashed, frame-format MDC + provenance sidecar out.</div>

</div>
</div>

Notes: The whole mental model on one slide. Emphasise: single config surface,
standard output frames the rest of the ecosystem already reads, and each stage
is a separately installable/usable package. The orchestrator wires them; any
stage can be omitted (noise-only, signal-only). benchmark keeps the tooling out
of the science packages — more on that later.
