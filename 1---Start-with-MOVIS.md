# Installation

We recommend using the web-based solution or a Docker container of MOVIS.

# Running

## Running web version

Access MOVIS on this link and start exploring your data!

## Running Docker version

You should provide at least 6GB of memory to a docker instance. To build the docker container, navigate to the MOVIS directory and enter the following command into your terminal `docker-compose build`. Then, to run this container type: `docker-compose up`. In order to access MOVIS, enter this URL [http://localhost:8501/](http://localhost:8501/) into your internet browser of choice.

# Using MOVIS

## Supported data

Currently, MOVIS supports *genomics*, *proteomics*, *metabolomics*, *transcriptomics*, and *physico-chemical* time-series data sets. Multiple types and formats of data that MOVIS supports for each omic are presented below:
- Genomics:
    - Archived FASTA files
    - Archived BIN annotation files
    - Tabular file
- Proteomics:
    - Archived FASTA files
    - Tabular file
- Metabolomics
    - Tabular file
- Transcriptomics
    - One or many tabular files
- Physico-chemical
    - Tabular file

**Archived** data sets are supported in the following formats: `TARBZ2`, `TBZ2`, `TARGZ`, `TGZ`, `TAR`, `TARXZ`, `TXZ`, `ZIP`. **Tabular** files are supported in `CSV` or `TSV` format.

## Supported data formats
