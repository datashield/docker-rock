# syntax=docker/dockerfile:1
#
# Rock R Server Dockerfile with DataSHIELD Margin Hammer Permissive profile
#
# https://github.com/datashield/docker-rock
#

# R 4.5.0, Rock 2.1.6
FROM datashield/rock-margin-idiom:2.2.0

ENV DSBASE_VERSION=v6.3.5-dev-permissive

ENV ROCK_LIB=/var/lib/rock/R/library

# Update of packages
RUN apt-get update -y
RUN apt-get upgrade -y
RUN R -q -e "update.packages()"

# Install new R packages
# dsBase
RUN --mount=type=secret,id=GITHUB_PAT,env=GITHUB_PAT Rscript -e "remotes::install_github('datashield/dsBase', ref = '$DSBASE_VERSION', dependencies = TRUE, upgrade = FALSE, lib = '$ROCK_LIB')" && \
  chown -R rock $ROCK_LIB
