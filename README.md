# Towards Automated Legal Argumentation

**MTech Thesis — Department of Computer Science and Engineering, IIT Kanpur**

- **Author:** Suyamoon Pathak (Roll No. 241110091)
- **Supervisor:** Dr. Ashutosh Modi
- **Date:** May 2026

## Overview

This thesis examines legal reasoning through Argumentation Mining on judicial decisions. It covers four tasks (clause classification, component classification, relation classification, joint classification) on the Demosthenes and ECHR datasets using transformers, graph neural networks, event-based representations, and LLM prompting. As an extension, it develops a state-of-the-art rhetorical role labelling system on MARRO D_UK and investigates cross-task transfer from rhetorical roles to argumentation mining.

## Compiling

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Requires a LaTeX distribution with `natbib`, `tcolorbox`, `subcaption`, `float`, and `booktabs` packages.

## Directory Structure

```
main.tex                  Master file (compile this)
Thesis.cls                Class file (formatting, margins, fonts)
title.tex                 Title page
references.bib            Bibliography (merged from all sources)
Biography.tex             Author bio (not included in final PDF)

Chapters/
  Chapter_1/Chapter1.tex  Introduction
  Chapter_2/Chapter2.tex  Related Work
  Chapter_3/Chapter3.tex  Datasets and Data Analysis
  Chapter_4/Chapter4.tex  Argumentation Mining
  Chapter_5/Chapter5.tex  Rhetorical Role Labelling and RR-Enhanced AM
  Chapter_6/Chapter6.tex  Conclusion and Future Work

Appendices/
  AppendixA.tex           Phase Registry and Hyperparameter Tuning
  AppendixB.tex           LLM Prompts
  AppendixC.tex           Statistical Significance Tables
  AppendixD.tex           Confusion Matrices and Loss Curves
  AppendixE.tex           Argument Graph Visualizations (40 cases)
  AppendixF.tex           Topic Modeling Detailed Results

Images/
  Chapter1/               AM pipeline figure
  Chapter2/               Argumentation theory diagram
  Chapter3/               Dataset figures, heatmaps, lexical/semantic analysis
  Chapter4/               Graph structure, multi-task architecture, LLM results
  Chapter5/               RR architecture, RR-enhanced results
  AppendixD/              Confusion matrices and loss curves
  AppendixE/              All 40 argument graph visualizations
```

## Template Credits

LaTeX template originally by Utkarsh Tripathi, PhD Scholar, Department of Chemical Engineering, IIT Kanpur.
