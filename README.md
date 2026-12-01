<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner_dark.webp">
  <img src="assets/banner_light.jpg" alt="Onion Cache: bounded-trust 1-NN cache with verified validity zones and explicit fallback">
</picture>

# Onion caching with inference fallback

<img src="assets/icon.png" width="96" align="right" alt="Onion cache icon">

A way to stop paying for the same expensive answer every frame. The cache stores answers, each with a zone of
inputs where reusing it was checked to stay within a quality bound. Inside a zone the cache answers for the cost of a
lookup and holds the answer while the camera stays there. Outside every zone it never guesses: an inference model (or
the exact computation) answers, and that answer is written back as a new entry.

In one sentence: a 1-nearest-neighbour cache with a verified validity zone per entry and an explicit inference
fallback.

**Paper:** [paper/onion_cache.pdf](paper/onion_cache.pdf), the solution, its implementation and its variants.

<p align="center"><img src="doc/repport/diagrams/onion_layers_path.png" width="460" alt="Stored views as cores with shells; a camera path is a hit inside a shell and a fallback outside"></p>

## How one frame works

<p align="center"><img src="doc/repport/diagrams/onion_lookup_flow.png" width="560" alt="One frame: hold, hit, or abstain, call the fallback and write back"></p>

| Step | What happens |
|---|---|
| Hold | The camera is still inside the current entry's zone: keep its answer, no lookup, no inference |
| Lookup | Find the nearest stored view `x_j` and test its zone `Z_j` |
| Hit | Inside the zone: return the stored answer `a_j` |
| Fallback | Outside every zone: run the inference model (or the exact computation) `g(x)` |
| Write-back | Store `(x, g(x), Z)` so the next view nearby is a hit |

Where the camera, drawn as a plane flying through the onion, gets its answer: inside a stored point's confidence zone
it reuses that point's answer; outside every zone it asks the fallback, and the answer is written back as a new zone.

<p align="center"><img src="doc/repport/diagrams/onion_plane_inside_outside.png" width="720" alt="A plane inside a confidence zone reuses the stored answer; outside every zone it asks the fallback and the answer is written back"></p>

```
Store:  (x_i, a_i, Z_i)
Lookup: x in Z_i  =>  a_i
        else         fallback g(x), then write back
```

## The three properties

1. **Measured.** A stored answer is the real output of the expensive step, or of the fallback, at its own view. It is never interpolated.
2. **Bounded trust.** An answer is reused only inside a zone where it was checked. The bound is measured on held-out views, not proved.
3. **Abstention.** Outside all zones the cache does not guess; the fallback answers.

<p align="center"><img src="doc/repport/diagrams/onion_vs_knn.png" width="720" alt="Plain nearest neighbour answers everywhere; the onion cache answers only inside its zones"></p>

| | Plain kNN | Onion cache |
|---|---|---|
| Neighbours used | k | 1, the nearest |
| Far from every stored point | Still answers | Abstains, the fallback answers |
| Error | Not bounded | Bounded inside each zone (measured) |
| At a border between two answers | Can flip every frame | Holds its answer inside the zone |

## Implementation

**One entry.** A stored view, its answer and its zone are fixed before use; a frame only tests the zone and reuses the
answer.

<p align="center"><img src="doc/repport/diagrams/onion_entry_anatomy.png" width="640" alt="Anatomy of one cache entry"></p>

**Filling the store.** Offline from measurements (choose anchors, measure the exact answer, grow each zone while the
bound holds, check on held-out views), or online by write-back (each miss runs the fallback and stores its answer).

<p align="center"><img src="doc/repport/diagrams/onion_build_pipeline.png" width="480" alt="Offline and online ways to fill the store"></p>

**The zone test.** In the simplest form a ball: the camera is inside when its view direction is within a fixed angle of
the stored view (2 degrees in case 160). The last entry used is tested first, so a typical hit costs one test.

**The miss must be cheap.** The fallback runs inside the frame. When a miss rebuilt the mesh (case 99) it took 97 % of
the frame and the cache was about 17 times slower than a plain draw; when a miss ran the network once and wrote a
per-cell mask (case 125) the cache beat the plain draw. On the GPU the network is a compute shader, the stored answer a
visible-part list in GPU memory, and nothing is read back.

<p align="center"><img src="doc/repport/diagrams/onion_frame_timeline.png" width="420" alt="GPU time of a whole-mesh draw, a hit frame and a miss frame in case 180"></p>

**When it pays off.** Mean cost per frame is `c_lookup + (1 - h) (c_fallback + c_miss)`, so the cache wins when the
hit rate `h` is above `(c_lookup + c_miss) / (c_fallback + c_miss)`: a costly fallback and coherent views.

<p align="center"><img src="doc/repport/diagrams/onion_cost_model.png" width="420" alt="Mean cost against hit rate with the break-even point"></p>

**What it trades.** Memory and a one-time measuring cost, in exchange for skipping the expensive step on most frames.

## Variants

