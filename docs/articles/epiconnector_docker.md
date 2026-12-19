# Containerized NHANES

## Goal

In this vignette, I will walk through how to run the Epiconnector NHANES
Docker image and use the nhanesA package inside it to pull NHANES tables
and process them into a dataset.

## The container concept

A container is an environment that acts as a snapshot of the current
version of software, data, and packages. It is this characteristic that
makes containerization a solution for the reproducibility problem
described in the introduction. A Docker container image is a
lightweight, standalone, executable package of software that includes
everything needed to run an application: code, runtime, system tools,
system libraries and settings ([Docker Inc.
2025](#ref-DockerContainer)).

## Images, containers, VMs

An image is a read-only template identified with a name and tag, and a
container is an instance of an image. Each container starts from the
same original state. In this analysis, I use the Epiconnector image,
which includes R, a server, tidyverse packages, and the PostgreSQL
database of NHANES data. Docker adds another degree of reproducibility
by running a Linux virtual machine in the background. VMs emulate an
entire computer, allowing the operating system to be versioned as well
([Wikipedia contributors 2026](#ref-WikiVM)). Below are some details of
what I’m running:

| Specification        | Value                                               |
|----------------------|-----------------------------------------------------|
| Image                | `epiconnector/nhanes-postgresql:0.14.0`             |
| Digest               | `sha256:18df5684543d...daa89d9`                     |
| NHANES snapshot date | 2025-10-13                                          |
| Base image           | `rocker/tidyverse`                                  |
| R / nhanesA          | 4.5.1 / 1.4.1                                       |
| Download / disk size | about 5.9 GB / 29.4 GB                              |
| Platform             | linux/amd64 (runs under emulation on Apple Silicon) |

## How to connect to the Epiconnector image\*

### Step 0: Install Docker Desktop

Download Docker Desktop from docker.com, install it, and open it so it
is running in the background.

On an Apple Silicon Mac, open Docker Desktop’s Settings, go to General,
and turn on “Use Rosetta for x86_64/amd64 emulation on Apple Silicon.”
The image is only built for Intel-style (amd64) processors, so Macs with
M-series chips have to emulate it. Without Rosetta, it runs much more
slowly.

### Step 1: Pull the image

``` bash
docker pull --platform=linux/amd64 epiconnector/nhanes-postgresql:0.14.0
```

This downloads the image from Docker Hub. It’s about 6 GB, so do it on a
good internet connection. The `--platform=linux/amd64` flag tells Docker
which version of the image to get, which matters on Apple Silicon. You
only need to pull once; after that, the image stays on your computer.

### Step 2: Confirm the download

``` bash
docker images epiconnector/nhanes-postgresql
```

This lists the image if it downloaded correctly. When I ran it, the
image took up 29.4 GB on disk, so make sure you have room before
pulling.

### Step 3: Start the container

``` bash
docker run --rm --name nhanes-pg -d \
  --platform=linux/amd64 \
  -p 8787:8787 \
  -v "/Users/kalebbuchmiller/Documents/School/Fall 2026/Data Science/dsfinalproj:/HostData" \
  -e 'CONTAINER_USER_USERNAME=test' \
  -e 'CONTAINER_USER_PASSWORD=test' \
  epiconnector/nhanes-postgresql:0.14.0
```

This starts a container from the image. Replace the path after `-v` with
the path to your own project folder, and keep the quotes if the path has
spaces in it. Here’s what each part does:

| Part | What it does |
|----|----|
| `--rm` | Deletes the container when it stops |
| `--name nhanes-pg` | Gives the container a name so it’s easy to refer to |
| `-d` | Runs it in the background |
| `--platform=linux/amd64` | Uses the amd64 version of the image |
| `-p 8787:8787` | Makes RStudio available at `localhost:8787` |
| `-v ...:/HostData` | Links my project folder to `/HostData` inside the container |
| `-e ...` | Sets the RStudio username and password |

If it works, Docker prints a long container ID.

### Step 4: Check that it’s running

``` bash
docker ps --filter name=nhanes-pg
```

This shows the container’s status. You want to see “Up” and the port
mapping `0.0.0.0:8787->8787/tcp`.

### Step 5: Record the versions

``` bash
docker exec nhanes-pg cat /tmp/COLLECTION_DATE
docker exec nhanes-pg Rscript -e 'cat(R.version.string, "\n"); cat("nhanesA", as.character(packageVersion("nhanesA")), "\n")'
```

`docker exec` runs a command inside the container without opening it.
The first line shows the date the NHANES data snapshot was collected
(2025-10-13). The second shows the R and nhanesA versions inside the
container (R 4.5.1 and nhanesA 1.4.1). These are worth recording so
someone else can reproduce your work.

### Step 6: Open RStudio

Go to `http://localhost:8787` in your browser and log in with the
username and password from Step 3 (`test` / `test`).

On my Mac, this took a few minutes to load the first time because of the
emulation. If the page doesn’t load, wait a bit and refresh.

### Step 7: Test nhanesA

``` r

library(nhanesA)
system.time(demo <- nhanes("DEMO_L"))
dim(demo)
```

Run this in the RStudio window from Step 6. I turned off my wifi before
running it to make sure the data was coming from the container’s local
database and not the CDC website. It loaded the 2021 to 2023
demographics table (11,933 participants, 27 variables) in under 0.2
seconds.

### Step 8: Stop the container

``` bash
docker stop nhanes-pg
```

This shuts the container down when you’re done. Because of `--rm`, the
container is deleted, but the image stays on your computer and anything
you saved to `/HostData` stays in your project folder. To start again,
rerun Step 3.

\**This summary of my steps was made with the assistance of Claude AI,
which added additional context that is useful for those new to
containerization. It is proof-read and provides an accurate
representation of the necessary steps.*

### References

Docker Inc. 2025. *What Is a Container?*
<https://www.docker.com/resources/what-container/>.

Wikipedia contributors. 2026. *Virtual Machine*. Wikipedia, The Free
Encyclopedia. <https://en.wikipedia.org/wiki/Virtual_machine>.
