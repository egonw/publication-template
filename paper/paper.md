---
date: 11 November 2026
cito-bibliography: paper.bib
biohackathon_url: 'https://biohackathon-europe.org/'
biohackathon_location: 'Barcelona, Spain, 2026'
tags:
  - Metabolic Pathways
  - Biochemical Reactions
  - Visualisation
  - Graph Layouts
event: BH26EU
group: Project 22
title_short: 'BioHackEU26 #22: Metabolic Pathway Visualisation'
authors_short: 'Bleker, C. \emph{et al.}'
affiliations:
  - name: 'National Institute of Biology, Ljubljana, Slovenia'
    index: '1'
    ror: 03s5t0r17
  - name: 'Evotec SE, Germany'
    index: '2'
  - name: 'Max Planck Institute Magdeburg, Germany'
    index: '3'
    ror: 030h7k016
  - name: >-
      Leibniz Institute DSMZ – German Collection of Microorganisms and Cell
      Cultures, Germany
    index: '4'
    ror: 02tyer376
  - name: 'OSIRIS Solutions GmbH, Germany'
    index: '5'
  - name: >-
      SIB Swiss Institute of Bioinformatics, Vital-IT group, Lausanne,
      Switzerland
    index: '6'
    ror: 002n09z45
  - name: 'Digital Metabolic Twin Centre, University of Galway, Ireland'
    index: '7'
    ror: 03bea9k73
  - name: 'Jožef Stefan International Postgraduate School, Slovenia'
    index: '8'
    ror: 01hdkb925
  - name: >-
      Department of Molecular Biology and Genetics, Biruni University, Istanbul,
      Türkiye
    index: '9'
    ror: 01nkhmn89
  - name: >-
      Bioinformatics Center, Institute for Chemical Research, Kyoto University,
      Japan
    index: '10'
    ror: 0349bbg69
  - name: 'University of Glasgow, UK'
    index: '11'
    ror: 00vtgdb53
authors:
  - name: Carissa Bleker
    affiliation: '1'
    orcid: 0000-0003-1617-7145
  - name: Aglaia Kakoulidou
    affiliation: '2'
    orcid: 0009-0003-2066-7208
  - name: Axel von Kamp
    affiliation: '3'
    orcid: 0000-0002-2956-7815
  - name: Julia Koblitz
    affiliation: '4, 5'
    orcid: 0000-0002-7260-2129
  - name: Sébastien Moretti
    affiliation: '6'
    orcid: 0000-0003-3947-488X
  - name: Jadzia Murphy
    affiliation: '7'
    orcid: 0009-0009-4277-0306
  - name: Sergej Praček
    affiliation: '1, 8'
    orcid: 0009-0003-8487-496X
  - name: Soroush Sehat
    affiliation: '9'
    orcid: 0009-0002-6272-9027
  - name: Takeyuki Tamura
    affiliation: '10'
    orcid: 0000-0003-1596-901X
  - name: Anja Tietz
    affiliation: '4'
    orcid: 0009-0007-5696-1213
  - name: Lohith Venkatachala
    affiliation: '11'
    orcid: 0009-0003-5420-7306
  - name: Ziwei Yang
    affiliation: '10'
    orcid: 0000-0001-9846-840X
git_url: 'https://github.com/elixir2026-project22/'
biohackathon_name: BioHackathon Europe 2026
title: >-
  BioHackEU26: Open Pathway Maps: Scalable and FAIR Visualisation of Metabolic
  Networks
---

Abstract
========

Introduction
============

The behaviour of biological systems emerges from complex interactions between
biomolecules. Metabolism links many of these interactions: genes encode enzymes,
which catalyse the reactions that convert metabolites. Metabolic pathways
therefore connect transcriptomic, proteomic and metabolomic measurements within
a single network. Pathway maps place such data in their biological context, by
showing measured changes directly on the reactions and metabolites they affect.
Metabolic pathways are commonly drawn as two-dimensional maps
[@citesForInformation:King2015], but drawing such maps by hand is time-consuming
and does not scale to genome-scale models, while fully automatic layouts often
result in maps that are cluttered and difficult to read
[@citesAsEvidence:Bourqui2007].

There is a plethora of available resources on metabolic pathways. The best-known
example is KEGG, whose manually curated reference pathway maps link genes,
enzymes and compounds [@citesForInformation:Kanehisa2025]. BRENDA is the most
comprehensive database combining enzyme and ligand information with curated
metabolic pathways maps [@citesForInformation:BRENDA2026], whereas Escher maps
are hand-drawn and based on genome-scale metabolic models
[@citesForInformation:King2015]. Furthermore, Reactome employs a consistent data
model and expert curators draw the pathway schemas in the Systems Biology
Graphical Notation (SBGN) [@citesForInformation:Milacic2024;
@citesAsAuthority:LeNovere2009]. Together, these resources provide both pathway
content and curated reference layouts against which automatically generated maps
can be compared. However, there is no agreed measurable definition of what makes
a metabolic map readable, so automatic layout methods cannot be compared
systematically.

Openness matters as much as readability. Some pathway resources restrict reuse
through their licences (e.g. KEGG), and layouts are stored in competing, often
tool-specific formats [@citesAsEvidence:Hoksza2020;
@citesAsEvidence:Heydarabadipour2025]. FAIR maps
[@citesAsAuthority:Wilkinson2016] in open standard formats such as SBML Layout
and SBGN-ML can instead be reused, compared and linked to omics data.

