# syntax=docker/dockerfile:1
#
# Rock R Server Dockerfile for 'rock devel permissive' profile
#
# https://github.com/datashield/docker-rock
#

# Use 'datashield/rock_devel:2.0.0'
FROM datashield/rock_devel:2.0.0

ENV DSBASE_VERSION=perf-batch-1-permissive

ENV ROCK_LIB=/var/lib/rock/R/library

# Create Labels

LABEL dsBase=$DSBASE_VERSION

# Update of packages - dsBase
RUN --mount=type=secret,id=GITHUB_PAT,env=GITHUB_PAT Rscript -e "remotes::install_github('datashield/dsBase', ref = '$DSBASE_VERSION', dependencies = TRUE, upgrade = FALSE, lib = '$ROCK_LIB')" && \
    chown -R rock $ROCK_LIB
