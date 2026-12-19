# Working with the Latest NHANES Data

Working with the newest NHANES data in R usually means downloading every
table from the CDC website, which is slow and hard to reproduce. The
Epiconnector Docker image fixes this by packaging R, RStudio, and a
local database of nearly all public NHANES data into one container.

The site has three articles. The Introduction explains the project and
the data, Vignette 1 walks through running the container and pulling
tables with nhanesA, and Vignette 2 uses that data to study income and
hypertension. To follow along, you’ll need [Docker
Desktop](https://www.docker.com/products/docker-desktop/) and about 30
GB of free disk space. To learn more, visit
[epiconnector.org](https://epiconnector.org), the [nhanesA package on
CRAN](https://cran.r-project.org/package=nhanesA), or the [CDC’s NHANES
page](https://www.cdc.gov/nchs/nhanes/), and feel free to open an issue
with questions.
