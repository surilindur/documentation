# Hosting the services

The source code for all IDSM components is published online on GitHub,
alongside the necessary instructions and notes for the deployment process,
which makes it possible to run the service locally or to deploy it on a server.

!!! warning

    IDSM is not designed to run locally on a personal computer or small server.
    It consists of a number of components, and its overall installation involves many steps.
    A loaded dataset is often very large, and the system tries to update it atomically,
    which requires a large amount of resources.
    For example, updating data from PubChemRDF can take up to two days and consume 1 TB of RAM.

## Software components

IDSM consists of the following components:

| Component                                        | Description                                                          |
|:-------------------------------------------------|:---------------------------------------------------------------------|
| [chemweb](https://github.com/idsm-src/chemweb)   | IDSM SPARQL engine                                                   |
| [pgms](https://github.com/idsm-src/pgms)         | PostgreSQL extension for mass spectrometry                           |
| [pgsparql](https://github.com/idsm-src/pgsparql) | PostgreSQL extension for IDSM SPARQL engine support                  |
| [sachem](https://github.com/idsm-src/sachem)     | PostgreSQL extension for chemical substructure and similarity search |
| [loaders](https://github.com/idsm-src/loaders)   | IDSM dataset loaders                                                 |
| [notes](https://github.com/idsm-src/notes)       | IDSM installation notes                                              |
| [website](https://github.com/idsm-src/website)   | IDSM website (not needed for local use)                              |

## Docker

The installation notes contain an [example for Docker](https://github.com/idsm-src/notes/tree/develop/examples/docker/ms)
that allows a user to run a subset of IDSM locally.
This subset includes data from the MoNA and ISDB databases.
This example allows two Docker containers to be run using the docker compose tool.
The first container contains a PostgreSQL database with all the necessary extensions.
The second container is built on top of Apache Tomcat and includes the IDSM SPARQL engine itself.

To run the containers, use the following command:

```bash
docker compose -f notes/examples/docker/ms/compose.yaml up -d
```

Once started, the SPARQL endpoint is available at [http://localhost:8080/sparql/](http://localhost:8080/sparql/).

After starting the containers, the database is empty. Use the following command to load data from ISDB:

```bash
docker compose -f notes/examples/docker/ms/compose.yaml exec db /usr/bin/load-isdb.sh
```

And the following command to load data from MoNA:

```bash
docker compose -f notes/examples/docker/ms/compose.yaml exec db /usr/bin/load-mona.sh
```

Note that at least 64 GB of RAM is required to load the data.
