Tropical Forest Recovery: A Methodological Guide
================
Tessa Forth ([Remote Sensing Laboratory of McMaster
University](https://remotesensing-mcmaster.org/))

Welcome! This is a methodological guide for studying tropical forest
recovery through remote sensing. This is part of an M.Sc. thesis project
affiliated with McMaster University’s School of Earth, Environment and
Society. This repository and guide were created as the final deliverable
for the course
[GEO-712](https://github.com/paezha/Reproducible-Research-Workflow).

Below, find an introductory summary of the project and learn how to
navigate this repository *([jump to
section](https://github.com/fortht-mac/tropicalforestrecovery-guide#navigating-this-guide))*.

------------------------------------------------------------------------

## Biomass recovery across diverse tropical forests in an era of deforestation and global change

### The Issue

Tropical forests are critical contributors to the terrestrial carbon (C)
sink. Their rich biomass supports forest function and offsets
atmospheric C emissions, counteracting climate change. Yet disturbance
is widespread in the tropics. Affected forests must gradually regrow if
they are to restore their former C stocks and climate services, but
recovery rates depend on environmental and climatic influences that
range across the tropics. With gaps in global data, we have yet to fully
understand whether and how quickly tropical forests recover after severe
disturbance.

### The Project

This project leverages remote sensing to assess how biomass recovers
across worldwide tropical forests. We integrate the best available
biomass data, from 3D satellite laser scanning, in tandem with several
cutting-edge forest maps that monitor disturbance from historical
satellite records. Synthesizing these data, we can model the
relationship between biomass and forest age.

##### Objectives

1.  Quantify regrowth rates after severe disturbance.
2.  Estimate the time needed to reach old-growth biomass levels.
3.  Examine how drivers of recovery vary around the globe.

##### Hypothesis

Tropical forests have the greatest biomass return potential in warm
areas with high water availability, conditions that may support faster
recovery as global change elevates CO2 concentrations and nitrogen
deposition.

### The Impact

This research will fill knowledge gaps in quantifying biomass change,
and will bring novel pan-tropical detail to offer unprecedented insight
into why some tropical forests may fail to recover. The biomass-age
modelling approach and multi-source synthesis expand how far back we can
monitor biomass at large scales. Findings will support the global need
for dynamic forest C inventories and inform ecoregion-specific
priorities for conservation and restoration.

------------------------------------------------------------------------

## Navigating this Guide

This repository provides all the resources needed to replicate the
study’s methods, as of Fall 2026. It starts with data acquisition, leads
to data filtering and post-processing, and ends with preliminary
visualization.

### Repository Structure

``` bash
tropicalforestrecovery-guide
├── .gitignore
├── .Rhistory
├── documentation
├── scripts
|   └── about.Rmd
|   └── accesslinks.Rmd 
|   └── rawscripts
|       └── 01-gee_acquire_biomass.txt
|       └── 02-gee_acquire_height.txt
|       └── 03-colab_process_results.txt
├── x-notes
|   └── notes-repositorysetup.Rmd
├── README.md
├── README.Rmd
  ├──
   ├── 
```

### How to Start/Follow

1.  Read through the README to learn about the project and how to
    navigate this guide (Congrats - you’ve already done this step!)
2.  

### The Outcome

By following all the steps, you will produce report-worthy **statistical
tables and graphical figures describing the relationship between forest
age and growth, across all pan-tropical forests.** You can frame growth
as biomass or as height and compare multiple data sources’ outputs for
either metric. You can also generate results across different scales:
ecoregion scale, continent and ecological zone, and global ecological
zone.
