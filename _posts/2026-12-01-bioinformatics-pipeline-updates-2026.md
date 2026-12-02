---
layout: post
title: "Bioinformatics Pipeline Updates: Modernising My Snakemake Workflows for 2026"
date: 2026-12-01
author: "Steve Baeyen"
categories: [bioinformatics, genomics, workflows]
tags: [snakemake, bacterial-genomics, illumina, nanopore, bacteriophage, reproducibility, quality-control]
description: "How I am modernising my bacterial and phage genomics Snakemake workflows with current tools, integrated reporting, testing, and maintainable environments."
giscus_comments: true
---

Over the past months I have been revisiting several of my bacterial-genomics Snakemake workflows. The objective was not simply to replace old software versions with new ones. The larger goal was to make the pipelines **more reproducible, maintainable, testable, and useful as production workflows**.

A substantial part of that work has focused on my Illumina bacterial genome assembly pipeline, but the same principles are now being applied across my Nanopore and other genomics workflows.

<img src="/assets/img/pipeline_updates.png" alt="Genomics workflows for Illumina, Nanopore, and phage data, from Snakemake assembly through quality control and reporting" style="max-width: 600px; width: 100%;" />

## A major refresh of the Illumina bacterial assembly pipeline

The Illumina workflow has gradually evolved from an assembly script into a fairly complete bacterial genome assembly and QC pipeline. It combines raw-read QC and trimming, bacterial genome assembly, assembly QC, taxonomic verification, and automated reporting.

One of the biggest recent changes has been a systematic refresh of the underlying software stack:

| Tool    | Previous | Updated |
| ------- | -------- | ------- |
| fastp   | 0.23.4   | 1.4.0   |
| Kraken2 | 2.1.2    | 2.17.2  |
| MultiQC | 1.21     | 1.35    |
| QUAST   | 5.2.0    | 5.3.0   |
| CheckM2 | 1.0.1    | 1.1.0   |
| Shovill | 1.1.0    | 1.4.2   |
| BWA     | 0.7.17   | 0.7.19  |
| skANI   | 0.2.1    | 0.4.0   |

The current pipeline report consequently contains **15 different tools**, covering read QC, contamination screening, assembly, genome-quality assessment, and taxonomic verification.

Updating these tools is more than cosmetic. Tools such as CheckM2, QUAST, and skANI directly contribute to decisions about whether an assembly is suitable for downstream comparative genomics. Keeping those components reasonably current therefore matters for both reproducibility and scientific interpretation. Busco also runs offline now, to avoid problems with concurrent downloads.

## From hundreds of output files to one readable report

One of the developments I am happiest with is the reporting layer. A bioinformatics workflow can generate perfectly valid results while still making the user dig through dozens of directories, TSV files, and HTML reports.

I wanted the pipeline to answer a much simpler question:

> **Did the sequencing and assembly work, and can I trust this genome?**

The workflow therefore automatically collects information including:

- input-read QC;
- MultiQC results;
- assembly statistics;
- genome completeness;
- estimated contamination;
- taxonomic identification using skANI;
- tool versions;
- sample and assembly information; and
- the Snakemake workflow graph.

Reports can be generated in HTML, print-friendly HTML, PDF, and text formats. This turns the report into more than decoration at the end of the workflow: it becomes a compact provenance and QC record for the analysis.

## Testing the workflow on real bacterial datasets

A workflow only becomes useful when it survives real datasets rather than a handful of demonstration FASTQ files.

