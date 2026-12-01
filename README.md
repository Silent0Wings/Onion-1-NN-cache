<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner_dark.webp">
  <img src="assets/banner_light.jpg" alt="Onion Cache: bounded-trust 1-NN cache with verified validity zones and explicit fallback">
</picture>

# Onion caching

<img src="assets/icon.png" width="96" align="right" alt="Onion cache icon">

A view-space hysteresis cache for per-frame inference in real-time graphics, on GPU and CPU. It keeps the earlier
answers of one or several models (which mesh parts are visible, where a splat renderer can stop) with the camera view
that produced them and a measured zone of confidence around it. Inside a zone the stored answers are reused and no
inference runs; outside every zone the models run once and their answers are written back as one new entry.

**Paper:** [paper/onion_cache.pdf](paper/onion_cache.pdf), the solution, its implementation, its variants and the
experiments behind them.

<p align="center"><img src="doc/repport/diagrams/onion_shells_dashboard.png" width="720" alt="Stored views on three onion shells around the bunny mesh, coloured by how far each answer stays valid, with one map per shell stacked inner to outer"></p>

## Layout

```
paper/onion_cache.pdf        the paper
doc/repport/diagrams/        figures: onion_*.png for the cache, <case>.png for each experiment
playground/                  the experiment folders and their reports (playground/_output/)
winning_ideas/               frozen copies of the experiments that passed, with their reports
assets/                      icon, banners and the paper banner
```

A record to read, not a project that builds: the code calls an engine in the NOSP repository, and the raw run data
(about 25 GB) is not included.
