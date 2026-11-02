---
layout: project
title: CPU Pathtracer
date: 2026-05-9
links: {GitHub: "https://github.com/Hypersycos/RTBase"}
coursework: true
languages: [C++]
technologies: []
skills: [Multithreading, Monte-Carlo sampling]
description: "A path-tracer implementing various BSDFs, rendering and sampling techniques, multithreading and denoising."
images: [{name: "Kitchen", full: true, description: "The kitchen scene, denoised at 16spp"},
        {name: "Bathroom", full: true, description: "The bathroom scene, denoised at 16spp"},
        {name: "Glass of water", description: "The glass-of-water scene, denoised at 16spp"},
        {name: "Staircase", full: true, description: "The staircase scene, denoised at 16spp"}]
slider-aspect: "16/9"
use_mathjax: true
---

CPU-based path-tracer implementing Oren-Nayar; mirrors; glass with refraction; conductors and dielectrics with single-scattering GGX micro-facet; single-scattering layered BSDFs with homogenous participating media and Beer’s Law; tile-based multithreading; binned SAH BVH building; Intel Open Image Denoise; importance sampling weighted by P/d^2; multiple importance sampling; light tracing; instant radiosity.

## Overview

## Technical Details

### Core Loop

#### Ray Intersection

Ray intersection was implemented for:
- Triangles using the Möller-Trumbore algorithm
- AABBs using an optimised slab algorithm
- Planes
- Spheres 

#### Splatting

Splatting rays to the image was implemented with multiple filters:
- a Box filter
- Mitchell-Netravali
- Gaussian (with customisable $$\alpha$$ and radius)

### Materials

Materials are implemented using BSDFs. These provide `sample()`, `evaluate()` and `PDF()` methods to evaluate the BSDF for given input and output vectors. 8 Material BSDFs were implemented:
- Lambert Diffuse
- Oren-Nayar
- Mirrors
- Glass
- Conductors
- Dielectrics
- Plastic
- Layered

#### Oren-Nayar
{% include figure.html project=true path="OrenNayar" noscale=true float=false desc="Oren Nayar spheres in MaterialsScene at 32spp, with alpha values ranging from 0 to 0.6 (left to right)" %}

#### Glass
{% include figure.html project=true path="Glass" noscale=true float=false desc="Glass spheres in MaterialsScene at 32spp, with interior IoR values ranging from 1 to 2.25 (left to right, NB 1 is basically invisible)" %}

#### Conductors
{% include figure.html project=true path="Conductor" noscale=true float=false desc="Conductor spheres in MaterialsScene at 32spp, with roughness 0, 0.01, 0.02, 0.04, 0.06, 0.08" %}

#### Dielectrics
{% include figure.html project=true path="Dielectric-Joint" noscale=true float=false desc="Dielectric spheres in MaterialsScene at 32spp.<br>**Horizontal:** $$\eta$$ alternates between $$2/3$$ and $$1/2$$, and roughness is in pairs of 0.01, 0.04, 0.08.<br>**Vertical:** demonstrates different absorption factors: the top has uniform absorption no matter the distance travelled, followed by factors of 1, 5, 10 and 100" %}
#### Plastic

I implemented two models for Plastics, toggled with the `PlasticPhong` define.
1. A simple Phong + Lambert model.
2. Dielectric reflections, but replacing transmission rays with Lambert diffuse.

I came up with #2 myself, and I haven't checked whether it's fully energy-conserving (I suspect it's not), but it looks good 🙂.

{% include figure.html project=true path="Plastic-Phong" path2="Plastic-Dielectric" noscale=true comparison=true vertical=true float=false desc="A comparison of the Phong (top) and dielectric (bottom) models using spheres in MaterialsScene at 32spp.<br>**Horizontal:** $$\eta$$ alternates between $$2/3$$ and $$1/2$$, and roughness is in pairs of 0.01, 0.04, 0.08.<br>" %}

{% include figure.html project=true path="Kitchen-Phong" path2="Kitchen-Dielectric" comparison=true vertical=true float=false desc="A comparison of the Phong (top) and dielectric (bottom) models in the Kitchen scene" %}

#### Layered
{% include figure.html project=true path="Layered-Joint" noscale=true float=false desc="Conductor spheres with roughness 0.007 covered by a dielectric layer in MaterialsScene at 32spp.<br>**Top:** Covering roughness of 0 and thickness of 0, 0.1, 0.25, 0.5, 1.<br>**Bottom:** Left is reference (0 thickness), then 5 spheres with a covering thickness of 1 and increasing interior IoR values ranging from 1.25 to 2.25" %}

### Sampling

#### Importance Sampling

#### Multiple Importance Sampling

### Optimisations

#### Tile-based Multithreading

#### Bounding Volume Hierarchy (BVH)

### Post-processing

#### Tonemapping

#### Denoising

### Alternate Light Transport

#### Light Tracing

#### Instant Radiosity

## Reflections

### What I Learned

### What I'd Do Differently