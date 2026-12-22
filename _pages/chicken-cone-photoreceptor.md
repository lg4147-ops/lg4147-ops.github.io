---
layout: single
title: "Modelling light collection in a chicken cone photoreceptor"
permalink: /research/chicken-cone-photoreceptor/
author_profile: true
excerpt: "Does a transparent oil droplet help a violet-sensitive cone absorb more light? I studied this question with two- and three-dimensional models of electromagnetic scattering."
---

**Course project** · [Computational Electromagnetics]({{ '/notes/computational-electromagnetics/' | relative_url }}) · NYU Courant · Fall 2026

[Project report (PDF)]({{ '/files/coursework/chicken-cone-photoreceptor-report.pdf' | relative_url }}) · [Slides (PDF)]({{ '/files/talks/chicken-cone-photoreceptor-slides.pdf' | relative_url }})

In a violet-sensitive chicken cone, light passes through a transparent oil droplet just before it reaches the outer segment, where visual pigment absorbs it. The droplet acts like a tiny lens. **Does a brighter spot at the centre mean the pigment absorbs more light?**

<figure style="width:100%;max-width:800px;margin:1.5em auto;">
  <a href="{{ '/images/research/cone-axial-flux.png' | relative_url }}" aria-label="View the simulated light distribution at full size">
    <img src="{{ '/images/research/cone-axial-flux.png' | relative_url }}"
         width="1720" height="544" style="display:block;width:100%;height:auto;margin:0 auto;"
         alt="Axial energy flux at 417 nm. Without the droplet, light spreads across the outer segment. With the droplet, a narrow beam forms along its axis."
         decoding="async">
  </a>
  <figcaption>Light travels from left to right. The dashed lines mark a detector 1 µm inside the outer segment. Both simulations use the same colour scale.</figcaption>
</figure>

## Where does the light go?

I modelled the droplet as a sphere with a refractive index of 1.65 and the outer segment as a transparent cylinder. I solved Maxwell’s equations for violet light at 417 nm, then repeated the calculation with the droplet removed.

The central 12% of the detector area carried **9.1% of the power without the droplet and 82.0% with it**. The surrounding ring lost almost as much power as the centre gained. Across the whole disk, the increase was only about 5%.

## Why does the geometry matter?

<figure style="width:100%;max-width:760px;margin:1.5em auto;">
  <a href="{{ '/images/research/cone-models.png' | relative_url }}" aria-label="View the two model geometries at full size">
    <img src="{{ '/images/research/cone-models.png' | relative_url }}"
         width="1744" height="444" style="display:block;width:100%;height:auto;"
         alt="The three-dimensional model pairs a sphere with a cylindrical guide. The planar model extends the same outline along a transverse direction to form a cylinder and a slab."
         loading="lazy" decoding="async">
  </a>
  <figcaption>The 3D and 2D models share the same longitudinal outline. Each detector spans the full width of the outer segment at the same depth.</figcaption>
</figure>

A sphere can focus light in both transverse directions. The cylinder in the planar model can focus it in only one. On the finest grids I tested, the droplet **increased power by 4.71% in 3D** and **decreased it by 3.32% in 2D**. For comparison, I found a 4.45% increase at this wavelength by interpolating the 3D simulation data of [Wilby et al. (2015)](https://doi.org/10.1098/rsif.2015.0591).

Rotational symmetry let me solve the full 3D vector problem on a radial–axial grid using angular Fourier modes. I used staggered finite differences, tested the solver against Mie theory for an isolated sphere, and checked the power gain on ten grids.

## How much does the pigment absorb?

I added light-absorbing pigment to a 30 µm outer segment and simulated a weak flash at 417 nm. With the droplet in place, the pigment absorbed more energy near the entrance and less farther along the cone. At a droplet refractive index of 1.65, the initial gain gave way to a **28–30% reduction in total absorption** across the two absorption coefficients I tested.

<figure class="half" style="width:100%;max-width:840px;margin:1.5em auto;">
  <a href="{{ '/images/research/cone-entrance.png' | relative_url }}" aria-label="View the power and absorption changes near the entrance at full size">
    <img src="{{ '/images/research/cone-entrance.png' | relative_url }}"
         width="908" height="736" style="display:block;width:100%;height:auto;"
         alt="The gain in axial power crosses zero at 1.09 µm. The gain in cumulative absorption crosses zero at 2.74 µm."
         loading="lazy" decoding="async">
  </a>
  <a href="{{ '/images/research/cone-absorption.png' | relative_url }}" aria-label="View cumulative absorption along the outer segment at full size">
    <img src="{{ '/images/research/cone-absorption.png' | relative_url }}"
         width="908" height="736" style="display:block;width:100%;height:auto;"
         alt="Cumulative absorption rises with depth in both cases. At 30 µm it is lower with the droplet."
         loading="lazy" decoding="async">
  </a>
  <figcaption>In this simulation the power advantage disappears at 1.09 µm. The pigment has already absorbed extra energy near the entrance, so cumulative absorption stays higher until 2.74 µm.</figcaption>
</figure>

The prediction depends strongly on the droplet’s refractive index. When I used a measured mean of about 1.46, the change in total absorption fell below 1%. The calculations could no longer establish whether the droplet helped or hindered absorption.

[Read the full report (PDF)]({{ '/files/coursework/chicken-cone-photoreceptor-report.pdf' | relative_url }}) · [All research projects]({{ '/research/' | relative_url }})