The [Illumina bacterial assembly workflow](https://gitlab.ilvo.be/genomics/wgs/illumina-bacterial-assembly-snakemake) has already been used in much larger analyses. One 2026 run processed **hundreds of bacterial samples** in a single workflow execution, performing assembly, BUSCO analysis, CheckM2 QC, and skANI identification for the dataset.

That kind of routine batch processing is exactly why I originally moved these analyses into Snakemake. The computer should not need me to remember which of fifteen commands comes next.

## Nanopore workflows are evolving too

The long-read side of the toolbox has also been changing. My [nanopore_only_snakemake workflow](https://gitlab.ilvo.be/stevebaeyen/nanopore_only_snakemake) provides a relatively fast route from Oxford Nanopore reads to bacterial assemblies, combining steps such as:

**NanoPlot → Filtlong/Porechop → Flye → polishing → QUAST/BUSCO/CheckM2 → skANI → report**

In a recent practical dataset, my ONT workflow produced near-closed bacterial assemblies with very high CheckM2 completeness and minimal estimated contamination, showing how useful a streamlined long-read-first workflow can be as a first step toward reference-quality genomes.

But there is another problem with long-read assembly: relying on a single assembler.

That led to the development of my [nanopore_autocycler_snakemake workflow](https://gitlab.ilvo.be/stevebaeyen/nanopore_autocycler_snakemake).

## Consensus assembly with Autocycler

Instead of asking "**which assembler is best?**", Autocycler provides a framework for combining multiple long-read assemblies into a consensus. That is particularly attractive for bacterial genomics, where chromosomes and plasmids can behave differently between assemblers.

My Snakemake implementation automates this approach together with the surrounding QC and reporting steps. The workflow is still being actively maintained: its Conda environments were updated again to the latest 0.8.1 version at the end of November 2026.

For me this represents an important change in how I think about bacterial assembly. The goal is no longer simply:

> obtain an assembly.

It is increasingly:

> generate an assembly, collect independent evidence for its quality, preserve the provenance, and make the entire process reproducible.

## Phage workflows joined the collection

The bacterial workflows have also inspired dedicated bacteriophage pipelines. For Illumina phage WGS, the [Illumina phage workflow](https://gitlab.ilvo.be/stevebaeyen/phage_assembly_snakemake) combines paired-end read processing and assembly with tools such as **fastp, Shovill/SPAdes, QUAST, VirSorter2, and CheckV**, followed by automated reporting. A separate [Nanopore phage workflow](https://gitlab.ilvo.be/stevebaeyen/phage-nanopore-assembly-snakemake) extends the same reproducible approach to long-read datasets.

These pipelines required slightly different design decisions from bacterial genome assembly. A tool or QC criterion that makes biological sense for bacteria is not automatically meaningful for a phage genome.

That sounds obvious, but it is an important lesson when building reusable workflows: **automation should encode biological reasoning, not merely automate commands.**

## Software engineering is becoming part of bioinformatics

Another area I have been working on is the less glamorous infrastructure surrounding the workflows. The repositories are increasingly moving toward:

- Git-based version control;
- tagged releases;
- declarative Conda environments;
- Snakemake linting and dry runs;
- dependency and vulnerability checking;
- secret detection;
- clearer READMEs and workflow diagrams; and
- explicit acknowledgement of AI-assisted development.

## A lesson learned: environments are part of the software

Updating these workflows has reinforced another lesson: **Conda environment files deserve the same maintenance as the Snakefile itself.**

A workflow can remain syntactically correct for years while accumulating obsolete dependencies. I have therefore been simplifying environment YAML files where possible and reviewing package versions more systematically. I have also started checking Python environments for known vulnerabilities due to recent concerns in the ecosystem.

Dependency management may not be the most exciting part of bacterial genomics, but it is part of maintaining scientific software responsibly.

## Where the workflows are heading

My current direction is less about creating yet another assembly script and more about building a small collection of maintainable genomics workflows:

- **Illumina reads → reproducible bacterial assembly and QC**
- **Nanopore reads → long-read assembly and QC**
- **Nanopore reads → multi-assembler consensus**
- **Phage reads → phage-specific assembly and QC**
- **Assemblies → specialised downstream genomics analyses**

The common components are becoming just as important as the individual bioinformatics tools: Conda environments, configuration files, automated reports, reproducible environments, version tracking, and documented releases.

There will undoubtedly be another tool update next month. That's bioinformatics.

But ideally, updating one component should no longer require rebuilding the entire analysis from scratch.

And that might be the most important upgrade of all.

I'm also considering migrating some of my existing or new workflows to Nextflow. This would allow me to leverage its strong support for reproducible and scalable pipeline execution, while still maintaining the same principles of environment management and version tracking.

I wonder what the users of my workflows and readers of this blog will think about these changes. Will they appreciate the increased focus on maintainability and reproducibility, or will it be seen as an unnecessary complication? Tell me in the comments or email me directly!

Ultimately, my goal is to make bioinformatics pipelines that are not only scientifically robust but also easier to maintain and extend over time. If that means adopting new tools or practices, I am willing to take that step.

And hopefully this will benefit non-bioinformatics users as well, by providing more reliable and easier-to-use workflows.
