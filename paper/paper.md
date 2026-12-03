---
title: 'BioHackEU26: Open Pathway Maps: Scalable and FAIR Visualisation of Metabolic Networks'
tags: [Metabolic Pathways, Biochemical Reactions, Visualization, Graph Layouts]

---

---
title: 'BioHackEU26: Open Pathway Maps: Scalable and FAIR Visualisation of Metabolic Networks'
title_short: 'BioHackEU26 #22: Metabolic Pathway Visualisation'
tags:
  - Metabolic Pathways
  - Biochemical Reactions
  - Visualization
  - Graph Layouts
authors:
  - name: Carissa Bleker
    orcid: 0000-0003-1617-7145
    affiliation: 1
  - name: Aglaia Kakoulidou
    orcid: 0009-0003-2066-7208
    affiliation: 2
  - name: Axel von Kamp
    orcid: 0000-0002-2956-7815
    affiliation: 3
  - name: Julia Koblitz
    orcid: 0000-0002-7260-2129
    affiliation: 4, 5
    role: Conceptualization, Writing – review & editing
  - name: Sébastien Moretti
    affiliation: 6
    orcid: 0000-0003-3947-488X
    role: Conceptualization, Writing – review & editing
  - name: Jadzia Murphy
    orcid: 0009-0009-4277-0306
    affiliation: 7
  - name: Sergej Praček
    orcid: 0009-0003-8487-496X
    affiliation: 1, 8
  - name: Soroush Sehat
    orcid: 0009-0002-6272-9027
    affiliation: 9
  - name: Takeyuki Tamura
    orcid: 0000-0003-1596-901X
    affiliation: 10
  - name: Anja Tietz
    orcid: 0009-0007-5696-1213
    affiliation: 4
  - name: Lohith Venkatachala
    orcid: 0009-0003-5420-7306
    affiliation: 11
  - name: Ziwei Yang
    orcid: 0000-0001-9846-840X
    affiliation: 10
affiliations:
  - name: National Institute of Biology, Ljubljana, Slovenia
    ror: 03s5t0r17
    index: 1
  - name: Evotec SE, Germany
    index: 2
  - name: Max Planck Institute Magdeburg, Germany
    ror: 030h7k016
    index: 3
  - name: Leibniz Institute DSMZ – German Collection of Microorganisms and Cell Cultures, Germany
    ror: 02tyer376
    index: 4
  - name: OSIRIS Solutions GmbH, Germany
    index: 5
  - name: SIB Swiss Institute of Bioinformatics, Vital-IT group, Lausanne, Switzerland
    ror: 002n09z45
    index: 6
  - name: Digital Metabolic Twin Centre, University of Galway, Ireland
    ror: 03bea9k73
    index: 7
  - name: Jožef Stefan International Postgraduate School, Slovenia
    ror: 01hdkb925
    index: 8
  - name: Department of Molecular Biology and Genetics, Biruni University, Istanbul, Türkiye
    ror: 01nkhmn89
    index: 9
  - name: Bioinformatics Center, Institute for Chemical Research, Kyoto University, Japan
    ror: 0349bbg69
    index: 10
  - name: University of Glasgow, UK
    ror: 00vtgdb53
    index: 11
date: 11 November 2026
cito-bibliography: paper.bib
event: BH26EU
biohackathon_name: "BioHackathon Europe 2026"
biohackathon_url:   "https://biohackathon-europe.org/"
biohackathon_location: "Barcelona, Spain, 2026"
group: Project 22
# URL to project git repo --- should contain the actual paper.md:
git_url: https://github.com/elixir2026-project22/
# This is the short authors description that is used at the
# bottom of the generated paper (typically the first two authors):
authors_short: Bleker, C. \emph{et al.}
---


# Abstract

# Introduction
The behavior of biological systems emerges from complex interactions between biomolecules. Metabolites in particular are closest to the phenotype as changes in gene expression or protein levels are eventually reflected in the metabolome, making them an invaluable resource in omics analyses [@citesForInformation:Patti2012]. Pathway maps place such data in their biological context, by showing measured changes directly on the reactions and metabolites they affect. For metabolic pathways, two-dimensional representations have been the universal view used across disciplines [@citesForInformation:King2015]. Drawing such maps by hand is time-consuming and does not scale to genome-scale models, while fully automatic layouts often result in maps that are cluttered and difficult to read [@citesAsEvidence:Bourqui2007].

