# syntax=docker/dockerfile:1
#
# Rock R Server Dockerfile for 'molgenis rock base permissive' profile
#
# https://github.com/datashield/docker-rock
#

# Use 'datashield/molgenis-rock-base:3.0.0'
FROM datashield/molgenis-rock-base:4.1.0

ENV DSBASE_VERSION=v6.3.5-permissive

ENV ROCK_LIB=/var/lib/rock/R/library

# Create Labels

LABEL dsBase=$DSBASE_VERSION

# Update of packages - dsBase
RUN --mount=type=secret,id=GITHUB_PAT,env=GITHUB_PAT Rscript -e "remotes::install_github('datashield/dsBase', ref = '$DSBASE_VERSION', dependencies = TRUE, upgrade = FALSE, lib = '$ROCK_LIB')" && \
    chown -R rock $ROCK_LIB
