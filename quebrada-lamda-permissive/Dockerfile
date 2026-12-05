# syntax=docker/dockerfile:1
#
# Rock R Server Dockerfile with DataSHIELD Quebrada Lamda permissive profile
#
# https://github.com/datashield/docker-rock
#

FROM datashield/rock-quebrada-lamda:latest

ENV DSBASE_VERSION=v6.3.4-permissive

ENV ROCK_LIB=/var/lib/rock/R/library

# dsBase
RUN --mount=type=secret,id=GITHUB_PAT,env=GITHUB_PAT Rscript -e "remotes::install_github('datashield/dsBase', ref = '$DSBASE_VERSION', dependencies = TRUE, upgrade = FALSE, lib = '$ROCK_LIB')" && \
  chown -R rock $ROCK_LIB