The aim of this project was to define a set of rules that make a metabolic map
easy for people to read, to convert them into a series of measurable metrics and
to use them for benchmarking automatic layouts against hand-drawn maps.
Additionally, these rules could serve as a foundation for generating comparable
views of metabolic pathways across different databases. We also developed open
tools, that generate, annotate, merge and score such layouts.

Beyond readability, the tools address further practical gaps: most models cannot
be visualised without manual drawing, curated pathway maps are rarely integrated
into larger networks, and reactions often lack the EC numbers needed to link
maps and models to enzyme resources such as BRENDA.

Methods
=======

Pathway data
---------------------------------------------------------------------------------------------------------

The benchmark uses 48 models in six sets (Table \ref{tab:pathways}). The full
list of inputs, with their sources and licences, is given in the benchmark
configuration file (see [Code and data
availability](#sec:code-and-data-availability)). Small curated pathways were the
main input for testing layouts: eight metabolic pathways BRENDA
[@usesDataFrom:BRENDA2026], 11 Escher maps of inborn metabolic disorders
[@usesDataFrom:Brunk2018] drawn on Recon3D for the Virtual Metabolic Human (VMH)
[@usesDataFrom:Noronha2019], 22 maps from the Metabolism Regulation gallery
[@usesDataFrom:Balaur2026], and the Reactome pathway R-HSA-77289, mitochondrial
fatty acid beta-oxidation [@usesDataFrom:Milacic2024]. They were complemented by
two larger pathways from the Stress Knowledge Map (jasmonate and salicylic acid
pathways) [@usesDataFrom:Bleker2024] and four genome-scale and core models. *E.
coli* core [@usesDataFrom:Orth2010], iCH360 [@usesDataFrom:Corrao2025], iML1515
[@usesDataFrom:Monk2017], obtained from BiGG Models [@usesDataFrom:King2016] or
the model's own repository, and a *Mycoplasma genitalium* model from The SEED
[@usesDataFrom:Seaver2021]. For four of the sets, a hand-drawn layout serves as
the reference: the gallery's SBGN-ML map, the Escher map itself, the pathway as
drawn in BRENDA's curated pathway maps, and Reactome's diagram, stored as the
model's own SBML Layout.

Table: Pathways used to test layouts \label{tab:pathways}

| Set                                   | Pathways                                                                                                                                                                                                                                                                                                                                         | Models | Size (species, reactions) | Source                                                                                                                       |
|---------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|---------------------------|------------------------------------------------------------------------------------------------------------------------------|
| BRENDA pathways                       | Citric acid cycle, Urea cycle, Pentose phosphate pathway, Entner–Doudoroff pathway, Coenzyme A metabolism, Glutamate and glutamine metabolism, Purine metabolism                                                                                                                                                                                 | 8      | 13–102, 5–103             | [@usesDataFrom:BRENDA2026]                                                                                                   |
| Inborn metabolic disorders (IMD maps) | branched chain amino acids, glutamate and aspartate, lysine hydroxylysine tryptophan metabolism, ornithine proline oxalate metabolism, phenylalanine and tyrosine metabolism, serine metabolism, sulfur amino acids, urea cycle, glycolysis, pentose metabolism, pyruvate metabolism and the Krebs cycle                                         | 11     | 15–54, 5–22               | [@usesDataFrom:Noronha2019]                                                                                                  |
| Metabolism Regulation gallery         | F001-glycolysis, F001-glycolysis-cardiac, F002-eicosanoids, F003-mevalonate, F004-glycogen-liver, F004-glycogen-muscle, F005-srebp, F006-acly, F007-inos, F008-enos, F009-phosphoinositides, F012-camp, F014-carnitine, F015-tag, F018-estrogen, F019-glutaminase, F020-pyrimidine, F021-ureacycle, F022-bcaa, F023-pdh, F025-nnos, F100-aspirin | 22     | 10–58, 2–26               | [@usesDataFrom:Balaur2026]                                                                                                   |
| Reactome                              | Mitochondrial fatty acid beta-oxidation (R-HSA-77289)                                                                                                                                                                                                                                                                                            | 1      | 101, 47                   | [@usesDataFrom:Milacic2024]                                                                                                  |
| Stress Knowledge Map                  | Jasmonate (JA) signalling, Salicylic acid (SA) signalling                                                                                                                                                                                                                                                                                        | 2      | 117–193, 82–159           | [@usesDataFrom:Bleker2024]                                                                                                   |
| Genome-scale and core models          | *E. coli* core, iCH360, *Mycoplasma*, iML1515                                                                                                                                                                                                                                                                                                    | 4      | 72–1877, 95–2712          | [@usesDataFrom:King2016; @usesDataFrom:Orth2010; @usesDataFrom:Corrao2025; @usesDataFrom:Monk2017; @usesDataFrom:Seaver2021] |

*Licences: Metabolism Regulation gallery, BRENDA maps and Reactome diagrams CC
BY 4.0 (Reactome data CC0); Stress Knowledge Map CC BY-NC 4.0; BiGG Models for
educational, research and non-profit use; iCH360 MIT; the licence of the
Mycoplasma genitalium model (The SEED, 2013 version) is not stated. The IMD maps
were drawn by Jadzia Murphy on Recon3D for the VMH and are shown with
permission, not for reuse; the stated ones are published in the VMH.*

Choice of exchange format
-------------------------

We chose SBML as the common format for pathway models and their layouts. All
pathways in the shared data repository are stored as SBML, so every layout tool
starts from the same input. Layouts are written with the SBML Layout and Render
packages, which keep positions and graphical styling in the same file as the
model and link each visual element explicitly to its model component; among the
available standards, this combination keeps layouts exchangeable between tools,
reproducible and extensible [@citesAsAuthority:Gauges2006; @citesAsAuthority:Gauges2015; @citesAsAuthority:Bergmann2018].

Rule development
----------------

The group developed a catalogue of layout rules through discussions among
systems biologists in the project group, a review of published example maps, and
input from BioHackathon participants gathered at the poster session. The rules
were then refined by implementing them in the layout tools and reviewing the
resulting maps. Rules that can be measured on a single map were then translated
into metrics with pass and fail thresholds (see [From rules to
metrics](#sec:from-rules-to-metrics)). The resulting rules are presented in
[Results](#sec:results).

From rules to metrics {#sec:from-rules-to-metrics}
---------------------

Each rule that can be measured on a single map was translated into a metric
(Table \ref{tab:rules}). A metric scores 100 at its pass threshold and 0 at its
fail threshold, and hard rules count twice in the combined score. The thresholds
are first proposals for the group to tune. Tool-level rules, such as
reproducibility, cannot be measured on a single map; `layout-benchmark` checks
reproducibility separately. The measurements are also implemented in the
browser-based `Pathway Layout Scorer`.

Layout Benchmarking
-------------------

To compare layouts systematically, we developed `layout-benchmark` (see
[Results](#sec:results)). Every model is laid out by every algorithm, drawn in
the same way and shown next to a hand-drawn reference layout where one exists;
reference layouts are available for four of the six model sets (Table
\ref{tab:pathways}). The benchmark currently compares node coordinates only;
edges are not routed.

The benchmark compares 39 layouts from twelve families (Table
\ref{tab:layouts}): the project's own generators (described in
[Results](#sec:results)), existing pathway layout tools and general-purpose
graph layouts.

The layout algorithms are also used by `layout-benchmark-big-maps`, which draws
large maps by grouping species and reactions first (see
[Results](#sec:results)).

Table: Layout families and algorithms compared in the benchmark \label{tab:layouts}

| Family                                                                                                                              | Origin                       | Algorithms                                                                                                                                                                                                                                                                          |
|-------------------------------------------------------------------------------------------------------------------------------------|------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [automatic_layout_following_our_rules](https://github.com/elixir2026-project22/automatic_layout_following_our_rules) (proj22-rules) | Project 22                   | The project's layout rules: cycles as rings, pathways as layered backbones, cofactors written inside the reaction box (whole model in one drawing); developed from the project's earlier script sbml_pathway_layout.py                                                              |
| [small-pathway-layout](https://github.com/elixir2026-project22/small-pathway-layout)                                                | Project 22                   | Pathway-sized maps (up to 150 reactions): a main line (a known pathway such as glycolysis, else the longest chain) with branches off it, curated cycles (TCA, urea, methionine, Calvin) as rings, main metabolites and cofactors from the source's annotations, cofactors as clones |
| [sbml2map](https://github.com/elixir2026-project22/sbml2map)                                                                        | Project 22                   | Constraint-based, on a grid (an exact optimisation with a time limit; heuristic placement on large models)                                                                                                                                                                          |
| [ecmapper](https://github.com/elixir2026-project22/ecmapper/blob/main/DRAFT_MAP.md) (ecmapper-brenda, -packed)                      | Project 22                   | Draft maps from the BRENDA pathway map, matched by EC number: the subsystems arranged with few crossing links, or packed without them                                                                                                                                               |
| [MetaCarto](https://github.com/forxhunter/MetaCarto)                                                                                | Existing pathway layout tool | Constructive layout of metabolic maps (whole-model canvas)                                                                                                                                                                                                                          |
| [SBMLNetwork](https://github.com/sys-bio/SBMLNetwork)                                                                               | Existing pathway layout tool | Its automatic layout                                                                                                                                                                                                                                                                |
| [cytoscape.js](https://js.cytoscape.org/)                                                                                           | General graph layout         | fCoSE and CoSE-Bilkent (also with compartments as groups: reactions are placed in the compartment of their reactants and products, or their SBML Level 3 compartment where set; transports stay between), CoSE, cola, dagre, klay, ELK (layered, stress, force, mrtree)             |
| [Sigma.js](https://www.sigmajs.org/) / [graphology](https://graphology.github.io/)                                                  | General graph layout         | ForceAtlas2, the layout Sigma.js uses (from graphology, with its inferred settings, 500 iterations), alone and followed by noverlap (overlap removal, with our node sizes)                                                                                                          |
| [Reagraph](https://reagraph.dev/)                                                                                                   | General graph layout         | Its force-directed layout (forceDirected2d, d3-force), alone and with nodes grouped by compartment (its clusterAttribute: species by compartment, reactions as for cytoscape.js's compartment layouts); it draws no compartment boxes                                               |
| [Graphviz](https://www.graphviz.org/)                                                                                               | General graph layout         | dot, neato, fdp, sfdp, twopi, circo                                                                                                                                                                                                                                                 |
| [igraph](https://igraph.org/)                                                                                                       | General graph layout         | Fruchterman–Reingold, Kamada–Kawai, DrL, graphopt, LGL, MDS, Sugiyama                                                                                                                                                                                                               |
| [networkx](https://networkx.org/)                                                                                                   | General graph layout         | spring, Kamada–Kawai, spectral                                                                                                                                                                                                                                                      |

The project team also tested existing viewers that display and edit pathway
maps. Cytoscape offers many layout options and publication-ready figures but
needs plugins, and its web version cannot read SBML; CellDesigner is outdated
and no longer maintained; `SBMLNetwork` reads SBML natively and renders maps in
SBGN style. Of these, `SBMLNetwork`'s automatic layout is included in the
benchmark. Of the existing pathway layout tools, `MetaCarto` gave a fast first
approximation but showed display bugs, drew no compartments or modifiers and was
hard to install on macOS, and `SBMLNetwork`'s automatic layout uses Bézier edges
that can over-curve. No existing tool met the hard rules on its own, especially
cofactor clones, cycle shapes, reproducibility and reuse of earlier layouts,
which motivated the new generators and the scoring tools.

Results {#sec:results}
=======

The project produced a catalogue of layout rules and eight open tools: four
generate layouts, one adds enzyme annotations, two evaluate layouts and one and
one both lays out and evaluates large maps. An additional tool, `MergingEscher`,
integrates existing maps.

Layout rules
------------

The group agreed on eleven hard rules, four soft rules and four proposed
conventions for arranging subsystems (Table \ref{tab:rules}). Hard rules are
those the group considered essential for a readable map, such as drawing cycles
as cycles or cofactors as clones; soft rules describe desirable properties, such
as short and straight lines. In the combined score of the `Pathway Layout Scorer`,
hard rules count twice.
Rules that can be measured on a single map are scored by the `Pathway Layout
Scorer`. Tool-level rules, such as reproducibility, reuse of fixed positions,
versioning and interoperable output, are addressed by the layout generators;
`small-pathway-layout`, for example, produces reproducible, incremental layouts.
Maps should use the standard SBGN shapes for entity types
[@citesAsAuthority:LeNovere2009]. Whether maps should also be interactive was
left open, as were the conventions for arranging subsystems.

Table: Layout rules and the criteria used to check them \label{tab:rules}

| Rule                                          | Type                        | Description                                                                                                       | How it is checked                                                                                                   |
|-----------------------------------------------|-----------------------------|-------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Cycles drawn as cycles                        | Hard                        | Cyclic pathways, such as the TCA or urea cycle, form a circle/loop                                                | Scorer: loop fit of the largest cycle × consistency of direction (cycles of 4+ metabolites); pass ≥ 0.8, fail ≤ 0.5 |
| Cofactors as clones                           | Hard                        | Currency metabolites (ATP, NAD(H), H₂O, CoA, …) are drawn as local copies at each reaction, not as one shared hub | Scorer: cofactors drawn once but connected to more than one reaction; pass 0, fail ≥ 3                              |
| No crossings                                  | Hard                        | Lines do not cross each other                                                                                     | Scorer: line crossings per line; pass ≤ 0.02, fail ≥ 0.3                                                            |
| Consistent placement around reactions         | Hard                        | Substrates and products sit on opposite sides of a reaction                                                       | Scorer: share of reactions with substrates and products at least 120° apart; pass ≥ 80%, fail ≤ 50%                 |
| Aspect ratio                                  | Hard                        | The map fits a target shape, more horizontal or more vertical                                                     | Scorer: width ÷ height of the map; pass 0.5–2, fail \< 0.25 or \> 4                                                 |
| Reproducibility                               | Hard                        | The same input gives the same layout, including the same cycle direction                                          | Tool-level; checked in the benchmark (same seed, same drawing)                                                      |
| Fixed positions kept in a new layout          | Hard                        | Pinned nodes or a previous layout stay in place when a layout is updated                                          | Tool-level; not scored                                                                                              |
| Fixed positions for labels                    | Hard                        | Labels keep their place                                                                                           | Not scored                                                                                                          |
| Graph and layout versioning                   | Hard                        | The source release and layout version are recorded                                                                | Tool-level; not scored                                                                                              |
| Node and arrow weighting                      | Hard                        | The main flow is visually stronger than side reactions and cofactor lines                                         | Not scored                                                                                                          |
| Interoperable output                          | Hard                        | The layout opens and can be edited in other tools                                                                 | Tool-level; not scored                                                                                              |
| Avoid long lines                              | Soft                        | Lines are short and similar in length                                                                             | Scorer: longest line ÷ median line length; pass ≤ 6×, fail ≥ 15×                                                    |
| Avoid bends                                   | Soft                        | Lines are straight                                                                                                | Scorer: average bend points per line; pass ≤ 0.5, fail ≥ 2                                                          |
| Density                                       | Soft                        | The map is neither too crowded nor too empty                                                                      | Scorer: share of the map's area covered by nodes; pass 5–30%, fail \< 2% or \> 50%                                  |
| Avoid overlapping nodes                       | Soft                        | Nodes do not sit on top of each other                                                                             | Scorer: pairs of nodes whose boxes overlap (compartments not counted); pass 0, fail ≥ 5                             |
| Glycolysis above the TCA cycle                | Subsystem convention (open) | Glycolysis is drawn above the TCA cycle                                                                           | Not scored                                                                                                          |
| Pentose phosphate pathway right of glycolysis | Subsystem convention (open) | The pentose phosphate pathway is drawn to the right of glycolysis                                                 | Not scored                                                                                                          |
| Anaplerotic reactions on the left             | Subsystem convention (open) | Anaplerotic reactions connecting the TCA cycle and glycolysis are drawn on the left                               | Not scored                                                                                                          |
| Exchange reactions at the end                 | Subsystem convention (open) | Exchange reactions are drawn at the end of the process, for each split part                                       | Not scored                                                                                                          |

Overview of the tools
---------------------

Table: Developed tools \label{tab:tools}

| Tool                                                                                                                 | Role                                                                 | Input                                                      | Main output                                                                                                                              |
|----------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| [ecmapper/draft_map](https://github.com/elixir2026-project22/ecmapper/blob/main/DRAFT_MAP.md)                        | Annotation/(Semi-)automatic layout/Exploration of AI-assisted layout | SBML model                                                 | EC numbers per reaction, with provenance, as a step towards BRENDA                                                                       |
| [small-pathway-layout](https://github.com/elixir2026-project22/small-pathway-layout)                                 | Layout generation                                                    | SBML model                                                 | SBML Layout, SVG, Escher map; simple or SBGN style                                                                                       |
| [sbml2map](https://github.com/elixir2026-project22/sbml2map)                                                         | Layout generation                                                    | SBML model, optional flux sampling                         | Grid-based Escher map, SVG, SBML Layout                                                                                                  |
| [Open Meta Maps](https://github.com/elixir2026-project22/Open-Meta-Maps)                                             | Layout generation (genome scale)                                     | SBML or COBRA/BiGG JSON GEM                                | Complete editable map: SVG, PNG, Escher, SBGN-ML, SBML Layout, CellDesigner                                                              |
| [Pathway Layout Scorer](https://github.com/elixir2026-project22/frontend-tool-pathway-scorer)                        | Evaluation                                                           | SBGN-ML, SBML Layout, CellDesigner, Escher                 | 0 to 100 score per rule and overall, in the browser                                                                                      |
| [layout-benchmark](https://github.com/elixir2026-project22/layout-benchmark)                                         | Evaluation                                                           | SBML models, reference layouts                             | Side-by-side drawings and metric tables for 39 layouts on 48 models ([report](https://elixir2026-project22.github.io/layout-benchmark/)) |
| [automatic_layout_following_our_rules](https://github.com/elixir2026-project22/automatic_layout_following_our_rules) | Layout generation (rule-checked) and evaluation                      | Any SBML model; or any SVG graph layout                    | Rule-compliant graph layout: SVG/PNG, reusable layout JSON, SBML Layout, Escher                                                          |
| [layout-benchmark-big-maps](https://github.com/elixir2026-project22/layout-benchmark-big-maps)                       | Layout and evaluation (large maps)                                   | Large SBML models                                          | Grouped layouts (288 drawings); scores for eight grouping strategies                                                                     |
| [MergingEscher](https://github.com/elixir2026-project22/MergingEscher)                                               | Map integration                                                      | Escher JSON maps, optional COBRA JSON model (e.g. Recon3D) | One merged Escher map plus connectivity and layout reports                                                                               |

How the tools fit together
--------------------------

The tools form a pipeline from data to scored, comparable maps (Figure
\ref{fig:tools}).

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ mermaid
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
        merging["<b>MergingEscher</b><br/>merges shared metabolites"]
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
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

![**How the tools fit together.** The layout generators draw new maps from a model, `MergingEscher` joins existing hand-drawn maps, and `ecmapper` adds enzyme annotations and draft maps from the BRENDA pathway map. Because most tools write SBML Layout and Escher JSON, the scorer and the benchmark can compare their maps on equal terms. For large maps, `layout-benchmark-big-maps` first groups species and reactions and then lays out each group.](tools_overview.png){#fig:tools}

Layout generators
-----------------

### small-pathway-layout

`small-pathway-layout` draws readable, textbook-style maps of single pathways,
with up to 150 reactions. It is designed for pathway models from different
sources but takes the specifics of the BRENDA pathway maps into account: it uses
notes on main metabolites, where the source provides them, draws reversible
reactions in pathway order even where the file lists them backwards, and
completes reactions in which a named main metabolite is missing. It lays out a
main line with branches and draws curated cycles as rings (Table
\ref{tab:layouts}). The main line can be given by the user, a known pathway such
as glycolysis, or otherwise the longest chain. Cofactors are drawn as small
clones next to each reaction, and biomass reactions as short drains next to
their precursors, which reduced the crossings in the *E. coli* core model from 73
to 8. The layout follows readability rules: straight
metabolite–reaction–metabolite lines, few crossings, aligned nodes, compact
spacing and non-overlapping nodes. Maps can be drawn in a simple style or in
SBGN notation. Layouts are reproducible and can be reused: a map adjusted by
hand in an SBML Layout editor can be passed back in, and everything already
placed stays where it is while new reactions are added. The output, written as
SBML Layout, SVG and Escher, keeps the original SBML identifiers, so results can
be reused and benchmarked.

### sbml2map

`sbml2map` is a Python-based tool that uses constraint-based approach to place
metabolites and reactions on a grid. Cofactors and inorganic compounds can be
duplicated and placed outside the grid. Edges are drawn horizontally or
vertically, with right-angle bends. Exchange reactions are placed on the
outermost grid.

Important pathways, such as glycolysis and the TCA cycle, are shown in red. The
TCA cycle can be drawn clockwise as either a circle or a rectangle. There is
also an option to prioritize edges and display only a specified percentage of
them. Each exchange reaction has an orange path connecting it to an important
pathway shown in red. Currently, `sbml2map` minimizes the total length of these
orange paths.

The main challenge is that finding a layout that satisfies all constraints while
optimizing the objective function can take a long time. This is especially
difficult when laying out and routing a genome-scale map all at once. During the
BioHackathon, we had to prioritize the constraints and generate the map step by
step to obtain results quickly.

If we allow more computation time and generate the whole map while satisfying
all constraints at once, we are likely to obtain a higher-scoring layout. This
is an important direction for future work.

### Open Meta Maps

`Open Meta Maps` is a Python tool that converts a genome-scale metabolic model
into a complete, editable map. Rather than building the layout from scratch, it
reuses hand-drawn geometry from an Atlas of 5,310 curated pathway structures
extracted from 1,405 openly licensed community maps.

Reactions are matched to Atlas structures using canonical identifiers (BiGG
[@citesAsAuthority:King2016], MetaNetX [@citesAsAuthority:Moretti2026], Rhea
[@citesAsAuthority:Bansal2022]) and names. Matched structures are translated but
never deformed; unmatched reactions are placed between their substrates and
products, cofactors are drawn as local copies, and exchange reactions are
positioned at the periphery.

Every reaction and metabolite is retained, with stoichiometry preserved. Layouts
are deterministic, and after a model edit the previous layout can be reused, so
curated regions remain fixed while only new reactions need to be added.

The main challenge is placing unmatched reactions while avoiding long edges and
crossings. Models with up to 3,000 reactions are drawn as a single map; larger
models are shown as views of about 50 reactions. Improving this placement
remains an important direction for future work.

### Automatic layout following our rules

The `automatic_layout_following_our_rules` repository provides two Python tools
to generate rule-compliant graph, and test our rules on an existing SVG graph.

The script `sbml_pathway_layout.py` draws readable maps following our set of
rules (Table \ref{tab:rules}). When the number of reactions is too large, i.e.
more than 60 by default, it splits the model by subsystem, pathway group or
network community. This behaviour can be changed with the `--max-cluster`
option. The cofactors are seen as clones and are duplicated in the graph. The
cofactor list can be enforced with the `--show` or `--hide` options. Depending
on their size, cycles can be drawn as circle or loop (stadium shape). Input is a
model in the SBML format. Default outputs are PNG or SVG graphs, an SBML file
with Layout information from the Layout SBML package, and a reusable layout in
JSON to redraw identically a layout. Optionally, users can output a JSON file in
the Escher format. Metrics related to our rules are displayed in *stdout* in the
terminal running `sbml_pathway_layout.py`.

Alternatively, the repo provides a second script `svg_layout_metrics.py` that
computes quality metrics for a pathway/graph drawn in SVG, measured against our
rules (Table \ref{tab:rules}). The SVG carries no notion of "metabolite" or
"reaction", so the drawing is reconstructed from its geometry. The script takes
an SVG file as input, and returns quality metrics in *stdout* in the terminal
running the script. The script can also check the reproducibility against a
second rendering with the `--compare` option, or draw the reconstructed geometry
and mark every problem found in an annotated PNG file with the `--annotate`
option.

Annotation and map integration
------------------------------

### ecmapper/draft\_map

### MergingEscher

`MergingEscher` is a Python tool that combines multiple Escher metabolic pathway
maps into a single integrated metabolic network map. It identifies shared
metabolites and merges the corresponding nodes to connect reactions, then
arranges the maps into a coherent network, prioritising the avoidance of
overlapping edges. Reaction-line crossings are estimated with straight-line
approximations. Otherwise, disconnected pathways can be linked through an
underlying COBRA model, e.g. Recon3D, which is used to identify and bridge
reaction gaps.

The toolkit provides two merging modes. In manual merging, the user specifies
the central map and the position of each additional map. In automatic merging,
the toolkit analyses the maps, identifies shared metabolites, determines the
merging order, searches for possible bridging reactions and optimises the
resulting layout.

The toolkit was tested on 44 inherited metabolic disease maps (IMD Maps)
[@usesDataFrom:Murphy2026] drawn in Escher using the Recon3D COBRA model
[@usesDataFrom:Brunk2018]. The output is a merged Escher JSON map that can be
opened in any Escher-compatible tool. Over successive iterations, reports were
added to the toolkit to guide the merging: shared metabolites, reaction
duplication and stoichiometric differences, potential compartment issues,
selected bridging reactions, map placement and shared-metabolite merging, and
approximate reaction-line crossing counts.

The toolkit has several limitations that could be addressed in future work.
Metabolites in different cellular compartments are treated as distinct nodes,
because their identifiers differ. The layout optimisation is purely geometric:
although it prioritises avoiding line crossings, it does not guarantee an
aesthetically pleasing, human-readable map. The crossing count should therefore
be read as a layout-quality indicator rather than a complete assessment of
visual readability. Progress across development can be seen in the three
versions of the merged IMD Map stored in the `results/` folder of the
repository, and further refinement could improve the layout further.

Layout evaluation
-----------------

### layout-benchmark: comparing layout algorithms

We built an open, reproducible benchmark of automatic layouts for metabolic
pathway maps
([layout-benchmark](https://github.com/elixir2026-project22/layout-benchmark),
report: <https://elixir2026-project22.github.io/layout-benchmark/>). It lays out
48 models from six open sources (the metabolismregulation gallery, BRENDA
pathways, Reactome, inborn metabolic disorder maps, the Stress Knowledge Map and
genome-scale models) with 39 layouts: general graph-drawing libraries (Graphviz,
igraph, networkx, cytoscape.js, Sigma.js/graphology, Reagraph), the SBML-aware
`SBMLNetwork`, and pathway-specific tools, including the project's own
(`sbml2map`, `ecmapper`, `small-pathway-layout` and
`automatic_layout_following_our_rules`). Every drawing is scored on the
project's layout rules (as defined by the project's `Pathway Layout Scorer`, whose
combined score we report), on general graph-drawing metrics (gdMetriX), on its
similarity to a hand-drawn reference where one exists, and on whether the same
seed gives the same drawing (reproducibility). As expected, tools built around
the project's rules scored highest (median combined scores of 88 and 83, against
44–72 for general graph layouts), and the reproducibility check led to fixes in
several layouts.

### Pathway Layout Scorer

To allow users to evaluate their own pathway maps without installation or
programming, we built a web tool that tests a map against our set of layout
rules. It currently reads SBGN-ML, SBML (with the Layout package or from
CellDesigner) and Escher files, and reports an overall score as well as a score
for each rule. It also shows a preview of the map in which the areas that break
a rule are marked. The default thresholds are the ones proposed by the group,
but users can adjust them to make the rules stricter or more lenient.

As a test, we applied the scorer with its default settings to 21 SBGN-ML maps
available in the Metabolism Regulation gallery. The median overall score was 96
(range 62–100), and ten maps reached the maximum score of 100. Among these maps,
the rules missed most often were drawing cofactors as clones (eight maps) and
drawing cycles as cycles (five maps). The two glycogen maps scored lowest, with
a score of 62 each, because they passed only one of six applicable hard rules.
This suggests that even hand-drawn maps do not meet every rule, and that the
scorer distinguishes between maps of different quality.

An Escher map of carbohydrate metabolism from our data pool scored 52, mainly
because a cycle was not drawn as a closed loop and several lines passed through
nodes. Furthermore, files without layout information, such as the BRENDA and
genome-scale model files in the shared data, are recognised and reported as
having no drawing rather than being scored.

Layout and evaluation of large maps
-----------------------------------

### Layout benchmark on big maps

Rules in practice {#sec:rules-in-practice}
-----------------

The following examples show how some of the rules were put into practice by the
tools that address them most directly; each tool is described in full above.

**Reproducibility.** A map that changes between runs cannot be curated,
versioned or compared between releases. The benchmark lays out every model twice
with the same seed and compares the two drawings directly. The comparison with a
reference layout cannot check this, because it ignores rotation and mirroring,
so a cycle drawn the other way round would go unnoticed. During the week the
check found three causes of non-reproducible drawings, all since fixed: Graphviz
`fdp` depended on the state of the process that had read the SBML file, the
`ForceAtlas2` layouts’ random start did not receive the seed, and `MetaCarto`’s
map depended on Python’s per-process hash order. A second check lays out each
model once per seed (`layout-benchmark reproducibility --seeds`). On the 22
gallery models with seeds 0–4, 16 of the 32 built-in layouts gave the same
drawing for every seed (one of them, ELK force, only because the seed is not
passed on), while force-directed layouts such as Graphviz `neato` and `fdp`,
igraph `Fruchterman–Reingold`, Cytoscape `CoSE` and `ForceAtlas2` changed with
the seed: for these, a map is reproducible only if its seed is recorded.

**Cycles drawn as cycles.** The generators handle cycles in different ways.
`small-pathway-layout` draws a curated set of cycles (TCA, urea, methionine and
Calvin) as rings, while `automatic_layout_following_our_rules` finds cycles of 3
to 12 steps in any model, contracts each into one unit for the layered layout
and then expands it on a circle/loop rotated towards the pathways it connects
to. `sbml2map` draws the TCA cycle clockwise, as a circle or a square. The
scorer measures how well the largest cycle fits a circle and whether its
metabolites run in one direction.

**Cofactors as clones.** All generators treat cofactors separately from the main
metabolites, but in different ways: `small-pathway-layout` draws them as small
clones next to each reaction, `automatic_layout_following_our_rules` writes them
inside the reaction box and draws other secondary compounds as duplicated side
boxes, `sbml2map` places them off the grid, and `Open Meta Maps` gives each
reaction its own copies of them and also copies other metabolites to shorten
long lines.

**No crossings.** `automatic_layout_following_our_rules` shows how far the rule
can be enforced: crossings that remain after the layout are removed by giving
one end of a crossing line its own copy of the metabolite, and a geometric check
(no crossings, no lines through boxes, no overlapping boxes) must pass before a
drawing is written. Copying metabolites to avoid crossings follows the same idea
as cofactor clones, and trades fewer crossings for more nodes. In the benchmark,
`automatic_layout_following_our_rules` ranked best of the 39 layouts for
avoiding crossings and lines through nodes, but lower for line length, behind
stress-based layouts such as Graphviz `neato`.

**Fixed positions and reuse.** Three generators support updating a map without
starting over: `small-pathway-layout` keeps existing parts of a map in place
when reactions are added or removed, `automatic_layout_following_our_rules` can
redraw a model from a saved layout file, and `Open Meta Maps` keeps reactions
and metabolites that are already placed and adds new reactions between their
substrates and products.

**Large maps.** Readability limits how much a single drawing can show.
`small-pathway-layout` is designed for models of up to 150 reactions,
`automatic_layout_following_our_rules` splits models with more than 60 reactions
by subsystem, pathway group or network community, and
`layout-benchmark-big-maps` makes grouping its first stage, before any layout.
`Open Meta Maps` plans models of up to 3,000 reactions as a whole and shows
larger ones as an overview with views of about 50 reactions drawn on demand.
Splitting a model into parts raises the question of how the parts should be
arranged relative to each other: `layout-benchmark-big-maps` already joins its
groups into one map, but the project's conventions for arranging subsystems have
not yet been agreed. The benchmark shows where the limits lie today:
`small-pathway-layout` rejects three models with more than 150 reactions to
draw, and `automatic_layout_following_our_rules` did not finish within 15
minutes on six models.

Input and output formats
------------------------

The layout generators read SBML models; `Open Meta Maps` also reads COBRA and BiGG
JSON models, `ecmapper` works on COBRApy models, and `MergingEscher` combines Escher
maps. Every generator writes SBML with the Layout package and Escher JSON,
together with SVG images, and the `Pathway Layout Scorer` reads both of these
formats as well as SBGN-ML and CellDesigner SBML. Maps from all tools can
therefore be scored and compared on equal terms, and tools that keep the
original SBML identifiers, such as `small-pathway-layout` and `Open Meta Maps`, also
allow the same map to be compared across tools.

Discussion
==========

The benchmark turns the project's layout rules into a shared, executable
yardstick: new tools and new rule definitions can be compared on the same
models, and the results feed back into the tools: problems the benchmark found,
such as the non-reproducible drawings described under [Rules in
practice](#sec:rules-in-practice), were reported and fixed upstream.

Tools differ in what they draw: the pathway-specific ones leave out modifiers,
protons or exchange reactions by design. The benchmark therefore scores each
drawing as shown and reports how much of the model it covers.

The benchmark also shows where automatic layout still falls short. Most layouts
don't take compartments into account, or only group nodes by compartment without
drawing them, so the compartment checks apply to few drawings. No tool tested
draws genome-scale models as one readable map within 15 minutes, and only some
models have a reference map to compare against.

The highest combined scores went to the tools built around the project's rules,
which is expected, since they were designed for the same rules the scorer
measures. The rule-based score alone therefore favours these tools; the general
graph-drawing metrics and the similarity to hand-drawn references serve as
independent checks.

Some rules pull in opposite directions. Cofactor clones and copies of
metabolites remove crossings and long lines but add nodes, and a metabolite that
appears in several places is harder to follow through the map. How the combined
score weights the rules decides how such trade-offs are resolved, which is why
the weights remain the main open question. They may not need a single answer:
which rules matter most depends on what a map is for. Shared default weights
keep scores comparable across tools, while users can adjust the weights, and
parametrize their layouts, to suit their own maps.

Overall, the project shows that readable metabolic maps can be drawn
automatically: layouts built around the project's rules scored clearly higher
than general graph layouts in the benchmark. It also shows that the readability
of metabolic maps can be stated as measurable rules and checked automatically
for any layout tool, which gives future tools a common, open target.

Limitations and future work 
---------------------------

All eight open tools run and produce output, but they are early versions. The
combined score uses the scorer's default thresholds and weights, which are first
proposals, and the conventions for arranging subsystems remain open. Some rules
apply to tools rather than to single maps, such as reproducibility, versioning
and the reuse of layouts, and these are not yet measured. The tools read and
write different subsets of the available formats, and not all of them keep the
original identifiers, so not every map can yet be compared across all tools.
Finally, several steps rely on heuristics, for example to choose main
metabolites, key pathways or connecting reactions; these work for the tested
models but have not been validated beyond them.

Next steps are to propose default thresholds and weights that keep scores
comparable while remaining adjustable, and to write SBML Layout and Render
output for every benchmarked layout. The tools should also support more pathway
formats, such as GPML requested during the poster session, the format of the
community-curated WikiPathways database [@citesForInformation:Agrawal2024], so
that the scorer and the benchmark can be applied to its diagrams as well.
The coverage of the benchmarked maps should be enlarged with more particular
pathways and data sources e.g. maps from Metabolic Atlas or embedded cycles.
Display the stoichiometry in reactions and in enzymatic complexes was also a
request during the poster session. 3D layout graphs were also not included in
the project, mainly because not used a lot in the field.

Code and data availability {#sec:code-and-data-availability}
--------------------------

All public tools are available in the [Project 22 GitHub
organization](https://github.com/elixir2026-project22) and linked in Table
\ref{tab:tools}. The benchmark results, including every drawing and the summary
of scores, are published in the [layout-benchmark
report](https://elixir2026-project22.github.io/layout-benchmark/), and the
groupings and layouts of `layout-benchmark-big-maps` in its own
[gallery](https://elixir2026-project22.github.io/layout-benchmark-big-maps/).
The models and reference maps come from the public sources listed in Table
\ref{tab:pathways}, their full list, with sources and licences, is given in the
benchmark's configuration file
[benchmark.yaml](https://github.com/elixir2026-project22/layout-benchmark/blob/main/benchmark.yaml).
The shared pathway data repository is not yet publicly available.

Acknowledgements
----------------

This work was performed during the [ELIXIR BioHackathon Europe
2026](https://biohackathon-europe.org/), organized by ELIXIR in November 2026.
We thank Mihail Anton for his active support and advices. We also thank all
people we met during the BioHackathon, remotely or face to face, for fruitful
discussions, and the ELIXIR BioHackathon team for their dedicated time.

References
==========
