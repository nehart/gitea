This repository maintains the ***GITEA OCI IMAGE*** for the registry [***@NORLI.BIZ***](https://git.norli.biz:8080/applications/-/packages/container/gitea-server). ***GITEA*** is a self-hosted git service written in go and the fastest way of setting up a self-hosted development service, including git hosting, code management, code review, issue tracking, project kanban, wiki, team collaboration, package registry and ***CI/CD*** which can reuse ***GITHUB*** actions.

## AUTHOR AND LICENSING

This document was written by Norbert EHART (norbert@ehart.net) in 2026 and is licensed under the CC-BY license.

## DOCUMENTATION

You can find comprehensive [documentation](https://docs.gitea.com/) on the official GITEA website. It includes installation, administration, usage, development, contributing guides, and more to help you get started.

## BRANCHES

The stable version of the project can be found in the main branch. For development purposes, a new branch should be created, which can be given any name. Once the development process is finished, the development branch must be merged into the main branch, and then deleted.

## BUILDING

In order to build the ***OCI IMAGE***, you can use the provided ***DOCKERFILE***.

```bash
docker build -t git.norli.biz:8080/applications/gitea-server:latest .
```

This local build command should only be used for testing purposes. The provided ***DOCKERFILE*** is also used by the ***CI/CD*** pipeline to build the image and push it to the registry [***@NORLI.BIZ***](https://git.norli.biz:8080/applications/-/packages/container/gitea-server). This pipeline is defined in the file `./.gitea/workflows/docker.yaml` and starts automatically when a new tag containing exactly 10 digits (for example, `2026072401`) is pushed. The 10 digits represent the build date in the format `YYYYMMDDHH` (year, month, day, hour). This 10 digits are also used as the build date in the image tag along with the version number.

## DOCKER

In order to deploy ***GITEA*** via ***DOCKER***, you can use the provided `compose.yaml` file in combination with the `environment.conf` file. The `compose.yaml` file defines the services required for the deployment, while the `environment.conf` file contains environment variables that can be customized for your specific setup.

## CONFIGURATION

Usually, the configuration of ***GITEA*** is done via the `app.ini` file. However, it is also possible to configure ***GITEA*** via environment variables. The environment variables has the form `GITEA__<SECTION>__<KEY>=<VALUE>` where `<SECTION>` is the section name in the `app.ini` file and `<KEY>` is the key name in that section. For example, the environment variable `GITEA__database__DB_TYPE` corresponds to the `DB_TYPE` key in the `[database]` section of the `app.ini` file. `<VALUE>` is the value to be assigned to the key. For example, to set the database type to `mysql`, you would use the environment variable `GITEA__database__DB_TYPE=mysql`. These settings are applied each time the docker container starts. ***GITEA*** will generate new secrets or tokens for every new installation automatically and write them into the `app.ini` file.

## REFERENCES

* https://github.com/go-gitea/gitea
* https://docs.gitea.com/installation/install-with-docker
* https://docs.gitea.com/administration/command-line
* https://docs.gitea.com/administration/config-cheat-sheet
* https://weisser-zwerg.dev/posts/digital-civil-rights-gitea
* https://mariadb.org/mariadb-server-docker-official-images-healthcheck-without-mysqladmin