There is a plethora of available resources on metabolic pathways. BRENDA is the most comprehensive database combining  enzyme and ligand information with curated metabolic pathways maps [@citesForInformation:BRENDA2026], whereas Escher maps are hand-drawn and based on genome-scale metabolic models [@citesForInformation:King2015]. Furthermore, Reactome employs a consistent data model and expert curators draw the pathway schemas in the Systems Biology Graphical Notation (SBGN) [@citesForInformation:Milacic2024; @citesAsAuthority:LeNovere2009]. Together, these resources provide both pathway content and curated reference layouts against which automatically generated maps can be compared. However, there is no agreed measurable definition of what makes a metabolic map readable, so automatic layout methods cannot be compared systematically.

Openness matters as much as readability. Some pathway resources restrict reuse through their licences (e.g. KEGG), and layouts are stored in competing, often tool-specific formats [@citesAsEvidence:Hoksza2020; @citesAsEvidence:Heydarabadipour2025]. FAIR maps [@citesAsAuthority:Wilkinson2016] in open standard formats such as SBML Layout and SBGN-ML can instead be reused, compared and linked to omics data.

The aim of this project was to define a set of rules that make a metabolic map readable, to convert them into a series of measureable metrics and to use them for benchmarking automatic layouts against hand-drawn maps. Additionally, these rules could serve as a foundation for generating comparable views of metabolic pathways across different databases. We also developed open tools, that generate, annotate, merge and score such layouts.

Beyond readability, the tools address further practical gaps: most models cannot be visualised without manual drawing, curated pathway maps are rarely integrated into larger networks, and reactions often lack the EC numbers needed to link maps and models to enzyme resources such as BRENDA.

# Methods

## Pathway data

The benchmark uses 48 models in six sets (Table \ref{tab:pathways}). The full list of inputs, with their sources and licences, is given in the benchmark configuration file (see Code and data availability). Small curated pathways were the main input for testing layouts: eight metabolic pathways BRENDA [@usesDataFrom:BRENDA2026], 11 Escher maps of inborn metabolic disorders [@usesDataFrom:@Brunk2018]  drawn on Recon3D for the Virtual Metabolic Human (VMH) [@Noronha2019], 22 maps from the Metabolism Regulation gallery [@usesDataFrom@Balaur2026], and the Reactome pathway R-HSA-77289, mitochondrial fatty acid beta-oxidation [@usesDataFrom:Milacic2024]. They were complemented by two larger pathways from the Stress Knowledge Map (jasmonate and salicylic acid pathways) [@usesDataFrom:Bleker2024] and four genome-scale and core models. E. coli core [@usesDataFrom:Orth2010], iCH360 [@usesDataFrom:Corrao2025], iML1515 [@usesDataFrom:Monk2017], obtained from BiGG Models [@usesDataFrom:King2016] or the model's own repository, and a Mycoplasma genitalium model from The SEED [@usesDataFrom:Seaver2021]. For four of the sets, a hand-drawn layout serves as the reference: the gallery's SBGN-ML map, the Escher map itself, the pathway as drawn in BRENDA's curated pathway maps, and Reactome's diagram, stored as the model's own SBML Layout.

Table: Pathways used to test layouts \label{tab:pathways}

