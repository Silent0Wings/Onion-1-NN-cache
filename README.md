<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner_dark.webp">
  <img src="assets/banner_light.jpg" alt="Onion Cache: bounded-trust 1-NN cache with verified validity zones and explicit fallback">
</picture>

# Onion caching with inference fallback

<img src="assets/icon.png" width="96" align="right" alt="Onion cache icon">

A cache for expensive answers that change little between nearby views. Each stored answer has a zone where reusing it
was checked against a quality bound. Inside a zone the cache answers for the cost of a lookup; outside every zone it
never guesses, an inference model answers, and that answer is written back as a new entry.

**Paper:** [paper/onion_cache.pdf](paper/onion_cache.pdf), the solution, its implementation, its variants and the
experiments behind them.

<p align="center"><img src="doc/repport/diagrams/onion_plane_inside_outside.png" width="640" alt="Inside a zone the stored answer is reused; outside every zone the fallback answers and the answer is written back"></p>

## Layout

```
paper/onion_cache.pdf        the paper
doc/repport/diagrams/        figures: onion_*.png for the cache, <case>.png for each experiment
playground/                  the experiment folders and their reports (playground/_output/)
winning_ideas/               frozen copies of the experiments that passed, with their reports
assets/                      icon and banners
```

A record to read, not a project that builds: the code calls an engine in the NOSP repository, and the raw run data
(about 25 GB) is not included.
