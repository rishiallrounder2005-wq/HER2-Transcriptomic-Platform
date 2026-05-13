# 🧬 Integrated Transcriptomic and Therapeutic Simulation Platform for HER2-Positive Brain Metastasis
A web-based computational research platform integrating transcriptomic analysis, network biology, and therapeutic simulation to investigate HER2-positive breast cancer brain metastasis — with a focus on T-DXd (trastuzumab deruxtecan) response modelling and blood–brain barrier permeability.

## Table of Contents
- Overview
- Key Features
- Platform Modules
- Technologies Used
- Live Demo
- Getting Started
- Project Structure
- Scientific Background
- Results & Insights
- Author

## Overview
HER2-positive breast cancer brain metastasis (BCBM) represents one of the most clinically challenging oncological scenarios — the blood–brain barrier limits drug delivery, and transcriptomic rewiring in the CNS microenvironment alters therapeutic response.

This platform computationally models that challenge using:
- Differential gene expression (DEG) analysis between primary HER2+ tumour and brain metastatic profiles
- Pathway enrichment to identify dysregulated biological processes in the metastatic brain niche
- Protein–protein interaction (PPI) network construction to pinpoint hub genes
- BBB permeability simulation for candidate therapeutic compounds
- T-DXd therapeutic response modelling based on HER2 expression gradients and payload dynamics

## Key Features
Feature Description
- 🔬 DEG Analysis - Volcano plots and ranked gene lists from transcriptomic comparisons
- 🗺️ Pathway Enrichment - KEGG / Hallmark pathway visualisation for metastatic rewiring
- 🕸️ PPI Network - Hub gene identification using network centrality metrics
- 🧱 BBB Simulation - Permeability scoring for drug candidates across the blood–brain barrier
- 💉 T-DXd Modelling - Therapeutic response curves based on HER2 expression and ADC payload dynamics
- 🌐 3D Visualisation - Three.js-powered interactive molecular and network rendering

## Platform Modules
- Module 1 — Transcriptomic Analysis
Compares gene expression profiles between HER2+ primary breast tumour and intracranial metastatic tissue. Outputs volcano plots, heatmaps, and ranked DEG tables.
- Module 2 — Pathway Enrichment
Maps DEGs onto curated gene sets (KEGG, MSigDB Hallmarks) to highlight upregulated oncogenic signalling (PI3K/AKT, ERBB2, mTOR) and downregulated immune surveillance pathways.
- Module 3 — PPI Network Analysis
Constructs a protein interaction network from DEG hub genes. Applies centrality analysis (betweenness, degree) to prioritise actionable targets in the brain metastatic niche.
- Module 4 — BBB Permeability Simulation
Implements a computational model of blood–brain barrier penetrance using physicochemical descriptors (logP, MW, H-bond donors/acceptors, PSA) to predict CNS drug exposure.
- Module 5 — T-DXd Therapeutic Simulation
Models trastuzumab deruxtecan (T-DXd) response as a function of HER2 receptor density, ADC internalisation kinetics, and topoisomerase I payload release — generating dose-response predictions stratified by HER2 expression level.

## Tools and Technologies
- Python/R 
- GEO databases
- DESeq2
- KEGG
- Gene Ontology (GO) Enrichment
- Protein–Protein Interaction (PPI) Network Analysis
- STRING
- pheatmap
- ggplot2
- DAVID

## Scientific Background
- HER2 (ERBB2) amplification drives aggressive breast cancer subtypes. Brain metastasis from HER2+ breast cancer occurs in ~30–55% of patients with advanced disease, with median survival of under 2 years.
- T-DXd (Enhertu) — an antibody-drug conjugate targeting HER2 — has demonstrated intracranial activity in the DESTINY-Breast series. Understanding transcriptomic predictors of CNS response and BBB penetrance is critical for optimising its deployment.
This platform provides a computational lens into these questions, integrating publicly available transcriptomic data with mechanistic simulation to explore HER2-driven metastatic biology.

Key datasets / references consulted:
- TCGA Breast Cancer (BRCA) cohort — HER2-enriched subtype
- GEO: brain metastasis vs primary tumour expression profiles
- STRING database — PPI network source
- DrugBank / SwissADME — BBB permeability descriptors

## Results & Insights

- Identified top upregulated DEGs in brain metastatic HER2+ tissue including ERBB2, GRB7, and PI3K pathway components
- Pathway enrichment revealed neurotrophin signalling and ECM remodelling as enriched in CNS metastatic niches
- PPI hub analysis nominated ERBB2, EGFR, and AKT1 as highest-centrality nodes
- BBB simulation suggests T-DXd payload (DXd) achieves moderate CNS penetrance due to favourable logP
- T-DXd response model predicts HER2 3+ tumours show ~3× greater simulated response vs HER2 2+ under equivalent dosing

## Author
S Rishi — B.Tech Project (BTP), 2025
Bioinformatics / Computational Biology 

📫 GitHub: @rishiallrounder2005-wq
