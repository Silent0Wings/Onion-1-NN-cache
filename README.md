<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner_dark.webp">
  <img src="assets/banner_light.jpg" alt="Onion Cache: bounded-trust 1-NN cache with verified validity zones and explicit fallback">
</picture>

# Onion 1-NN cache

<img src="assets/icon.png" width="96" align="right" alt="Onion cache icon">

A store of measured answers, each paired with a zone of inputs for which that answer was checked to stay valid.
A query is answered from the store only when it falls inside a zone. Outside every zone the cache gives no
answer of its own and a fallback computes it.

In one sentence: a 1-nearest-neighbour cache with a verified validity zone per entry and an explicit fallback.

This folder is a record. It collects every onion idea from the NOSP research repository: the code, the
reports and pictures of the runs, and the book sections.

**Paper:** [paper/onion_cache.pdf](paper/onion_cache.pdf), the onion cache idea written up as a paper.

## Definition

The problem is a function `f(x)` that is expensive to compute, where `x` is a query (here a camera view) and
nearby queries usually share the same or an acceptable answer.

| Part | Meaning |
|---|---|
| Store | Entries `(x_i, a_i, Z_i)`: a query that was really measured, its measured answer `a_i = f(x_i)`, and a zone `Z_i` around it where reusing `a_i` meets a stated quality bound |
| Lookup | Find the nearest `x_i`. If `x` is inside `Z_i`, return `a_i`. If not, call the fallback `g(x)` |
| Fallback | The exact computation, or a learned model |
| Hold | While the camera stays inside the current zone, the current answer is kept without a new lookup |

```
Store:  (x_i, a_i, Z_i)
Lookup: x in Z_i  =>  a_i
        else         fallback g(x)
```

## The three properties

1. **Measured.** Every stored answer is ground truth for its own query, not a prediction.
2. **Bounded trust.** An answer is reused only inside a zone where it was checked, so the error is bounded by construction.
3. **Abstention.** Outside all zones the cache does not guess. Its correctness never depends on a guess.

## How it differs from plain kNN

| | Plain kNN | Onion cache |
|---|---|---|
| Neighbours used | k | 1, the nearest |
| Far from every stored point | Still answers | Abstains, the fallback answers |
| Error | Not bounded | Bounded inside each zone |
| At a border between two answers | Can flip every frame | Holds its answer inside the zone |

## What it trades

Memory and a one-time measuring cost, in exchange for skipping the expensive computation on most frames.
It pays off when the camera spends most of its time inside zones and the fallback is costly.

## The ideas

23 ideas in three places. "Winner" means the idea passed its full run and was graduated; its frozen copy is in
`winning_ideas/`. For every other idea the verdict and numbers are in its own report under
`playground/_output/<idea>/`.

### Early CPU onion (tree building)

| Idea | What it tries | Winner |
|---|---|---|
| 32 `onion_knn_prototype_solver` | A lossless prototype cache in front of the network | |
| 36 `onion_kmedoids_prototype_solver` | Idea 32 with prototypes from k-medoids on measured cost vectors | |
| 68 `model_tree_onion_cache` | A nearest-neighbour cache in front of a model; a confident hit reuses a stored tree | |
| 69 `classifier_onion_cache` | The same in front of a classifier; a confident hit reuses a stored pick | |
| 70 `onion_kmeans_fallback` | Nearest stored plane on confident views, a k-means cluster's plane otherwise, no model | |
| 127 `onion_inference_hysteresis` | The last network answer is reused while the camera stays inside a validity envelope | |
| 131 `onion_anchor_gating` | 192 anchors on six shells serve stored answers inside measured envelopes | |
| 133 `structure_bucket_onion` | View buckets pick a partitioning family; an onion envelope decides when to switch | |

### GPU visibility onion (which mesh parts to draw)

| Idea | What it tries | Winner |
|---|---|---|
| 99 `occlusion_live_onion_cache` | A network run live around a freely moving camera, answers kept in an onion cache | |
| 125 `occlusion_live_cache_rebuilt` | Idea 99 rebuilt so a cache miss is cheap: one inference writes a per-cell mask | yes |
| 149 `gpu_resident_visibility` | A network and a cache that live on the GPU answer which parts to draw | yes |
| 158 `onion_low_latency_gpu` | Idea 131's anchors with idea 125's live-cache rule, all on the GPU | |
| 160 `gpu_visibility_onion_cache` | The network with the onion cache on the GPU against the live GPU culls | yes |
| 163 `gpu_visibility_jumpy_camera` | How the gain shrinks with a jumpy camera (a measurement, no pass or fail) | |
| 165 `configurable_onion_cache` | Idea 160's cache made configurable: anchors, zone size, outer layer, search | yes |
| 167 `scene_visibility_caches` | One cache per object in a scene, the network on a miss | |
| 171 `scene_visibility_caches_fixed` | Idea 167 rebuilt with its tool fault fixed | yes |
| 180 `two_layer_prefetch_onion` | Layer 1 answers now; layer 2 runs the network ahead for the zone the camera is about to enter | yes |
| 199 `shaped_velocity_aware_onion` | A shaped zone: 6 measured reaches per cached point, leave hysteresis, a momentum lead | |
| 200 `many_copies_shared_onion` | Many copies of one mesh share one onion cache and one network | |

### Splat onion (Gaussian splat rendering)

| Idea | What it tries | Winner |
|---|---|---|
| 231 `splat_single_onion_cache` | A cell mask and a per-view stop level behind one multi-dimensional onion cache | yes |
| 232 `splat_frustum_cells_view_stop` | Exact cell frustum culling plus a per-view stop level, with a zone cache and tree models | yes |
| 236 `onion_models_in_frame` | A check of winner 231: its models timed inside the frame, a written-back entry read on a second visit | |

## What the variants change

- **The fallback** when the cache abstains: k-means (70), a classifier (69), a model's tree (68), tree models (232, 236).
- **How stored views are chosen:** kNN prototypes (32), k-medoids (36), anchors on shells (131).
- **The zone:** configurable size (165), two layers with prefetch (180), a shaped zone with a reach per direction (199).
- **Sharing:** one cache for many copies of a mesh (200), one cache per object of a scene (167, 171).
- **When to switch:** hold the answer to avoid flipping at a border (127).

## Layout

```
paper/onion_cache.pdf        the paper on the onion cache idea
playground/                  the 23 idea folders: code, configs, tests, run script, README
playground/_output/          reports, summaries and pictures of their runs (files under 5 MB)
winning_ideas/               frozen copies of the 8 winners
winning_ideas/_output/       reports and pictures of the winners' recorded runs
doc/repport/ideas_book/      the book section of each idea (.tex)
assets/                      project icon (icon.png, icon.webp) and banners (banner_dark.webp, banner_light.jpg)
```

## Limits of this copy

- It is a record to read, not a project that builds. The ideas call shared code and an engine that live in the
  NOSP repository and are not copied here.
- The large raw run data (about 25 GB) is not included. Only reports, summaries and pictures under 5 MB are.
- Copied on 2026-11-30. Later changes in the NOSP repository are not reflected here.
