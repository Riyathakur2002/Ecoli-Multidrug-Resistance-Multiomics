# 🧬 Integrative Multi-Omics Analysis of Drug-Resistant E. coli

## 📌 Project Overview

This project presents a comprehensive multi-omics investigation of drug-sensitive (IP9) and multidrug-resistant (IPE) *Escherichia coli* strains.

The study integrates:

- Genomic variant analysis
- RNA-Seq transcriptomic profiling
- Functional enrichment analysis
- Comparative resistance gene analysis

The goal was to understand how genomic alterations and transcriptional reprogramming together drive multidrug resistance (MDR).

---

## 🔬 Objectives

- Identify genomic variants (SNPs, indels) between IP9 and IPE strains
- Detect antimicrobial resistance (AMR) genes using AMRFinderPlus
- Perform RNA-Seq quantification using Salmon
- Compare global expression patterns
- Conduct functional enrichment (GO & KEGG)
- Build a mechanistic model of MDR adaptation

---

## 🧪 Methodology

### 1️⃣ Genomic Analysis
- Quality control & trimming
- Reference-based alignment
- Variant calling & annotation
- AMR gene identification

### 2️⃣ Transcriptomic Analysis
- FastQC & Fastp preprocessing
- Salmon quantification
- Log2 fold-change analysis
- Heatmaps & enrichment plots

---

## 📊 Key Findings

- 82,545 total variants (99.99% SNPs)
- 33 unique resistance genes in MDR strain (IPE)
- 10 antibiotic classes affected
- Strong upregulation of translation & stress-response pathways
- Downregulation of motility & carbohydrate metabolism
- Coordinated genomic + transcriptional resistance strategy

---

## 🛠 Tools & Technologies

- Linux
- SRA Toolkit
- FastQC
- Fastp
- Salmon
- R (tximport, visualization)
- AMRFinderPlus
- GO & KEGG enrichment analysis

---

## 📄 Full Report

See the complete project report in this repository.
