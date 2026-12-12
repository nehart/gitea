<div align="center">
  <h1> INTRODUCTION </h1>
  <p> This tutorial was written by Norbert EHART (norbert@ehart.net) in 2026 and licensed under the CC-BY license </p>
  <hr>
</div>


Gitea-Actions is a CI/CD Automation tool, like Github-Actions. It uses the GITEA-RUNNER as its medium of running the desired workflows. It does this, by creating one or more containers that the jobs run inside of. When a job is done, the container is deleted again, and the runner is now ready for the next job.

First of all, you need a Gitea instance. Since 1.21.0, Actions are enabled by default. If you are using versions before 1.21.0, you need to add the following to the configuration file to enable it:

```
[actions]
ENABLED=true
```

A workflow is a configurable automated process made up of one or more jobs. You must create a YAML file to define your workflow configuration.

Workflow files use YAML syntax, and must have either a .yml or .yaml file extension. You must store workflow files in the .gitea/workflows directory of your repository. You can have multiple workflow files in the same repository, and they will all be processed by GITEA-ACTIONS.

The `.gitea/workflows` folder of the repository must contain the workflow definitions, which define a series of jobs triggered by events in the repository. These workflow definitions must be written in ***YAML*** format. All files with a `.yaml` extension placed in this folder will be automatically executed.

```
on: [push]

jobs:
  job01:
    runs-on: docker
    container: docker.io/node:latest
    steps:
      - uses: https://gitea.com/actions/checkout@v4
      - run: ls -lash
```

The `on: [push]` parameter is used to specify that the workflow will be triggered when commits are pushed to this repository.

The `jobs.[].runs-on: []` parameter specifies which ***GITEA RUNNER(S)*** can be used. In particular, which ***GITEA RUNNER(S)*** marked with the specified label. If the `jobs.[].runs-on: []` attribute is omitted, all available ***GITEA RUNNER(S)*** can be used. The first ***GITEA RUNNER*** who accepts the job is the one who carries the tasks out the specified tasks (commands) in the `jobs.[].steps` parameter. If a task is completed with an exit code of 0, it is considered successfully completed. Conversely, if the task is completed with an exit code other than 0, it is considered unsuccessful. The labels can be adjusted within the Gitea runner configuration file (`/etc/act_runner.yaml`). The detail process for configuring labels is outlined in the [***GITEA DOCUMENTATION***](https://docs.gitea.com/usage/actions/design).

```
[...]

runner:
  labels:
    - "linux:docker://docker.io/debian:latest"
    - "docker:docker://docker.io/debian:latest"

[...]
```

In order to override the default container image associated with a label, the parameter `jobs.[].container: []` can be used to specify the image that is intended for use.

By default, the repository is not cloned into the container. In order to access the files from the repository, this must be done. Fortunately, there is a workflow script (`https://gitea.com/actions/checkout@v4`) for this particular task. This script gets downloaded and executed. 

## REFERENCES

  * https://docs.gitea.com/usage/actions/quickstart
  * https://about.gitea.com/products/runner/
  * https://docs.gitea.com/usage/actions/design
  * https://docs.gitea.com/usage/actions/faq
  * https://mortylen.hashnode.dev/gitea-self-hosted-workflow-action-for-ci
  * https://paulelser.com/blog/gitea-actions
  * https://forum.gitea.com/t/runs-on-vs-container/10383/3
  * https://blog.gitea.com/hacking-on-gitea-actions/
  * https://gitea.com/gitea/act_runner/issues/427
  * https://docs.gitea.com/usage/actions/actions-variables
  * https://docs.gitea.com/usage/actions/secrets
  * https://docs.gitea.com/usage/packages/container
  * https://forum.gitea.com/t/building-container-images-inside-a-containerized-runner/10891
  * https://docs.gitea.com/next/usage/packages/overview
  * https://dragonflight.dk/posts/giteaactions/