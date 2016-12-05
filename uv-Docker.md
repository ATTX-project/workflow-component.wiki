# ATTX-Project Implementation of Unified Views as Docker-Compose
Our implementation is based on UnifiedViews Version 2.3.0, on a JRE8 environment.

The tool uses data processing pipelines for obtaining, processing, and storing RDF data;
makes data processing highly customizable by allowing to use custom plugins -- data processing units (DPUs) -- on the pipelines. It also provides monitoring, debugging, and scheduling of ETL tasks.

## How to get started
Please refer to the README.md file @ https://github.com/ATTX-project/etl/tree/feature-uv-docker/unifiedViews/uv-Docker/docker-unified-views-feature-modular

## How to add your own DPU JARs to UnifiedViews
`$ docker run --rm -v /your/dpu/directory:/dpus --link dockerunifiedviewsfeaturemodular_frontend_1:frontend tenforce/unified-views-add-dpus`

