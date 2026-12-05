# syntax=docker/dockerfile:1
#
# Rock R Server Dockerfile with DataSHIELD Margin Idiom profile
#
# https://github.com/datashield/docker-rock
#

# R 4.5.3, Rock 2.2.1
FROM datashield/rock-base:6.3.5-R4.5.3

ENV DSTIDYVERSE_VERSION=v1.2.2
ENV DSCODA_VERSION=v0.2.0-dev
ENV DSSURVIVAL_VERSION=v2.3.0-dev
ENV DSBASE_VERSION=v6.3.6-dev

ENV ROCK_LIB=/var/lib/rock/R/library

# Update of packages
RUN apt-get update -y; apt-get upgrade -y; apt-get autoremove -y && \
    R -q -e "install.packages('ranger')"; R -q -e "update.packages()"

# Install new R packages
# dsBase
RUN --mount=type=secret,id=GITHUB_PAT,env=GITHUB_PAT Rscript -e "remotes::install_github('datashield/dsBase', ref = '$DSBASE_VERSION', dependencies = TRUE, upgrade = FALSE, lib = '$ROCK_LIB')" && \
# dsCoda
    Rscript -e "remotes::install_github('datashield/dsCoda', ref = '$DSCODA_VERSION', dependencies = TRUE, upgrade = FALSE, lib = '$ROCK_LIB')" && \
# dsSurvival
    Rscript -e "remotes::install_github('datashield/dsSurvival', ref = '$DSSURVIVAL_VERSION', dependencies = TRUE, upgrade = FALSE, lib = '$ROCK_LIB')" && \
# dsTidyverse
    Rscript -e "remotes::install_github('molgenis/ds-tidyverse', ref = '$DSTIDYVERSE_VERSION', dependencies = TRUE, upgrade = FALSE, lib = '$ROCK_LIB')" && \
    chown -R rock $ROCK_LIB