The same cache, adapted along two axes: what answers on a miss, and the shape of the zone.

<p align="center"><img src="doc/repport/diagrams/onion_fallback_variants.png" width="760" alt="One cache with each fallback that was tried"></p>
<p align="center"><img src="doc/repport/diagrams/onion_zone_shapes.png" width="760" alt="Zone variants: sphere, configurable, two layers, shaped"></p>

| Variant | Concept | Cases | How it fared |
|---|---|---|---|
| Live mask cache, cheap miss | a miss runs the network once and writes a per-cell mask | 99, **125** | 99 failed (miss rebuilt the mesh); 125 passed, 15.7 to 25.3 % faster than the whole mesh, hit rate 99.4 % |
| GPU-resident cache | network and stored lists live on the GPU | **149**, **160**, 158, 163 | 160 (the onion arm) passed, 15.4 to 44.5 % faster, about 90 % hits |
| Configurable zone | anchors, zone size and search tuned on separate views; buckets limit the search | **165** | passed, 40.3 to 51.7 % faster; 12.1 to 31.1 % faster than 160 |
| Two layers with prefetch | layer 2 runs the network ahead for the next zone | **180** | passed, 39.9 to 52.0 % faster; loses on fast motion at the small tier |
| Caches for scenes | one cache per object, or copies sharing one cache | 167, **171**, 200 | 171 passed; sharing keeps the hit rate and cuts network calls (4.79 to 3.17 per frame at 640 copies) |
| Multi-layer splat cache | own zone, neighbour zones, whole-scene safe answer, write-back | **231**, 236 | passed 4 of 4 scenes, every judged view at 30 dB or more |
| Zone cache beside exact culling | stop level from a zone cache, exact cell frustum culling | **232** | passed 4 of 4, 4.1 to 6.9 % faster; gain mostly from the culling |
| CPU fallbacks | network, classifier, model tree, k-means, buckets | 32, 36, 68, 69, 70, 127, 131, 133 | the fallback is cheap; one pass (69), its gain from the classifier |
| Shaped zone | six measured reaches per stored point | 199 | no go: the count could not measure the shape |

Bold cases passed their full runs. Gains are against drawing the whole mesh (GPU) or the best constant stop level (splat).

<p align="center"><img src="doc/repport/diagrams/onion_variant_cheap_miss.png" width="560" alt="Case 99 against case 125: the miss decides the cost"></p>
<p align="center"><img src="doc/repport/diagrams/onion_variant_two_layer.png" width="520" alt="Case 180: two layers with prefetch"></p>
<p align="center"><img src="doc/repport/diagrams/onion_variant_scene.png" width="620" alt="Scenes: one cache per object or one shared cache"></p>
<p align="center"><img src="doc/repport/diagrams/onion_variant_splat_three_layer.png" width="520" alt="Case 231: three-layer cache in front of two splat models"></p>

An offline store from the early CPU form, on shells around the bunny mesh, coloured by how far each answer stays valid,
with one map per onion shell stacked inner to outer (after the NOSP validity-radius onion dashboard):

<p align="center"><img src="doc/repport/diagrams/onion_shells_dashboard.png" width="720" alt="Three shells of anchors around the bunny, coloured by validity radius"></p>

## Where it helps, and where it does not

- It pays off with a costly fallback and smooth camera paths: GPU visibility with a network fallback (13 to 52 % faster
  than the whole mesh).
- It fades with a fast or jumpy camera (case 163: the gain stops above about 0.3, 0.7 and 1.8 degrees per frame at the
  three mesh sizes) and with a cheap fallback (the CPU cases).
- In three cases a simpler arm matched it: a constant mask (125), the model with the cache off (232), the classifier
  alone (69). The paper reports these next to the wins.

## Evidence: the experiments

Every number above comes from one research record of 23 experiments, kept here as case folders. "Passed" means the
case passed its full run and was frozen in `winning_ideas/`; the rest have their verdicts and reports under
`playground/_output/<case>/`. Each case also has a pipeline diagram in `doc/repport/diagrams/<case>.png` and a book
section in `doc/repport/ideas_book/`.

## Layout

```
paper/onion_cache.pdf        the paper: the onion cache, its implementation and its variants
doc/repport/diagrams/        onion_*.png: how the cache works; <case>.png: each experiment's pipeline
doc/repport/ideas_book/      the book section of each case (.tex)
playground/                  the 23 case folders: code, configs, tests, run script, README
playground/_output/          reports, summaries and pictures of their runs (files under 5 MB)
winning_ideas/               frozen copies of the 8 passing cases
winning_ideas/_output/       reports and pictures of their recorded runs
assets/                      icon and banners
```

## Limits of this copy

- It is a record to read, not a project that builds. The cases call shared code and an engine that live in the
  NOSP repository and are not copied here.
- The large raw run data (about 25 GB) is not included. Only reports, summaries and pictures under 5 MB are.
- Copied on 2026-11-30. Later changes in the NOSP repository are not reflected here.
