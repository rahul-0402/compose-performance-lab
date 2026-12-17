# Roadmap

## Milestone 1 — Baseline
- [ ] Feed app: image-heavy LazyColumn, detail screen, shared element transition
- [ ] `:benchmark` module: cold/warm startup, scroll jank (FrameTimingMetric)
- [ ] CI job that runs benchmarks on a managed device and stores results

## Milestone 2 — Experiments (each with before/after numbers in `results/`)
- [ ] Baseline profile + startup profile
- [ ] Compose stability: fix unstable params found in compiler reports
- [ ] `derivedStateOf` / deferred reads for scroll-driven UI
- [ ] Lazy list keys and `contentType`
- [ ] Image loading: sizing, placeholders, memory cache tuning
- [ ] App startup: lazy initialization, App Startup library, removing main-thread work

## Milestone 3 — Write-up
- [ ] README results table with every experiment and its measured impact
- [ ] Short write-up per experiment: hypothesis, change, result, whether it was worth it
- [ ] v1.0.0 release
