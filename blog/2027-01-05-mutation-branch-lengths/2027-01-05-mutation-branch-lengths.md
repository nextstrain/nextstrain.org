---
title: Branch lengths representing mutations per-gene
date: "2026-11-19"
authors:
  - name: "James Hadfield"
  - name: "The Nextstrain Team"
  - name: "John Huddleston"
pdf-download: false
---

Auspice has always had the ability to interactively transition between showing branch lengths of "div" (divergence) or "time".
[Version 3.2.0](https://github.com/nextstrain/auspice/releases/tag/v3.2.0) now allows you to rescale branch lengths based on counting mutations in any selected CDS (gene), or counting nucleotides across the entire genome.

> This is an interactive blog post; clicking :trigger[buttons like this]{target=fig:unused} will drive changes in the associated figure.

## Segment diversity for whole-genome Avian Flu builds

For our ongoing analysis of the cattle-flu (A/H5N1) outbreak in North America[^avian-flu] we combine all 8 influenza segments together to improve the phylogenetic resolution, leveraging GenoFLU constellations to select non-reassorting samples[^genoflu].
This gives us our typical branch lengths for :trigger[div (genome)]{target=fig:cattle-flu update='{"distanceMeasure": "div"}'} and :trigger[time]{target=fig:cattle-flu update='{"distanceMeasure": "time"}'}.

We can now rescale the whole-genome tree to show branch lengths of amino-acid mutations in each of the genes: 
:trigger[HA]{target=fig:cattle-flu update='{"distanceMeasure": "mutationCount:HA"}'},
:trigger[M1]{target=fig:cattle-flu update='{"distanceMeasure": "mutationCount:M1"}'},
:trigger[M2]{target=fig:cattle-flu update='{"distanceMeasure": "mutationCount:M2"}'},
:trigger[NA]{target=fig:cattle-flu update='{"distanceMeasure": "mutationCount:NA"}'},
:trigger[NP]{target=fig:cattle-flu update='{"distanceMeasure": "mutationCount:NP"}'},
:trigger[NS1]{target=fig:cattle-flu update='{"distanceMeasure": "mutationCount:NS1"}'},
:trigger[NS2]{target=fig:cattle-flu update='{"distanceMeasure": "mutationCount:NS2"}'},
:trigger[PA]{target=fig:cattle-flu update='{"distanceMeasure": "mutationCount:PA"}'},
:trigger[PB1]{target=fig:cattle-flu update='{"distanceMeasure": "mutationCount:PB1"}'} and
:trigger[PB2]{target=fig:cattle-flu update='{"distanceMeasure": "mutationCount:PB2"}'}.
Each of these is a much lower resolution as it only considers evolution in the gene, and only amino-acid changes rather than all nucleotides.


:::figure{#fig:cattle-flu max-width=66vw}
```yaml gazette
component: auspice.js
stylesheet: auspice.css
standalone: true
data:
  main: https://nextstrain.org/avian-flu/h5n1-cattle-outbreak/genome@2026-11-16
opts:
  panels: ["tree"]
  query: '?c=division'
  heightMultiplier: 1
```
**Nextstrain's full-genome cattle-flu dataset**
Interactive figure of [avian-flu/h5n1-cattle-outbreak/genome](https://nextstrain.org/avian-flu/h5n1-cattle-outbreak/genome@2026-11-16?c=division) as of 2026-11-16 with 5,673 North American Influenza A/H5N1 B3.13 samples. 
Segments have been concatenated together to increase resolution.
Colours represent inferred State, with opacity used to encode our confidence in these reconstructions (hover over tips/branches for more details).
:::



## Increased mutation accumulation in post-pandemic H3N2 HA

Branch lengths by mutation reflect the cumulative mutations on the phylogenetic path from the most recent common ancestor of all nodes in the tree to each tip.
This implementation allows us to plot cumulative mutations per tip by time with the scatterplot view, to visualize the mutation rate per year.

For example, we can plot seasonal influenza H3N2's HA1 mutations per year over 12 years.
This view reveals that H3N2 accumulates 2.96 HA1 mutations per year on average.
When we filter the tips to those collected :trigger[pre-2020]{target=fig:seasonal-flu-12y update='{"dateMin":null, "dateMax":"2020-01-01", "showRegression": true}'}, we find a slower rate of 2.08 HA1 mutations per year.
In contrast, when we filter tips to those collected :trigger[after 2020]{target=fig:seasonal-flu-12y update='{"dateMin":2020-01-01, "dateMax":null, "showRegression": true}'}, we find a faster rate of 3.27 changes per year.
(:trigger[Reset figure]{target=fig:seasonal-flu-12y update='{"dateMin":null, "dateMax":null, "showRegression": true}'}.)


:::figure{#fig:seasonal-flu-12y max-width=70vw}
```yaml gazette
component: auspice.js
stylesheet: auspice.css
standalone: true
data:
  main: https://nextstrain.org/seasonal-flu/h3n2/ha/12y@2026-11-16
opts:
  panels: ["tree"]
  query: '?l=scatter&scatterY=mutationCount:HA1&c=clade_membership&branchLabel=none&regression=show'
  heightMultiplier: 0.8
```
Nextstrain's [12y H3N2/HA phylogeny as of 2026-11-16](https://nextstrain.org/seasonal-flu/h3n2/ha/12y@2026-11-16).
Scatterplot shows the accumulated count of HA1 mutations by collection date.
Colour represents clade and the legend can be toggled via the arrow in the top left.
:::



## Details

The tree's **topology is fixed**, and these mutation-counting branch length options simply count the nucleotide / AA mutations annotated on each branch and rescale the branch accordingly.

When we construct & refine the tree we often do so on a **masked alignment**, which allows us to ignore terminal regions and other positions where sequencing issues are suspected.
However when annotating mutations on the resulting tree we tend to use the entire alignment.
This can result in mismatches between the inferred mutation lengths (typically in subs/site) and the counted mutations, with the latter including masked mutations ([@fig:cattle-flu-scatter]).
Conversely, when we count mutations we exclude mutations to/from gaps or ambiguous/unknown states whereas tree inference models often consider these.


:::figure{#fig:cattle-flu-scatter}
```yaml gazette
component: auspice.js
stylesheet: auspice.css
standalone: true
data:
  main: https://nextstrain.org/avian-flu/h5n1-cattle-outbreak/genome@2026-11-16
opts:
  panels: ["tree"]
  query: '?c=division&l=scatter&scatterX=div&scatterY=mutationCount:nuc&legend=closed'
  heightMultiplier: 1
```
**Nextstrain's full-genome cattle-flu dataset**
The correlation betwen inferred divegence and annotated (nuc) mutations isn't perfect due mainly to the latter counting masked mutations. 
:::


Nextstrain datasets may also annotate mutations on the root node, typically representing the differences between the inferred root sequence and the reference sequence (this is particularly useful for Nextclade usage).
When counting mutations we consider these mutations which is why the count of nucleotide mutations in [@fig:cattle-flu-scatter] starts at around 17.




[^avian-flu]: Maintained by Nextstrain and the [Moncla Lab](https://lmoncla.github.io/monclalab/) using the [nextstrain/avian-flu](https://github.com/nextstrain/avian-flu) workflow.
  You can see the latest build at [nextstrain.org/avian-flu/h5n1-cattle-outbreak/genome](https://nextstrain.org/avian-flu/h5n1-cattle-outbreak/genome).
  The build used in this blogpost was the latest version [as at 2026-11-16](https://nextstrain.org/avian-flu/h5n1-cattle-outbreak/genome@2026-11-16).

[^genoflu]: See the [avian-flu README](https://github.com/nextstrain/avian-flu#genome-focused-builds-from-ncbi-data) for more details on how we select B3.13 strains.