| Set | Pathways | Models | Size (species, reactions) | Source |
| --- | --- | --- | --- | --- |
| BRENDA pathways | Citric acid cycle, Urea cycle, Pentose phosphate pathway, Entner–Doudoroff pathway, Coenzyme A metabolism, Glutamate and glutamine metabolism, Purine metabolism | 8 | 13–102, 5–103 | \[@usesDataFrom:BRENDA2026\] |
| Inborn metabolic disorders (IMD maps) | branched chain amino acids, glutamate and aspartate, lysine hydroxylysine tryptophan metabolism, ornithine proline oxalate metabolism, phenylalanine and tyrosine metabolism, serine metabolism, sulfur amino acids, urea cycle, glycolysis, pentose metabolism, pyruvate metabolism and the krebs cycle | 11 | 15–54, 5–22  | \[@usesDataFrom:Noronha2019\] |
| Metabolism Regulation gallery | F001-glycolysis, F001-glycolysis-cardiac, F002-eicosanoids, F003-mevalonate, F004-glycogen-liver, F004-glycogen-muscle, F005-srebp, F006-acly, F007-inos, F008-enos, F009-phosphoinositides, F012-camp, F014-carnitine, F015-tag, F018-estrogen, F019-glutaminase, F020-pyrimidine, F021-ureacycle, F022-bcaa, F023-pdh, F025-nnos, F100-aspirin | 22 | 10–58, 2–26 | \[@usesDataFrom:Balaur2026\] |
| Reactome | Mitochondrial fatty acid beta-oxidation (R-HSA-77289) | 1 | 101, 47 | \[@usesDataFrom:Milacic2024\] |
| Stress Knowledge Map | Jasmonate (JA) signalling, Salicylic acid (SA) signalling | 2 | 117–193, 82–159 | \[@usesDataFrom:Bleker2024\] |
| Genome-scale and core models | E. coli core, iCH360, *Mycoplasma*, iML1515 | 4 | 72–1877, 95–2712 | \[@usesDataFrom:King2016; @usesDataFrom:Orth2010; @usesDataFrom:Corrao2025; @usesDataFrom:Monk2017; @usesDataFrom:Seaver2021\] |

*Licences: Metabolism Regulation gallery, BRENDA maps and Reactome diagrams CC BY 4.0 (Reactome data CC0); Stress Knowledge Map CC BY-NC 4.0; BiGG Models for educational, research and non-profit use; iCH360 MIT; the licence of the Mycoplasma genitalium model (The SEED, 2013 version) is not stated. The IMD maps were drawn by Jadzia Murphy on Recon3D for the VMH and are shown with permission, not for reuse; the stated ones are published in the VMH.*


## Choice of exchange format
We chose SBML as the common format for pathway models and their layouts. All pathways in the shared data repository are stored as SBML, so every layout tool starts from the same input. Layouts are written with the SBML Layout and Render packages, which keep positions and graphical styling in the same file as the model and link each visual element explicitly to its model component; among the available standards, this combination keeps layouts exchangeable between tools, reproducible and extensible [@citesAsAuthority:Gauges2006].

## Rule development
The group developed a catalogue of layout rules through discussions among systems biologists in the project group, a review of published example maps, and input from BioHackathon participants gathered at the poster session. The rules were then refined by implementing them in the layout tools and reviewing the resulting maps. Rules that can be measured on a single map were then translated into metrics with pass and fail thresholds (see From rules to metrics). The resulting rules are presented in Results.

## From rules to metrics
Each rule that can be measured on a single map was translated into a metric (Table \ref{tab:rules}). A metric scores 100 at its pass threshold and 0 at its fail threshold, and hard rules count twice in the combined score. The thresholds are first proposals for the group to tune. Tool-level rules, such as reproducibility, cannot be measured on a single map; layout-benchmark checks reproducibility separately. The measurements are also implemented in the browser-based Pathway Layout Scorer.


## Layout Benchmarking

To compare layouts systematically, we developed layout-benchmark (see Results). Every model is laid out by every algorithm, drawn in the same way and shown next to a hand-drawn reference layout where one exists; reference layouts are available for four of the six model sets (Table \ref{tab:pathways}). The benchmark currently compares node coordinates only; edges are not routed.

The benchmark compares 39 layouts from twelve families (Table \ref{tab:layouts}): the project's own generators (described in Results), existing pathway layout tools and general-purpose graph layouts.

The layout algorithms are also used by layout-benchmark-big-maps, which draws large maps by grouping species and reactions first (see Results).

Table:  Layout families and algorithms compared in the benchmark \label{tab:layouts}

