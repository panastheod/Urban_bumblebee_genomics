# Parallel_urban_bumble_bee_genomics

**Parallel genomic divergence to urban environments across cities and bumble bee species**

## Population Genomic Analysis Pipeline

This repository contains scripts used for variant calling, SNP filtering/QC, genetic diversity, population divergence and structure analyses, genotype–environment association (GEA), selective sweep detection (XP-nSL / xpnSL), visualization (Manhattan plots), and functional annotation/enrichment.

All scripts are provided as executed for the analyses; paths are either kept as-is or parameterized with placeholders that should be edited for local/cluster use.

---

## Overview of workflow

1. **Variant calling**
2. **VCF filtering and QC**
3. **Genetic diversity**
4. **Population divergence and structure**
5. **Genotype–environment association (GEA)**
6. **Selective sweep detection (XP-nSL / xpnSL) + shared-region overlap**
7. **Functional annotation (SnpEff) + GO enrichment**

---

## Repository structure

├── README.md  
├── scripts/  
│   ├── 01_variant_calling.txt

│   ├── 02_vcf_filtering.txt 

│   ├── 03_genetic_diversity.txt

│   ├── 04_population_divergence_and_structure.txt

│   ├── 05_selection_GEA_and_sweeps.txt  

│   └── 06_functional_annotation.txt  

---

## Script descriptions

### 1) Variant calling
**Script:** `scripts/01_variant_calling.txt`  
**Purpose:** Generate raw multisample variant calls from mapped reads (mpileup/calling per contig + concatenation). :contentReference[oaicite:1]{index=1}  
**Typical software:** `bcftools`, `samtools`, `tabix`, GNU `parallel`  
**Outputs:** raw per-contig calls + concatenated VCF/BCF.

---

### 2) SNP filtering and QC
**Script:** `scripts/02_vcf_filtering.txt`  
**Purpose:** Produce analysis-ready SNP sets for (i) diversity, (ii) structure/divergence (HWE+LD-pruned), and (iii) selection/association (relaxed missingness). :contentReference[oaicite:2]{index=2}  
**Typical software:** `vcftools`, `plink2`

Filtering steps include (examples):
- missingness thresholds
- MAF / MAC
- depth filters
- HWE filtering by population
- LD pruning

---

### 3. Genetic diversity
**Script:** `03_genetic_diversity.txt`  

**Software:** dartR, adegenet  

Analyses include:
- Expected heterozygosity (He)
- Unbiased heterozygosity (uHe)
- Subsampling analyses of genetic diversity vs. sample size
- Comparisons of genetic diversity between urban and rural populations

### 4) Population divergence and population structure
**Script:** `scripts/04_population_divergence_and_structure.txt`  
**Purpose:** FST (with bootstraps), IBD/Mantel tests, sNMF/LEA structure, DAPC. :contentReference[oaicite:3]{index=3}  
**Typical R packages:** `vcfR`, `adegenet`, `StAMPP`, `LEA`

Outputs (examples): `pairwise_Fst.csv`, `IBD_scatter.pdf`, `DAPC_scatter.pdf`.

---

### 5) Selection scans + GEA + overlap/resampling
**Script:** `scripts/05_selection_GEA_and_sweeps.txt`  
**Purpose:** A combined workflow for:
- genotype imputation + VCF normalization
- population subsetting + allele frequencies
- GEA (e.g., RDA / LMM / LFMM where applicable)
- sweep detection using **XP-nSL / xpnSL** (selscan) and normalization
- overlap resampling to test whether shared sweep regions exceed null expectations
- Manhattan plots and shared-region heatmaps
- optional LD/GC-content context analyses

This script intentionally mixes **shell and R blocks**; run shell blocks in bash and R blocks in R. :contentReference[oaicite:4]{index=4}

---

### 6) Functional annotation + GO enrichment
**Script:** `scripts/06_functional_annotation.txt`  
**Purpose:**
- build and run **SnpEff** for variant annotation
- summarise urban-associated SNPs using a hierarchical priority scheme
- GO enrichment using `topGO` :contentReference[oaicite:5]{index=5}

> Note: ensure the SnpEff database name used in `build` matches the name used in `annotate` (the script contains a common mismatch pitfall). :contentReference[oaicite:6]{index=6}

---

## Inputs / outputs

Scripts expect standard genomics inputs such as:
- reference genome FASTA (+ index)
- gene annotation (GFF/GTF)
- BAM files (mapped reads)
- multisample VCFs
- sample/population metadata tables (Pop, Pair, Ecosystem, etc.)

Outputs include:
- filtered VCFs for downstream analyses
- selection scan results (selscan outputs + normalized scores)
- summary tables of shared regions / overlaps
- publication-ready figures (Manhattan plots, histograms, heatmaps)
- annotated variant files and GO enrichment tables

---

## Software requirements 

Command-line:
- `bcftools`, `samtools`, `tabix`
- `vcftools`, `plink2`
- `selscan` + `norm`
- `bedtools` (optional for GC content)
- `java` (SnpEff)

R:
- `data.table`, `dplyr`, `tidyr`, `ggplot2`
- `vcfR`, `adegenet`, `StAMPP`, `LEA`
- `topGO`

---

## Reproducibility notes

- Many scripts contain hard-coded paths from HPC runs; replace with your local paths or environment variables.
- Set seeds where provided (e.g., resampling/perm tests) for reproducible results.
- Chromosome naming consistency between VCF, FASTA, and GFF/GTF is critical.
