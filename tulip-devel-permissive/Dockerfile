# syntax=docker/dockerfile:1
#
# Rock R Server Dockerfile with DataSHIELD Tulip Donkey permissive profile
#
# https://github.com/datashield/docker-rock
#

FROM datashield/rock-tulip-devel:1.1.0

ENV DSBASE_VERSION=v7.0-dev-permissive

ENV ROCK_LIB=/var/lib/rock/R/library

# dsBase
RUN --mount=type=secret,id=GITHUB_PAT,env=GITHUB_PAT Rscript -e "remotes::install_github('datashield/dsBase', ref = '$DSBASE_VERSION', dependencies = TRUE, upgrade = FALSE, lib = '$ROCK_LIB')" && \
  chown -R rock $ROCK_LIB
