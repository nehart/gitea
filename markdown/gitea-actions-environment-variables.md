<div align="center">
  <h1 style="border-bottom: 0px;"> ENVIRONMENTAL VARIABLES IN WORKFLOWS </h1>
  <p> This tutorial was written by Norbert EHART (norbert@ehart.net) in 2025 and is licensed under the CC-BY license. </p>
  <hr>
</div>

***ENVIRONMENTAL VARIABLES*** are named values that provide information and configuration settings to running programs and processes, affecting their behavior and runtime environment. They are commonly used to store system-specific details, user settings, or application-specific data and are a standard feature across most modern operating systems. In workflows are a fundamental way to manage dynamic data and inject configuration into your ***CI/CD*** pipelines.

## PRE-DEFINED VARIABLES

***GITEA*** automatically injects a set of predefined variables into every workflow run. These provide useful context about the event.

|   |   |
|:--|:--|
| gitea.actor | The username of the user who initiated the workflow. (f.e. `root`) |
| gitea.event_name | The name of the event that triggered the workflow.	(f.e. `push`) |
| gitea.ref | The branch or tag ref that triggered the workflow run. (f.e. `refs/heads/main`) |
| gitea.server_url | The url of the GITEA instance. (f.e. `https://git.example.com`) |
| gitea.repository | The owner and repository name. (f.e. `testuser/my-repo`) |
| gitea.repository_owner | N/A (f.e. `testuser`) |
| gitea.workspace | The default working directory on the runner. (f.e. `/workspace`) |
| gitea.sha | The commit SHA that triggered the workflow. (f.e. `ffac537e6cbbf934b08745a378932722df287a53`) |
| gitea.ref_name | the branch or tag name (f.e. `v2.1.23`) |
| gitea.event.repository.name | the repo name (f.e. `my-repo`) |

```
on: {push: {tags: ['v*']}}

jobs:
  job01:
    container: "docker.io/node:latest"
    steps:
      - uses: https://gitea.com/actions/checkout@v4
        with:
          repository: '${{ gitea.repository }}'
          ref: '${{ gitea.ref }}'
```

## USER-DEFINED VARIABLES

It is possible to create user-defined variables at the user, organization, and repository levels. The level of the variable is dependent on the location of its creation. It is important to note that if a variable is created, the key will be converted to uppercase characters. Therefore, it is necessary to use the uppercase characters in the YAML file. The following rules apply to variable names.

  * They can only contain alphanumeric characters (`[a-z], [A-Z], [0-9]`) or underscores (`_`). 
  * They can not contain spaces.
  * They must not start with the `GITHUB_`, `GITEA_`, or `CI` prefix.
  * They must not start with a number.

The user-defined variables will then be populated in the `vars` context. These can be accessed through expressions such as `${{ vars.[]]}}` in the workflow. In the event of a variable being assigned the same name at multiple levels, precedence is given to the variable at the lowest level. For example, if a repository variable and an organization variable are both assigned the same name, the repository variable overrides the organization variable.

```
on: {push: {tags: ['v*']}}

jobs:
  job01:
    container: "docker.io/node:latest"
    steps:
      - uses: https://gitea.com/actions/checkout@v4
        with:
          repository: '${{ gitea.repository }}'
          ref: '${{ gitea.ref }}'
      - run: echo "${{ vars.INFO }}"
```

## SECRET VARIABLES

The secret variables allow you to store sensitive information in your user, organization, or repository. The naming and precedence rules are identical to those applied to user-defined variables. These variables will be populated in the `secrets` context. These can be accessed through expressions such as `${{ secrets.[]]}$` in the workflow.

```
on: {push: {tags: ['v*']}}

jobs:
  job01:
    container: "docker.io/node:latest"
    steps:
      - uses: https://gitea.com/actions/checkout@v4
        with:
          repository: '${{ gitea.repository }}'
          ref: '${{ gitea.ref }}'
          token: '${{ secrets.API_KEY }}'
      - run: echo "${{ vars.INFO }}"
```

## ENVIRONMENTAL VARIABLES DURING RUNTIME

In advanced ***CI/CD*** scenarios, there may be a requirement to generate ***ENVIRONMENTAL VARIABLES*** dynamically. In order to achieve this, it is necessary to define or update the ***ENVIRONMENTAL VARIABLE*** and write both the name and the value to the `GITEA_ENV` environment file. It can then be accessed throughout the rest of the job using an expression like `${{ env.[] }}`.

```
on: {push: {tags: ['v*']}}

jobs:
  job01:
    container: "docker.io/node:latest"
    steps:
      - uses: https://gitea.com/actions/checkout@v4
        with:
          repository: '${{ gitea.repository }}'
          ref: '${{ gitea.ref }}'
          token: '${{ secrets.API_KEY }}'
      - run: echo "date=$(date '+%s')" >>$GITEA_ENV
      - run: echo "${{ env.date }}"
```

## REFERENCES

  * https://medium.com/chingu/an-introduction-to-environment-variables-and-how-to-use-them-f602f66d15fa.
  * https://www.youtube.com/watch?v=4zsdRlELueo&t=45s
  * https://www.telerik.com/blogs/beginners-guide-environment-variables
  * https://wiki.archlinux.org/title/Environment_variables
  * https://www.hypertest.co/software-development/github-actions-environment-variables
  * https://graphite.dev/guides/github-actions-env-variables
  * https://www.sciencedirect.com/topics/computer-science/environment-variable
  * https://docs.gitea.com/usage/actions/actions-variables
  * https://docs.gitea.com/usage/actions/secrets
  * https://blog.gitea.com/hacking-on-gitea-actions/
  * https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands
  * https://www.kenmuse.com/blog/using-dynamic-environment-variables-with-github/
  * https://stackoverflow.com/questions/57968497
  * https://stackoverflow.com/questions/67503656