# Introduction to NHANES, Containerization, and Analysis

## Overview

Throughout this project, I will demonstrate how to work with the most
recent cycle of the National Health and Nutrition Examination Survey
(NHANES) in R, using a containerized environment from the Epiconnector
project. It is organized as two vignettes. The first covers the
environment itself, introducing the lay audience to what a container is,
how to launch the Epiconnector NHANES image, and how to use the nhanesA
package inside it to pull and process data into a form that is ready for
typical EDA. The second uses that data to examine the relationship
between income and hypertension in U.S. adults, as an additional
exploration of the relationship as described in literature ([Schultz et
al. 2018](#ref-Schultz2018)). This analysis will include common
confounders such as race, sex, age, and race, and mediators such as
smoking status and BMI.

## NHANES

NHANES combines data from many sources (interviews, physical
examinations, laboratory tests, etc.) in order to provide a sample of
robust health data for the U.S. population. The idea of “continuous”
NHANES (continous collection of data, published every two years) has
been in operation since 1999, with the exception of disruptions during
COVID, while the survey itself originated in the early 1960s. These
cyclical publications include a variety of separate files.

## Current Challenges

Currently, R has an NHANES package that is neatly organized by year. It
is useful as an introduction to NHANES data and for class examples like
ours; however, this package only contains data up to around a decade
ago, making it unfeasible to perform an analysis on more recent data.

“nhanesA” is a package that allows users to download current versions of
NHANES data from their website. Still, this package alone fails to
address other common NHANES challenges. For example, NHANES files are
commonly updated, with prior versions no longer accessible.
Reproducibility becomes an issue whenever researchers want to use what
they believe to be the same data. Additionally, when looking for
patterns across years, many new data files will have fields that were
not recorded in a previous cycle, and vice versa.

## Containerized NHANES

Epiconnector is a resource actively under development to address these
challenges. It provides a Docker image containing R, RStudio Server, and
a PostgreSQL database loaded with public NHANES data ([Ale et al.
2025](#ref-Ale2025)). Inside the container, the “nhanesA” package
mentioned above will read from the local database instead of the CDC
website, without changes to the user’s code. This allows for a fixed
image of the data.

Here are some specifications for the current image used in this project:

- **Image:** `epiconnector/nhanes-postgresql:0.14.0`
- **Image digest:**
  `sha256:18df5684543d864fe26b9d1fd8469247322b1af72cfc24abe5a5c2c16daa89d9`
- **NHANES snapshot date:** October 13, 2025
- **Base image:** rocker/tidyverse (Ubuntu, R, RStudio Server,
  tidyverse)
- **Software inside the container:** R 4.5.1, nhanesA 1.4.1
- **Size:** about 5.9 GB to download and 29.4 GB on disk after unpacking
- **Platform:** linux/amd64 only. Apple Silicon Macs run it through
  Rosetta emulation, which makes startup slower (several minutes on
  first launch).
- **Ports:** 8787 (RStudio Server), 22 (SSH), 5432 (PostgreSQL); only
  8787 is needed for this project
- **Most recent cycle:** 2021 to 2023 (table suffix `_L`); the manifest
  lists 83 public tables for this cycle, including demographics
  (`DEMO_L`), blood pressure (`BPXO_L`), body measures (`BMX_L`), and
  cholesterol (`HDL_L`, `TCHOL_L`)
- **Speed:** `nhanes("DEMO_L")` (11,933 participants, 27 variables)
  loaded in under 0.2 seconds with no internet connection

| Item                 | Value                                   |
|----------------------|-----------------------------------------|
| Docker image         | `epiconnector/nhanes-postgresql:0.14.0` |
| Image digest         | `sha256:18df5684...daa89d9`             |
| NHANES snapshot date | 2025-10-13                              |
| NHANES cycle         | 2021 to 2023 (`_L`)                     |
| R version            | 4.5.1                                   |
| nhanesA version      | 1.4.1                                   |
| Date of analysis     | 2026-12-10                              |

### References

Ale, Laha, Robert Gentleman, Christopher Endres, et al. 2025. “Enhancing
Statistical Analysis of Real World Data.” *Database : The Journal of
Biological Databases and Curation* (England) 2025 (January).
<https://doi.org/10.1093/database/baaf073>.

Schultz, William M., Heval M. Kelli, John C. Lisko, et al. 2018.
“Socioeconomic Status and Cardiovascular Outcomes: Challenges and
Interventions.” *Circulation* (United States) 137 (20): 2166–78.
<https://doi.org/10.1161/CIRCULATIONAHA.117.029652>.
