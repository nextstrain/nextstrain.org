---
title: BDBV (Ebolaviridae) updates, January 2027
date: "2027-01-10"
authors:
  - name: "The Nextstrain Team"
pdf-download: true
---

## Abstract

TKTK

## Ituri province has seeded outbreaks in neighboring zones


The majority of sequences are from Ituri province, DRC ([@fig:auspice-map]), with early spread eastwards into Uganda and southwards to Nord-Kivu.
That was followed by westward movements into Nia Nia (Ituri) and onwards into Haut-Uele to the north and Tshopo to the south-west.
Sequences since October have largely been sampled from near the original epicenter in Ituri, but this does not correspond well to the reported cases.

:::figure{#fig:auspice-map max-width=86vw}
```yaml gazette
component: auspice.js
stylesheet: auspice.css
standalone: true
data:
  main: https://nextstrain.org/ebola/bdbv-drc-uganda-2026@2026-12-31
opts:
  panels: ["map"]
  query: '?r=location_epicenter&c=location_epicenter&legend=open'
  heightMultiplier: 0.6
```
**Reconstructed transmission routes between Health Zones**
Demes (circles) represent sequenced genomes from different Health Zones (DRC) or Districts (Uganda).
Different color palettes are used for the different regions.
Ituri spans a blue-to-orange rainbow, Haut-Uele uses purples, Nord-Kivu uses pinks, other DRC provinces get browns and Uganda gets reds.
We have grouped together the Bunia, Mongbwalu and Rwampara zones (all Ituri) for this analysis and they form the large teal circle.
Hovering over demes will show the deme name and sequence counts.
Analysis from Nextstrain's phylogenetic analysis[^build].

Clicking the following buttons will restrict the temporal range
:trigger[entire outbreak (default)]{target=fig:auspice-map update='{"dateMin":null,        "dateMax":null}'}
,
:trigger[prior to June]{target=fig:auspice-map   update='{"dateMin":null,        "dateMax":"2026-06-01"}'}
,
:trigger[july - Sept]{target=fig:auspice-map     update='{"dateMin":"2026-06-01","dateMax":"2026-10-01"}'}
,
:trigger[October onwards]{target=fig:auspice-map     update='{"dateMin":"2026-10-01","dateMax":null}'}

:::


## Lineages partition the phylogeny

> TODO XXX - this tree was generated from the `bdbv-lineages` branch and committed to the nextstrain.org repo. I expect that PR to be merged shortly, so the JSON can be removed from this repo and the `data.main` value in the figure YAML changed to be a nextstrain.org URL like the other figures.

Lineage A (blue) is the basal lineage and includes samples from Ituri, the early jumps into Nord-Kivu and all the Ugandan sequences.
Lineage A.1 (green) is also mostly observed in Ituri and has been spreading since early in the outbreak.
Lineage A.2 and A.2.1 are more recent; A.2 corresponds to the westward movement into Nia Nia (Ituri) and beyond. A.2.1 is a small subclade which includes the cases samples in Nigeria and Kenya.

:::figure{#fig:auspice-tree max-width=86vw}
```yaml gazette
component: auspice.js
stylesheet: auspice.css
standalone: true
data:
  main: lineages.json
opts:
  panels: ["tree", "map"]
  query: '?c=lineage&legend=open&r=location_reconstructed&showBranchLabels=all'
  heightMultiplier: 0.8
```
**Lineages correspond to geography**
Default map demes represent Health Zone / District (as per [@fig:auspice-map]).
Click to show :trigger[Countries]{target=fig:auspice-tree update='{"geoResolution":"country"}'} or :trigger[reset to Health Zones]{target=fig:auspice-tree update='{"geoResolution":"location_reconstructed"}'}
:::



## Sequences vs cases


> TODO XXX - the case data is taken from [^INRB-UMIE] but this results in the initial case dates coming _after_ the earliest genome sampling dates.
  I presume that this is because it took a while for the cases to be confirmed and it's the confirmation date we're tracking, but this needs to be double checked.


Sequencing rates have differed across DRC provinces (see following table).
Ituri, the putative epicenter province has had almost $$1/4$$ genomes sequenced however sequencing rates in other provinces are much lower.

| Province   |   Health Zones |   Confirmed Cases |   Genomes |   Genomes per case |   $$r^2$$ |
|:-----------|---------|---------|-------------|--------------------|------|
| Ituri      |      28 |    8,830 |        1,943 |            0.24449 | 0.9  |
| Nord-Kivu  |      18 |    4,399 |          12 |            0.00241 | 0.62 |
| Haut-Uele  |       8 |     618 |          83 |            0.13759 | 0.85 |



:::figure{#fig:seqs-vs-cases max-width=66vw}
```yaml gazette
image: seqs-vs-cases.png
```
**Sequenced cases per Health Zone.**
Right hand panel is a zoomed-in version of the left hand panel, which includes all available data.
Cumulative confirmed cases accumulated from INRB-UMIE[^INRB-UMIE]), sequenced genomes from Pathoplexus via Nextstrain's BDBV workflow[^nextstrain-ebola].
Data limited to cases/sequences from the DRC.
:::

At the country level, sampling of sequences in the DRC has matched confirmed cases well ([@fig:seq-lags]), however sequence availability across three main provinces has differed markedly.
Confirmed cases in Nord-Kivu have been rising near-exponentially in recent months however no new genomes have been sampled since early June ([@fig:seq-lags]).

There are also large gaps between sequencing sampling time (light blue) and release date (dark blue), i.e. the date when data is made available for analyses such as these.
Notably, all of the Haut-Uele genomes were only made available in Early November.

:::figure{#fig:seq-lags max-width=66vw}
```yaml gazette
image: lags.png
```
**Sequence availability lags sampling case reporting.**
:::



## ADAR edits

Signs of ADAR editing have been previously noted in this outbreak[^virological-phylo-and-evolution].
ADAR is a within-host immune defense system which results in deamination of double stranded RNA.
This ultimately results in a short run of multiple T to C mutations in the Orthoebolavirus genome.
Because these mutations are host-driven rather than de-novo accumulation during viral replication they do not conform to a molecular clock and thus affect our ability to construct temporal trees.

Our analyses[^nextstrain-ebola] attempt to detect these in a phylogeny-aware approach by finding branches with at least 3 T to C mutations in a 200bp window.
Such runs of putative ADAR-edits are removed from the alignment used for the final temporal tree refinement and for reconstruction of geographic movement.
Importantly, these ADAR mutations are still annotated on branches within Auspice.

We find that around 10% of samples have signatures of ADAR hyper-mutation, and that such mutations are commonly transmitted and are thus not strongly selected against.
Masking of these mutations improves the observed clock signal in samples and improves our ability to temporally resolve the phylogeny.

:::figure{#fig:adar}
```yaml gazette
component: auspice.js
stylesheet: auspice.css
standalone: true
data:
  main: https://nextstrain.org/ebola/bdbv-drc-uganda-2026@2026-12-31
opts:
  panels: ["tree"]
  query: '?c=adar_clusters&d=tree&f_adar_status=detected&focus=selected&p=full&r=country&showBranchLabels=all'
  heightMultiplier: 1.9
```
**Samples with ADAR mutations detected**
are coloured according to the specific set (cluster) of ADAR mutations identified.
The :trigger[default view]{target=fig:adar update='{"focus":true}'} focuses on those sequences where signatures of ADAR hyper-mutation has been detected;
:trigger[click to view the entire tree]{target=fig:adar update='{"focus":false}'}
:::






[^INRB-UMIE]: [INRB-UMIE/Ebola_DRC_2026 GitHub repo](https://github.com/INRB-UMIE/Ebola_DRC_2026)

[^nextstrain-ebola]: [nextstrain/ebola workflow (GitHub)](https://github.com/nextstrain/ebola)

[^build]: Nextstrain BDBV outbreak build as of 2026-12-31.
Available at [nextstrain.org/ebola/bdbv-drc-uganda-2026@2026-12-31](https://nextstrain.org/ebola/bdbv-drc-uganda-2026@2026-12-31).
Made using the [nextstrain/ebola](https://github.com/nextstrain/ebola) ingest & phylogenetic workflows.
You can see the latest (most up-to-date) analysis at [nextstrain.org/ebola/bdbv-drc-uganda-2026](https://nextstrain.org/ebola/bdbv-drc-uganda-2026).

[^virological-phylo-and-evolution]: https://virological.org/t/phylodynamics-and-evolution-of-the-2026-bundibugyo-virus-circulating-in-the-democratic-republic-of-the-congo-insights-from-a-100-day-window-of-genomic-sequencing/1046