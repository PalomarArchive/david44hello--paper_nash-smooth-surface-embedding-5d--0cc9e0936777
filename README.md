# Nash's Minimum Dimension to Embed Every Smooth Surface Without Stretching Equals 5

Lean 4 formalization of the main theorems of the paper with this title by Dave Goel ([doi:10.5281/zenodo.25439183](https://doi.org/10.5281/zenodo.25439183)).

A smooth map of a Riemannian surface into Euclidean space is isometric if it preserves the lengths of all curves. The theorems say that five dimensions are enough to embed every smooth surface in this way, that four are not, and that every connected surface embeds in four dimensions, except possibly a projective plane of nonnegative curvature. All statements are about smooth manifolds, Riemannian metrics and derivatives as Mathlib defines them.

## What is compared

`lean/RegistryChallenge.lean` has the definitions, the named results from the literature and five theorems. It imports Mathlib only. The library in `lean/SurfaceEmbedding/` proves the theorems, and `lean/RegistrySolution.lean` collects them.

A surface is a Hausdorff, second countable smooth two-dimensional manifold without boundary. It is open if no component is compact, and closed if it is compact.

1. **Theorem 1.1**, `theorem_1_1`. Every smooth Riemannian surface has a smooth isometric embedding in $`\mathbb{R}^5`$, and no smaller dimension works for all of them. For $`m \ge 5`$, every distance-nonincreasing map of a closed surface into $`\mathbb{R}^m`$ is a uniform limit of smooth isometric embeddings, and every proper smooth strictly short map of an open surface into $`\mathbb{R}^m`$ is approximated by proper smooth isometric embeddings within any positive continuous function.
2. **The second sentence of Theorem 1.1**, `theorem_1_1_optimal`. Some connected closed surface has a smooth metric without a smooth isometric embedding in $`\mathbb{R}^4`$.
3. **Theorem 1.2**, `theorem_1_2`. A smooth strictly short embedding of a connected surface in $`\mathbb{R}^4`$ is approximated by smooth isometric embeddings if the surface is open, or if it is closed and the normal Euler number of the embedding is zero, or if the curvature is negative somewhere. On closed surfaces they are smoothly isotopic to the given embedding.
4. **Corollary 1.3**, `corollary_1_3`. Every connected open surface has a bounded smooth isometric embedding in $`\mathbb{R}^4`$ that extends to an embedding of its one-point compactification, and a proper one if the metric is complete. Every connected closed surface other than the projective plane has a smooth isometric embedding in $`\mathbb{R}^4`$. If the curvature is negative somewhere, this also holds for the projective plane, and there is one in every isotopy class of smooth embeddings.
5. **The classical obstruction**, `projective_plane_positive_curvature`. A metric of positive curvature on the projective plane has no smooth isometric embedding in $`\mathbb{R}^4`$.

The theorems assume results from the literature that Mathlib does not contain. Each is a hypothesis with a name, and the guide in the folder [lean](lean/) lists them with their sources. Two of them come from preprints of 2026. No main argument of the paper is assumed. Two short standard steps are part of named results, and some supporting statements are proved in a narrower form that suffices. Metrics on the projective plane with nonnegative curvature that vanishes somewhere are not classified here or in the paper.

## Check it

```bash
cd lean
./scripts/check.sh
```

Copyright (C) Dave Goel 2026–now. Licensed under the Apache License 2.0; see `LICENSE`.