| Family | Origin | Algorithms |
| --- | --- | --- |
| [automatic\_layout\_following\_our\_rules](https://github.com/elixir2026-project22/automatic_layout_following_our_rules) (proj22-rules) | Project 22 | The project's layout rules: cycles as rings, pathways as layered backbones, cofactors written inside the reaction box (whole model in one drawing); developed from the project's earlier script sbml\_pathway\_layout.py |
| [small-pathway-layout](https://github.com/elixir2026-project22/small-pathway-layout) | Project 22 | Pathway-sized maps (up to 150 reactions): a main line (a known pathway such as glycolysis, else the longest chain) with branches off it, curated cycles (TCA, urea, methionine, Calvin, glyoxylate) as rings, main metabolites and cofactors from the source's annotations, cofactors as clones |
| [sbml2map](https://github.com/elixir2026-project22/sbml2map) | Project 22 | Constraint-based, on a grid (an exact optimisation with a time limit; heuristic placement on large models) |
| [ecmapper](https://github.com/elixir2026-project22/ecmapper/blob/main/DRAFT_MAP.md) (ecmapper-brenda, -packed) | Project 22 | Draft maps from the BRENDA pathway map, matched by EC number: the subsystems arranged with few crossing links, or packed without them |
| [MetaCarto](https://github.com/forxhunter/MetaCarto) | Existing pathway layout tool | Constructive layout of metabolic maps (whole-model canvas) |
| [SBMLNetwork](https://github.com/sys-bio/SBMLNetwork) | Existing pathway layout tool | Its automatic layout |
| [cytoscape.js](https://js.cytoscape.org/) | General graph layout | fCoSE and CoSE-Bilkent (also with compartments as groups: reactions are placed in the compartment of their reactants and products, or their SBML Level 3 compartment where set; transports stay between), CoSE, cola, dagre, klay, ELK (layered, stress, force, mrtree) |
| [Sigma.js](https://www.sigmajs.org/) / [graphology](https://graphology.github.io/) | General graph layout | ForceAtlas2, the layout Sigma.js uses (from graphology, with its inferred settings, 500 iterations), alone and followed by noverlap (overlap removal, with our node sizes) |
| [Reagraph](https://reagraph.dev/) | General graph layout | Its force-directed layout (forceDirected2d, d3-force), alone and with nodes grouped by compartment (its clusterAttribute: species by compartment, reactions as for cytoscape.js's compartment layouts); it draws no compartment boxes |
| [Graphviz](https://www.graphviz.org/) | General graph layout | dot, neato, fdp, sfdp, twopi, circo |
| [igraph](https://igraph.org/) | General graph layout | Fruchterman–Reingold, Kamada–Kawai, DrL, graphopt, LGL, MDS, Sugiyama |
| [networkx](https://networkx.org/) | General graph layout | spring, Kamada–Kawai, spectral |

The project team also tested existing viewers that display and edit pathway maps. Cytoscape offers many layout options and publication-ready figures but needs plugins, and its web version cannot read SBML; CellDesigner is outdated and no longer maintained; SBMLNetwork reads SBML natively and renders maps in SBGN style. Of these, SBMLNetwork's automatic layout is included in the benchmark.
Of the existing pathway layout tools, MetaCarto gave a fast first approximation but showed display bugs, drew no compartments or modifiers and was hard to install on macOS, and SBMLNetwork's automatic layout uses Bézier edges that can over-curve.
No existing tool met the hard rules on its own, especially cofactor clones, cycle shapes, reproducibility and reuse of earlier layouts, which motivated the new generators and the scoring tools.



# Results
The project produced a catalogue of layout rules and eight open tools: four generate layouts, one adds enzyme annotations, two evaluate layouts and one and one both lays out and evaluates large maps. An additional tool, MergingEscher, integrates existing maps but is not yet publicly released.

## Layout rules

The group agreed on eleven hard rules, four soft rules and four proposed conventions for arranging subsystems (Table \ref{tab:rules}). Rules that can be measured on a single map are scored by the Pathway Layout Scorer. Tool-level rules, such as reproducibility, reuse of fixed positions, versioning and interoperable output, are addressed by the layout generators; small-pathway-layout, for example, produces reproducible, incremental layouts. Maps should use the standard SBGN shapes for entity types [@citesAsAuthority:LeNovere2009]. Whether maps should also be interactive was left open, as were the conventions for arranging subsystems.

Table : Layout rules and the criteria used to check them \label{tab:rules}

| Rule | Type | Description | How it is checked |
| --- | --- | --- | --- |
| Cycles drawn as cycles | Hard | Cyclic pathways, such as the TCA or urea cycle, form a circle | Scorer: circle fit of the largest cycle × consistency of direction (cycles of 4+ metabolites); pass ≥ 0.8, fail ≤ 0.5 |
| Cofactors as clones | Hard | Currency metabolites (ATP, NAD(H), H₂O, CoA, …) are drawn as local copies at each reaction, not as one shared hub | Scorer: cofactors drawn once but connected to more than one reaction; pass 0, fail ≥ 3 |
| No crossings | Hard | Lines do not cross each other | Scorer: line crossings per line; pass ≤ 0.02, fail ≥ 0.3 |
| Consistent placement around reactions | Hard | Substrates and products sit on opposite sides of a reaction | Scorer: share of reactions with substrates and products at least 120° apart; pass ≥ 80%, fail ≤ 50% |
| Aspect ratio | Hard | The map fits a target shape, more horizontal or more vertical | Scorer: width ÷ height of the map; pass 0.5–2, fail < 0.25 or > 4 |
| Reproducibility | Hard | The same input gives the same layout, including the same cycle direction | Tool-level; checked in the benchmark (same seed, same drawing) |
| Fixed positions kept in a new layout | Hard | Pinned nodes or a previous layout stay in place when a layout is updated | Tool-level; not scored |
| Fixed positions for labels | Hard | Labels keep their place | Not scored |
| Graph and layout versioning | Hard | The source release and layout version are recorded | Tool-level; not scored |
| Node and arrow weighting | Hard | The main flow is visually stronger than side reactions and cofactor lines | Not scored |
| Interoperable output | Hard | The layout opens and can be edited in other tools | Tool-level; not scored |
| Avoid long lines | Soft | Lines are short and similar in length | Scorer: longest line ÷ median line length; pass ≤ 6×, fail ≥ 15× |
| Avoid bends | Soft | Lines are straight | Scorer: average bend points per line; pass ≤ 0.5, fail ≥ 2 |
| Density | Soft | The map is neither too crowded nor too empty | Scorer: share of the map's area covered by nodes; pass 5–30%, fail < 2% or > 50% |
| Avoid overlapping nodes | Soft | Nodes do not sit on top of each other | Scorer: pairs of nodes whose boxes overlap (compartments not counted); pass 0, fail ≥ 5 |
| Glycolysis above the TCA cycle | Subsystem convention (open) | Glycolysis is drawn above the TCA cycle | Not scored |
| Pentose phosphate pathway right of glycolysis | Subsystem convention (open) | The pentose phosphate pathway is drawn to the right of glycolysis | Not scored |
| Anaplerotic reactions on the left | Subsystem convention (open) | Anaplerotic reactions connecting the TCA cycle and glycolysis are drawn on the left | Not scored |
| Exchange reactions at the end | Subsystem convention (open) | Exchange reactions are drawn at the end of the process, for each split part | Not scored |


## Overview of the tools

Table: Developed tools

| Tool | Role | Input | Main output |
| --- | --- | --- | --- |
| ecmapper/draft_map | Annotation/(Semi-)automatic layout/Exploration of AI-assisted layout | SBML model | EC numbers per reaction, with provenance, as a step towards BRENDA |
| small-pathway-layout | Layout generation&#32; | SBML model | SBML Layout, SVG, Escher map; simple or SBGN style |
| sbml2map | Layout generation | SBML model, optional flux sampling | Grid-based Escher map, SVG, SBML Layout |
| Open Meta Maps | Layout generation (genome scale) | SBML or COBRA/BiGG JSON GEM | Complete editable map: SVG, PNG, Escher, SBGN-ML, SBML Layout, CellDesigner |
| Pathway Layout Scorer | Evaluation | SBGN-ML, SBML Layout, CellDesigner, Escher | 0 to 100 score per rule and overall, in the browser |
| layout-benchmark | Evaluation | SBML models, reference layouts | Side-by-side drawings and metric tables for 39 layouts on 48 models ([report](https://elixir2026-project22.github.io/layout-benchmark/)) |
| automatic\_layout\_following\_our\_rules | Layout generation (rule-checked) | Any SBML model; or a saved layout | Rule-compliant graph layout: SVG/PNG, reusable layout JSON, SBML Layout, Escher |
| layout-benchmark-big-maps | Layout and evaluation (large maps) | Large SBML models | Grouped layouts (288 drawings); scores for eight grouping strategies |
| MergingEscher (not yet public) | Map integration | Escher JSON maps, optional COBRA JSON model (e.g. Recon3D) | One merged Escher map plus connectivity and layout reports |

## How the tools fit together
The tools form a pipeline from data to scored, comparable maps (Figure \ref{fig:tools}).
```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TB
    %% Data inputs
    models["<b>Pathway models and maps</b><br/>48 SBML models from six sources"]
    refs["<b>Hand-drawn reference layouts</b>"]
    models -. available for 4 of 6 sets .- refs

    %% Layout generators
    subgraph generators["Layout generators"]
        direction TB
        spl["<b>small-pathway-layout</b><br/>textbook style, cycles"]
        s2m["<b>sbml2map</b><br/>grid, flux-aware routes"]
        omm["<b>Open Meta Maps</b><br/>whole GEM via curated Atlas"]
        alr["<b>automatic_layout_following_our_rules</b><br/>rings, straight backbones"]
    end

    %% Large maps: layout and evaluation in one tool
    subgraph largemaps["Layout and evaluation of large maps"]
        big["<b>layout-benchmark-big-maps</b><br/>grouping, then joining;<br/>scores groupings with 27 own rules"]
    end

    %% Annotation and integration
    subgraph annotation["Annotation and integration"]
        direction TB
        ecm["<b>ecmapper</b><br/>EC numbers; draft maps<br/>from the BRENDA pathway map"]
        merging["<b>MergingEscher</b><br/>merges shared metabolites<br/><i>not yet public</i>"]
    end

    out["<b>Automatically&nbsp;generated pathway maps</b><br/>SBML Layout, Escher JSON, SVG"]

    %% Rules and evaluation
    rules["<b>Layout rules</b><br/>11 hard, 4 soft rules<br/>4 subsystem conventions"]
    subgraph evaluation["Layout evaluation"]
        direction LR
        scorer["<b>Pathway Layout Scorer</b><br/>0 to 100 per rule, in the browser"]
        bench["<b>layout-benchmark</b><br/>39 layouts on 48 models"]
        scorer -- combined score --> bench
    end

    %% Connections
    models --> generators
    models --> annotation
    generators --> out
    annotation --> out
    rules --> generators
    rules --> evaluation
    out --> evaluation
    refs -- similarity --> evaluation
    models --> largemaps
```

![**How the tools fit together.** The layout generators draw new maps from a model, MergingEscher joins existing hand-drawn maps, and ecmapper adds enzyme annotations and draft maps from the BRENDA pathway map. Because most tools write SBML Layout and Escher JSON, the scorer and the benchmark can compare their maps on equal terms. For large maps, layout-benchmark-big-maps first groups species and reactions and then lays out each group.](https://hackmd.io/_uploads/S18p8t6J7g.png){#fig:tools}

## Layout generators

### sbml2map
sbml2map is a Python-based tool that uses constraint-based approach to place metabolites and reactions on a grid. Cofactors and inorganic compounds can be duplicated and placed outside the grid. Edges are drawn horizontally or vertically, with right-angle bends. Exchange reactions are placed on the outermost grid.

Important pathways, such as glycolysis and the TCA cycle, are shown in red. The TCA cycle can be drawn clockwise as either a circle or a rectangle. There is also an option to prioritize edges and display only a specified percentage of them. Each exchange reaction has an orange path connecting it to an important pathway shown in red. Currently, sbml2map minimizes the total length of these orange paths.

The main challenge is that finding a layout that satisfies all constraints while optimizing the objective function can take a long time. This is especially difficult when laying out and routing a genome-scale map all at once. During the BioHackathon, we had to prioritize the constraints and generate the map step by step to obtain results quickly.

If we allow more computation time and generate the whole map while satisfying all constraints at once, we are likely to obtain a higher-scoring layout. This is an important direction for future work.

### Open Meta Maps
Open Meta Maps is a Python tool that converts a genome-scale metabolic model into a complete, editable map. Rather than building the layout from scratch, it reuses hand-drawn geometry from an Atlas of 5,310 curated pathway structures extracted from 1,405 openly licensed community maps.

Reactions are matched to Atlas structures using canonical identifiers (BiGG, MetaNetX, Rhea) and names. Matched structures are translated but never deformed; unmatched reactions are placed between their substrates and products, cofactors are drawn as local copies, and exchange reactions are positioned at the periphery.

Every reaction and metabolite is retained, with stoichiometry preserved. Layouts are deterministic, and after a model edit the previous layout can be reused, so curated regions remain fixed while only new reactions need to be added.

The main challenge is placing unmatched reactions while avoiding long edges and crossings. Models with up to 3,000 reactions are drawn as a single map; larger models are shown as views of about 50 reactions. Improving this placement remains an important direction for future work.

## Annotation and map integration

## Layout evaluation

## Layout and evaluation of large maps

### layout-benchmark: comparing layout algorithms
We built an open, reproducible benchmark of automatic layouts for metabolic pathway maps ([layout-benchmark](https://github.com/elixir2026-project22/layout-benchmark), report: <https://elixir2026-project22.github.io/layout-benchmark/>). It lays out 48 models from six open sources (the metabolismregulation gallery, BRENDA pathways, Reactome, inborn metabolic disorder maps, the Stress Knowledge Map and
genome-scale models) with 39 layouts: general graph-drawing libraries (Graphviz, igraph, networkx, cytoscape.js,
Sigma.js/graphology, Reagraph), the SBML-aware SBMLNetwork, and pathway-specific tools, including the project's own
(sbml2map, ecmapper, small-pathway-layout and automatic_layout_following_our_rules). Every drawing is scored on the project's layout rules (as defined by the project's pathway layout scorer, whose combined score we report), on general graph-drawing metrics (gdMetriX), on its similarity to a hand-drawn reference where one exists, and on whether the same seed gives the same drawing (reproducibility). As expected, tools built around the project's rules scored highest (median combined scores of 88 and 83, against 44–72 for general graph layouts), and the reproducibility check led to fixes in several layouts.

## Rules in practice

**Reproducibility.** A map that changes between runs cannot be curated, versioned or compared between releases. The benchmark lays out every model twice with the same seed and compares the two drawings directly. The comparison with a reference layout cannot check this, because it ignores rotation and mirroring, so a cycle drawn the other way round would go unnoticed. During the week the check found three causes of non-reproducible drawings, all since fixed: Graphviz fdp depended on the state of the process that had read the SBML file, the ForceAtlas2 layouts’ random start did not receive the seed, and MetaCarto’s map depended on Python’s per-process hash order. A second check lays out each model once per seed (`layout-benchmark reproducibility --seeds`). On the 22 gallery models with seeds 0–4, 16 of the 32 built-in layouts gave the same drawing for every seed (one of them, ELK force, only because the seed is not passed on), while force-directed layouts such as Graphviz neato and fdp, igraph Fruchterman–Reingold, cytoscape CoSE and ForceAtlas2 changed with the seed: for these, a map is reproducible only if its seed is recorded.

## Input and output formats
The layout generators read SBML models; Open Meta Maps also reads COBRA and BiGG JSON models, ecmapper works on cobrapy models, and MergingEscher combines Escher maps. Every generator writes SBML with the Layout package and Escher JSON, together with SVG images, and the Pathway Layout Scorer reads both of these formats as well as SBGN-ML and CellDesigner SBML. Maps from all tools can therefore be scored and compared on equal terms, and tools that keep the original SBML identifiers, such as small-pathway-layout and Open Meta Maps, also allow the same map to be compared across tools.

# Discussion

The benchmark turns the project's layout rules into a shared, executable yardstick: new tools and new rule definitions
can be compared on the same models, and the results feed back into the tools (issues and fixes upstream). Tools differ
in what they draw: the pathway-specific ones leave out modifiers, protons or exchange reactions by design. The benchmark therefore scores each drawing as shown and reports how much of the model it
covers. It also shows where automatic layout still falls short. Most layouts don't take compartments into account,
or only group nodes by compartment without drawing them, so the compartment checks apply to few drawings. No tool
tested draws genome-scale models as one readable map within 15 minutes, and only some models have a reference map to
compare against. Next steps are layouts written back as SBML Layout
and Render so the maps can be reused in standard tools.

## Acknowledgements

This work was performed during the ELIXIR BioHackathon Europe 2026, organized by ELIXIR in November 2026. We thank Mihail Anton for his active support and advices. We also thank all people we met during the BioHackathon, remotely or face to face, for fruitful discussions, and the ELIXIR BioHackathon team for their dedicated time.

# References






### Contributor Role Taxonomy

A last feature since is minimal support for the Contributor Role Taxonomy (CRediT). You
can specify the role of authors in writing the report with the `role:` field. However,
the authors are responsible for selection the right terms from [CRediT](https://credit.niso.org/).
An example looks like this:

```yaml
authors:
  - name: First Author
    affiliation: 1
    orcid: 0000-0000-0000-0000
    role: Conceptualization, Writing – review & editing
```

### A full examples

A full example then has this structure:

```yaml
authors:
  - name: First Author
    affiliation: 1
    role: Writing – original draft
  - name: Last Author
    orcid: 0000-0000-0000-0000
    affiliation: 2
    role: Conceptualization, Writing – review & editing
affiliations:
  - name: First Affiliation
    index: 1
  - name: ELIXIR Europe
    ror: 044rwnt51
    index: 2
```

# Formatting

This document use Markdown and you can look at [this tutorial](https://www.markdowntutorial.com/).

## Subsection level 2

Please keep sections to a maximum of only two levels.

## Tables

Tables can be added in the following way, though alternatives are possible:

```markdown
Table: Note that table caption is automatically numbered and should be
given before the table itself.

| Header 1 | Header 2 |
| -------- | -------- |
| item 1 | item 2 |
| item 3 | item 4 |
```

This gives:

Table: Note that table caption is automatically numbered and should be
given before the table itself.

| Header 1 | Header 2 |
| -------- | -------- |
| item 1 | item 2 |
| item 3 | item 4 |

## Figures

A figure is added with:

```markdown
![Caption for BioHackrXiv logo figure](./biohackrxiv.png)
```

This gives:

![Caption for BioHackrXiv logo figure \label{figureCode}](./biohackrxiv.png)

Figures can be scaled by adding the width or height to the Markdown like this:

```markdown
![Caption for BioHackrXiv logo figure](./biohackrxiv.png){ width=50px }
```

You can add cross references to figures by adding a LaTeX `\label{figureCode}` to
the label of the Markdown figure and then use `\ref{figureCode}` to cite it:

```markdown
![Caption for BioHackrXiv logo figure \label{figureCode}](./biohackrxiv.png){ width=50px }
```

This way, we can cite Figure \ref{figureCode}.

## Mermaid graphs

[Mermaid](https://mermaid.js.org/) provides a solution to put diagrams in Markdown. BioHackrXiv
added support for this in 2026. This is an example of embedding a graph:

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

# Other main section on your manuscript level 1

Lists can be added with:

1. Item 1
2. Item 2

# Citation Typing Ontology annotation

You can use [CiTO](http://purl.org/spar/cito/2018-02-12) annotations, as explained in [this BioHackathon Europe 2021 write up](https://raw.githubusercontent.com/biohackrxiv/bhxiv-metadata/main/doc/elixir_biohackathon2021/paper.md) and [this CiTO Pilot](https://www.biomedcentral.com/collections/cito).
Using this template, you can cite an article and indicate _why_ you cite that article, for instance DisGeNET-RDF [@citesAsAuthority:Queralt2016].

The syntax in Markdown is as follows: a single intention annotation looks like
`[@usesMethodIn:Krewinkel2017]`; two or more intentions are separated
with colons, like `[@extends:discusses:Nielsen2017Scholia]`. When you cite two
different articles, you use this syntax: `[@citesAsDataSource:Ammar2022ETL; @citesAsDataSource:Arend2022BioHackEU22]`.

Possible CiTO typing annotation include:

* citesAsDataSource: when you point the reader to a source of data which may explain a claim
* usesDataFrom: when you reuse somehow (and elaborate on) the data in the cited entity
* usesMethodIn
* citesAsAuthority
* citesAsEvidence
* citesAsPotentialSolution
* citesAsRecommendedReading
* citesAsRelated
* citesAsSourceDocument
* citesForInformation
* confirms
* documents
* providesDataFor
* obtainsSupportFrom
* discusses
* extends
* agreesWith
* disagreesWith
* updates

There is a general `cites` intention, but this is already implied and should be left out.



# References

```{=latex}
\AtEndDocument{%
```

# Appendices

If you want the Appendix (-ces) to show up after the references, wrap them in
after the header, like done in this Markdown file. Look at the [source](paper.md)
to see the exact structure.

```{=latex}
}
```
