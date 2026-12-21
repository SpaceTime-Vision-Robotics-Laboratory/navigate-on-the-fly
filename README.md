# Navigate on the Fly - Presentation Website

<!-- TODO: Add paper / arXiv badges when the paper is public -->
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

This repository contains the source code and assets for the official project website of the paper
**"Navigate on the Fly: Efficient Graph-Based Visual Navigation in Complex Scenes from Monocular Video Without a Map"**.

<!-- TODO: Update with actual GitHub Pages link -->
**Live Website:** [spacetime-vision-robotics-laboratory.github.io/navigate-on-the-fly](https://spacetime-vision-robotics-laboratory.github.io/navigate-on-the-fly/)

## Paper Summary

**Authors:** Mihai Cristian Pîrvu, Sebastian Mocanu, Marius Leordeanu

**Abstract:**

> We present a low-cost, graph-based, vision-only navigation method for complex real-world
> environments, requiring neither GPS, maps, nor 3D reconstruction. Nodes are keyframes of a
> recorded video, while edges encode relative 3D pose changes (translation and rotation),
> estimated by a fast, accurate neuro-analytical method based on image-based visual servoing
> (IBVS) that combines keypoint matching with modern monocular depth estimation. Once the graph
> is constructed, navigation from any novel viewpoint to a target node proceeds in two fast
> steps: matching the initial view to its closest node and estimating the required 3D motion
> via IBVS, then finding the shortest graph path to the target and following the precomputed
> edge motions. We evaluate on four novel drone flights through highly complex, labyrinthine
> environments, comparing against classical appearance-only epipolar methods and modern 3D
> reconstruction and SLAM approaches. Our method achieves good path optimality at substantially
> lower computational and memory costs, while maintaining a high level of safety.

## Resources
<!-- TODO: Update all links when available -->
- [Paper (PDF)](#)
- [arXiv](#)
- [Code](#) <!-- visual-graph-navigation: graph creation, connection, filtering, inference, evaluation and the viewer -->
- [3D baselines and evaluation code](#) <!-- video-3d-navigation: GLOMAP reconstruction, RRT/PRM planners, mesh-based evaluation and renders -->
- [Supplementary video](assets/Navigate-on-the-Fly-Supplementary-Video.mp4)

## Repository Layout

```
.
├── index.html                 # The page
├── style.css                  # Styles (light and dark theme)
├── app.js                     # Theme toggle, side navigation, lightbox, BibTeX copy button
├── assets/
│   ├── Navigate-on-the-Fly-Supplementary-Video.mp4         # Overview video (1080p, web-compressed)
│   ├── Navigate-on-the-Fly-Supplementary-Video-Poster.jpg  # Poster frame of the overview video
│   ├── navigate-on-the-fly-socials.png                     # 1200x630 preview image for link sharing
│   ├── figures/               # Paper figures: overview, results/, ablations/
│   └── videos/                # Short clips cut from the supplementary video
└── .github/workflows/github-pages.yml
```

## Local Development

Simply open `index.html` in a browser, or serve with any static file server:
```bash
python -m http.server 8000
```

## Deployment

The site auto-deploys to GitHub Pages via the included workflow
[.github/workflows/github-pages.yml](.github/workflows/github-pages.yml),
which handles image compression and CSS/JS minification.

## Citation
<!-- TODO: Update with full publication details when the paper is public -->
```bibtex
@article{pirvu2026navigateonthefly,
    title   = {Navigate on the Fly: Efficient Graph-Based Visual Navigation in Complex Scenes from Monocular Video Without a Map},
    author  = {Pîrvu, Mihai Cristian and Mocanu, Sebastian and Leordeanu, Marius},
    journal = {arXiv preprint},
    year    = {2026}
}
```
