# btc-cirro-production-pipelines
Central repository for production Cirro pipeline configurations

## Objective
To enable large scale, multi-modal analyses on the Cirro platform, this repository hosts Cirro configurations of pipelines deemed "production-ready":
- adapted for cloud computing (AWS Batch or HealthOmics) and tested on Cirro
- pinned to a stable release
- well-documented for use by the community
- ready to analyze at scale

Centralizing production-ready configurations provides the following benefits:
- separation from development versions of pipelines
- maintenance and standardization across all production pipelines
- unit and integration testing

## Requirements for Production pipelines
- Migrated to [Structured Inputs](https://docs.cirro.bio/pipelines/configuring-pipeline/#sample-sheets-and-other-structured-inputs), as well as key features of the Cirro platform as they are released
- Pinned to a specific commit hash or release tag
- Included [process-definition.json](https://github.com/CirroBio/Cirro-pipelines/blob/main/schemas/process-definition.schema.json) in the config folder
  - While `process-definition.json` is optional for setting up a pipeline on the Cirro UI, having this JSON allows for standardized implementation of pipelines via SDK
  - `process-definition.json` requirements:
    - `"id"`: `"btc-production-{pipeline name}"`
    - `"fileMappingRules"`: fill out as appropriate for pipeline outputs, taking into consideration downstream pipelines. See [example](https://github.com/CirroBio/Cirro-pipelines/blob/61b783a1381ec91c17dcc928300669c47fcfd05c/nf-core/rnaseq/3.1/process-definition.json#L35)
- Pipeline containers and source code must have a copy accessible to Break *Through* Cancer

## Structure of Configuration Repository
Production-ready Cirro configs should be nested under one of two categories, depending on the maintainer of the underlying pipeline:
- `btc`: both Cirro config and pipeline are developed and maintained by a member of the Break *Through* Cancer community
- `external`: the Cirro config is a wrapper for a pipeline that is maintained outside of Break *Through* Cancer (eg. nf-core, gatk)

Multiple Cirro configs for the same pipeline (eg. for different subsets of modules/parameters), should be placed under a single parent directory for the pipeline.

## Implementation of Production Pipeline Configurations on Cirro
Production configurations will be set up on Cirro by central Break *Through* Cancer staff. Pipeline developers will be added to configs as maintainers as needed.