---
title: "Introducing Filament Lookup"
layout: single
description: "Find existing filament profiles and load their details directly into the OpenTag3D tag generator."
---

We're excited to introduce filament lookup in the OpenTag3D Make a Tag page!

When tagging filament from existing brands, writing tag data has become much easier. Rather than enter every detail by hand, you can now search for filament by the brand, material and/or color name. The OpenTag3D fields are then populated accordingly, allowing you to write the data to a tag in seconds.

<img src="../assets/images/filament-lookup-screenshot.png" alt="The OpenTag3D tag generator showing filament search results for Polar Filament PLA." width="50%" style="box-shadow: 0 0 5px black; border-radius: 0.75rem;">

_Search for a filament and select a result to fill in its available details._

All of the data can be modified after it's been loaded.

## Powered by community data

Filament search results come from [MeltingSpool's SpoolmanDB](https://meltingspool.github.io/SpoolmanDB), an independently maintained community catalog. Product codes, barcodes, and material fill metadata are added to matching OpenTag3D fields when available.

Not able to find your filament? That's okay! You can file an issue on [MeltingSpool's GitHub repository](https://github.com/MeltingSpool/SpoolmanDB), or fill in all the details on the make page manually.

## Density is autofilled by default

Continuing the goal of making tag creation easier, the density field is also autofilled with the appropriate value by default.

<div>
<img src="../assets/images/density-autofill-screenshot-1.png" alt="The Base Material Name field on the Make a Tag page, showing a dropdown with multiple preselectable options." width="49%" style="box-shadow: 0 0 5px black; border-radius: 0.75rem;">

<img src="../assets/images/density-autofill-screenshot-2.png" alt="The Density field, autofilled with a value matching the Base Material Name." width="49%" style="box-shadow: 0 0 5px black; border-radius: 0.75rem;">
</div>

## Give it a try

Head to [Make a Tag](/make.html), search for a filament, and select a result to get started!

---

Update November 17, 2026:

The density autofill now uses material modifiers when available! The density data is sourced from [MeltingSpool's data](https://meltingspool.github.io/SpoolmanDB/materials.json).

---

Update December 9, 2026:

We have switched from the upstream SpoolmanDB that is maintained by the Spoolman author to a compatible community-maintained database by [MeltingSpool](https://meltingspool.github.io/SpoolmanDB). This change was made as MeltingSpool has a much larger library of filaments, as well as more information that can be stored on OpenTag3D tags.
