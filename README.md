# cat-visual-isolation

A scalar function that scores how cleanly a cat separates from its surroundings in a photograph.

## Overview

Given a photograph containing a cat, `cat-visual-isolation` produces a single score between **0.0** and **1.0** representing the cat's visual isolation — the degree to which the cat commands the viewer's eye without competition or camouflage.

- **1.0** — The cat stands out with striking clarity. It contrasts sharply against its background, its fur is texturally distinct from surrounding surfaces, and nothing else in the scene competes for the viewer's attention.
- **0.0** — The cat is visually lost. It camouflages into a similarly colored or textured background, or the scene is so cluttered with competing elements that the cat fails to dominate the frame.

This is not a measure of photographic beauty, artistic composition, or image quality. It measures one thing only: *does the cat pop?*

## Input

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `image` | `image` | Yes | A photograph containing at least one cat. |

The function is a context-free evaluator. It requires no metadata — no camera settings, lighting information, or photographer intent. It takes a single photograph and examines the visual relationship between the cat and everything else in the frame.

## Output

A scalar score in the range **[0.0, 1.0]**, computed as the mean of three independent sub-scores corresponding to the three evaluation qualities described below.

## What It Evaluates

The function evaluates three independent qualities of the input photograph. Each quality captures a distinct dimension of visual isolation, and the final score reflects all three in concert.

### 1. Tonal and Chromatic Contrast

Measures the degree of color and lightness difference between the cat and the surfaces directly behind and around it.

- **High contrast:** A white cat on a dark hardwood floor; an orange tabby on a blue blanket. The cat's silhouette is immediately legible.
- **Low contrast:** A gray cat on a gray couch; a brown cat on brown carpet. The cat's edges dissolve into the background.

This quality examines both tonal contrast (lightness vs. darkness) and chromatic contrast (hue and saturation differences). It is the most fundamental layer of visual separation — without it, the cat's form cannot register as distinct from the surface it occupies, regardless of how clean the scene may be.

### 2. Textural Distinctness

Measures how clearly the cat's fur differs in visual surface character — grain, softness, pattern, and material quality — from the surfaces surrounding it.

- **High distinctness:** A cat on a smooth marble countertop or against a plain painted wall. The organic softness of fur contrasts with uniform, manufactured surfaces.
- **Low distinctness:** A long-haired cat on a shaggy rug; a striped tabby on striped fabric. The cat and its surroundings share similar fibrous or patterned qualities, blurring the boundary between them.

This quality is independent of color. A fluffy white cat on a fluffy white blanket may match tonally but fails texturally — the similar surface character erases the visual boundary. By evaluating texture separately, the function catches camouflage that color analysis alone would miss.

### 3. Compositional Solitude

Measures whether the cat is the sole visually commanding presence in the scene, free from elements that compete for the viewer's attention.

- **High solitude:** A cat alone on a clean, uncluttered surface. The eye lands on the cat and stays there.
- **Low solitude:** A cat surrounded by other animals, people, brightly colored objects, bold graphic text, dramatic lighting on unrelated areas, or chaotic household clutter. The viewer's attention fractures across multiple competing elements.

This quality captures a failure mode that background analysis cannot detect. A cat may contrast perfectly against its immediate background, yet lose its visual dominance if the broader scene is crowded with distractions. Compositional solitude ensures the *entire frame* supports the cat as its focal point.

## Use Cases

- **Content curation:** Surface high-isolation images for galleries, social feeds, or editorial selections where the cat must read clearly at a glance or as a thumbnail.
- **Automated pipelines:** Use the score as a filter or ranking signal in applications that programmatically select, sort, or prioritize cat photographs.
- **Pet adoption platforms:** Flag low-isolation listing photos and guide pet owners toward retaking images against cleaner, more contrasting backgrounds.
- **ML dataset annotation:** Stratify training data by visual difficulty — isolate clean examples for baseline training or deliberately include low-isolation images to improve model robustness.
- **Personal photo sorting:** Help pet owners identify which photos of their cat will work best as profile pictures, wallpapers, or prints — contexts where clean separation from the background makes the difference.

## Scoring Examples

| Scenario | Expected Score | Why |
|----------|---------------|-----|
| White cat on dark hardwood floor, empty room | ~1.0 | Maximum tonal contrast, strong textural distinctness, complete compositional solitude |
| Orange tabby on blue blanket, no clutter | ~0.9 | Strong chromatic contrast, clear texture difference, clean scene |
| Gray cat on beige couch, a few items nearby | ~0.5 | Moderate tonal contrast, moderate textural similarity, some competing elements |
| Tabby cat on patterned rug, toys and shoes scattered around | ~0.2 | Low contrast, textural overlap with rug, cluttered scene |
| Black cat on dark sofa, busy room with people and objects | ~0.05 | Near-zero tonal contrast, textural blending, heavy visual competition |