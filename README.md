# Statistics

This repository contains the code used to analyse data generated in the Host–Microbiota Multi-omics course (Globe Institute, University of Copenhagen).

## Getting ready

The first step to begin with statistical analysis is to install R and RStudio on your laptop.

Find more information about the installation here: https://rstudio-education.github.io/hopr/starting.html

## Repository structure

The analysis workflow is organised into the following steps:

**00_Basics.Rmd**

  Short refresher of the basic R concepts and functions used in the following
  scripts (objects, vectors, tables, the pipe `%>%`, `dplyr` verbs, text
  handling, joins, `across()`, trees and saving data).

**01_prepare_data.Rmd**

  Data import, preprocessing, and generation of working objects.
  
**02_mag_catalogue.Rmd**

  Description and exploration of the MAG (metagenome-assembled genome) catalogue.
  
**03_community_composition.Rmd**

  Analysis of community composition across samples and groups.

**04_diversity.Rmd**

  Calculation and visualisation of alpha and beta diversity metrics.

**05_functional_analysis.Rmd**

  Functional profiling of the MAGs. Gene annotations are distilled into
  functional traits (GIFTs) with `distillR`, and used to build a functional
  overview of the catalogue (tree and heatmap), a functional ordination (tSNE),
  community-level functional capacity and Metabolic Capacity Index (MCI), and
  functional diversity (beta diversity and PCoA).

## How to work with the scripts

1. **Open the `.Rmd` file** in RStudio and read the text before running any code.
2. **Set the paths.** The scripts contain placeholders such as
   `"FOLDER/MY_DATA.Rdata"`, `"FOLDER/TAXONOMY.tsv"` or `"FOLDER/TREE.tree"`.
   Replace `FOLDER/...` with the path to the corresponding file on your own
   computer, for example:

   ```r
   load("/Users/yourname/hmmo/data/MY_DATA.Rdata")
   ```

   Use quotes, and keep the file name and extension exactly as they are. If R
   cannot find a file, check the spelling and the path. The `.Rdata` file that
   `01_prepare_data.Rmd` saves is the one loaded by the following scripts.
3. **Run the chunks in order**, from top to bottom (the green *play* button of
   each chunk, or `Ctrl/Cmd + Enter` line by line). Later chunks depend on
   objects created in earlier ones.
4. **Look at the outputs** (tables and plots) and try to interpret them: what
   does each result tell you about the MAGs, the samples or the groups?

## Exercises

At the end of each script there is an **Exercises** section. Write your answers
in the empty code chunks below each question, run them, and add a short
sentence explaining it.

## Submission

1. Once you have completed the exercises, **knit** the `.Rmd` file
   (*Knit* button in RStudio) to produce an HTML (or PDF) report. Make sure it
   knits without errors from start to finish; this will fail if a path has not
   been set correctly.
2. **Submit the knitted report through Absalon**, in the assignment that
   corresponds to thae exercise.
