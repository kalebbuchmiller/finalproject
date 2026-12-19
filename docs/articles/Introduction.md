# Introduction to NHANES, Containerization, and Analysis

## Overview

This project shows how to work with the most recent cycle of the
National Health and Nutrition Examination Survey (NHANES) in R, using a
containerized environment from the Epiconnector project. It is organized
as two vignettes. The first covers the environment itself, introducing
the lay audience to what a container is, how to launch the Epiconnector
NHANES image, and how to use the nhanesA package inside it to pull and
process data into a form that is ready for typical EDA. The second uses
that data to examine the relationship between income group and mortality
by state in U.S. adults.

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
a PostgreSQL database loaded with public NHANES data. Inside the
container, the “nhanesA” package mentioned above will read from the
local database instead of the CDC website, without changes to the user’s
code. This allows for a fixed image of the data.

The current image (as of 12/18/26) can be found here:

Current image name and tag (last seen:
epiconnector/nhanes-postgresql:0.14.0; check
github.com/epiconnector/nhanes-postgres). // Which tables are excluded
from the database (README lists youth survey, DXA, and some pre-pandemic
tables)?

## Acknowledgments and references
