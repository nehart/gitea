<div align="center">
  <h1> CREATING A COMPOSITE WORKFLOW </h1>
  <p> This tutorial was written by Norbert EHART (norbert@ehart.net) in 2025 and is licensed under the CC-BY license. </p>
  <hr>
</div>

***COMPOSITE WORKFLOWS*** allow you to avoid duplication by enabling you to collect a series of workflow job steps into a single action, which can then be run as a single job step in multiple workflows. The only necessary file for a ***COMPOSITE WORKFLOW*** is called `action.yml`, and it must be contained within the root of a public ***GIT*** repository.

```
name: 'COMPOSITE WORKFLOW'
description: 'CREATING A COMPOSITE WORKFLOW'
author: 'Norbert EHART <norbert@ehart.net>'

inputs:
  name:
    description: 'THE NAME OF THE USER'
    required: true
    default: 'JOHN'
  app:
    description: 'THE APP TO INSTALL'
    required: true
    default: 'python3'

runs:
  using: "composite"
  steps:
    - run: echo "Hello ${{ inputs.name }}."
      shell: bash
    - run: apt update; apt install -y ${{ inputs.app }}
      shell: bash
      if: ${{ github.event_name == 'pull_request' && github.event.action == 'unassigned' }}
    - run: echo "date=$(date '+%s')" >>$GITHUB_ENV
      shell: bash
```

The ***name (string)*** and ***description (string)*** parameters are required, whereas the ***author (string)*** parameter is optional. The optional ***inputs.[]*** parameters allow you to specify data that the workflow will use during runtime by creating an environment variable for the input. The value of this environment variable can be used anywhere in the workflow using the format ***${{inputs.[]}}***. The ***inputs.[].description (string)*** parameter is required, whereas the ***inputs.[].required (boolean)*** and ***inputs.[].default (string)*** parameters are optional. The ***runs.using (string)*** parameter must be set to ***composite*** to indicate that this is a ***COMPOSITE WORKFLOW*** and not a ***JavaScript WORKFLOW***. The ***runs.steps.[]*** parameter is required and specifies the commands that you want to use for your workflow. These can be either ***runs.steps.run*** or ***runs.steps.uses***.

By referencing a specific tag (e.g. v1.2.0) in your ***COMPOSITE WORKFLOWS***, you enable users to always use the same workflow. This prevents unexpected changes or errors that could occur if you were simply pointing to a constantly maintained branch.

```
git tag -a -m "" v1
```

```
git push --follow-tags
```

In order to use a ***COMPOSITE WORKFLOW***, provide the link to the ***GIT*** repository and the tag that you want to use.

```
on: [push]

jobs:
  composite_workflow:
    container: "docker.io/debian:latest"
    steps:
      - uses: https://git.ans.co.at/nehart/gitea-tutorials@V1.8
        with:
          name: 'Norbert'
          app: 'git'
      - run: echo "${{ env.date }}"
```

## REFERENCES

  * https://docs.github.com/en/actions/tutorials/create-actions/create-a-composite-action
  * https://docs.github.com/en/actions/concepts/workflows-and-actions/reusing-workflow-configurations
  * https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax
  * https://github.com/imgurbot12/prbot/blob/master/action.yaml
  * https://medium.com/@burgessj247/git-tagging-how-to-use-them-for-success-0e96ada9dec8
  * https://earthly.dev/blog/composite-actions-github/
  * https://docs.github.com/en/actions/concepts/workflows-and-actions/custom-actions#using-release-management-for-actions