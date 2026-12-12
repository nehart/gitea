```
https://git.ans.co.at/nehart/gitea-action-checkout@v4
https://github.com/dawidd6/action-ansible-playbook@v5 --> gitea-action-ansible-playbook --> https://git.ans.co.at/nehart/gitea-action-ansible-playbook
https://gitea.com/docker/login-action@v3              --> gitea-action-docker-login ------> https://git.ans.co.at/nehart/gitea-action-docker-login
https://gitea.com/docker/build-push-action@v6 ----------> gitea-action-docker-build-push -> https://git.ans.co.at/nehart/gitea-action-docker-build-push
```

By default, the repository is not cloned into the container. In order to access the files in the repository, this must be done. Fortunately, there is an action script (''https://gitea.com/actions/checkout@v4'')for this particular task.

```
name: Gitea Actions Demo
on: {push: {tags: ['v*']}}

jobs:
  job01:
    container: "docker.io/node:latest"
    steps:
      - run: apt update
      - run: apt install -y git nodejs
      - name: clone
        uses: https://gitea.com/actions/checkout@v4
        with:
          repository: '${{ gitea.repository }}'
          ref: '${{ gitea.ref }}'
          token: '${{ secrets.TEST }}'
```

the @v4 refers to the git tag wich should be used... with the uses option you uses a  pre-packaged script is located in a separate repository The action itself contains the script (often an entrypoint.sh or a series of steps in its own action.yml).  The with: option in a uses: step is how you provide inputs to customize the behavior of the action you're calling. Every action can define a list of inputs it accepts in its action.yml file. The with: keyword in your workflow is a map where you provide values for those specific inputs. so these are variables...

## Package Registry

A package always belongs to a user or organisation, rather than a repository. The package registry is available as a public or private resource, depending on the visibility of the user or organisation. If a user or organisation is public, everyone has read access to the registry, otherwise only the user or members of the organisation have read access. Whether public or private, only the user or the organisation's admins have write access to the registry.

If you have already uploaded a package, you can link it to a repository via the settings page in the package itself. This links the entire package, not just a single version, and it will appear in the repository's package list.

## Generic Package Registry

To authenticate to the Package Registry, you need to provide custom HTTP headers or use HTTP Basic authentication. To authenticate to the Package Registry, you need to provide custom HTTP headers or use HTTP Basic authentication.

```
- run: curl --user "${{ gitea.repository_owner }}:${{ secrets.TEST }}" --upload-file "readme.md" "${{ gitea.server_url }}/api/packages/${{ gitea.repository_owner }}/generic/${{env.packname}}/${{ gitea.ref_name }}/test.md"

- run: curl --user "${{ gitea.repository_owner }}:${{ secrets.TEST }}" -X DELETE "${{ gitea.server_url }}/api/packages/${{ gitea.repository_owner }}/generic/${{env.packname}}/latest/test.md"
- run: curl --user "${{ gitea.repository_owner }}:${{ secrets.TEST }}" --upload-file "readme.md" "${{ gitea.server_url }}/api/packages/${{ gitea.repository_owner }}/generic/${{env.packname}}/latest/test.md"
```

## Container Registry

Publish Open Container Initiative compliant images for your user or organization. The container registry follows the OCI specs and supports all compatible images like Docker and Helm Charts. To work with the Container registry, you can use the tools for your specific image type. The following examples use the docker client. To push an image or if the image is in a private registry, you have to authenticate using a personal access token.

```
name: Gitea Actions Demo
on: [push]

jobs:
  job01:
    container: "docker.io/docker:latest"
    steps:
      - run: apk update
      - run: apk add --no-cache git nodejs
      - run: echo "${{ gitea.repository }}"

      - name: checkout
        uses: https://gitea.com/actions/checkout@v4
        with:
          github-server-url: ${{ gitea.server_url }}
          repository: ${{ gitea.repository }}
          ref: ${{ gitea.ref }}
          token: ${{ secrets.TEST }}

      - name: Log in to registry
        uses: https://gitea.com/docker/login-action@v3
        with:
          registry: ${{ gitea.server_url }}
          username: ${{ gitea.repository_owner }}
          password: ${{ secrets.TEST }}

      - name: haha
        run: echo "hostname=$(echo ${{ gitea.server_url }} | sed 's|https://||')" >>$GITHUB_ENV

      - name: Build and push image
        uses: https://gitea.com/docker/build-push-action@v6
        with:
          push: true
          file: ./dockerfile
          tags: ${{ env.hostname }}/${{ gitea.repository_owner }}/test:V2.0.0

      - name: Build and push image
        uses: https://gitea.com/docker/build-push-action@v6
        with:
          push: true
          file: ./dockerfile
          tags: ${{ env.hostname }}/${{ gitea.repository_owner }}/test:latest
```

## ANSIBLE

```
on: {push: {tags: ['all-[0-9]*']}}

jobs:
  deploy:
    container: "git.norli.biz:8080/applications/ansible:latest"
    steps:
      - name: "clone_repository"
        uses: "https://git.norli.biz:8080/gitea-action-workflows/checkout@v4"
        with:
          repository: "${{ gitea.repository }}"
          token: "${{ secrets.GTEA_API_ROOT }}"
      - name: "execute_ansible_playbook"
        run: |
          export ANSIBLE_INVENTORY='./configs/ansible/inventory.cfg'
          export ANSIBLE_CONFIG='./configs/ansible/ansible.cfg'

          mkdir -p ~/.ssh
          echo "${{ secrets.SSH_KEY_ROOT }}" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519

          ansible-playbook ./playbooks/prodprodsrv.yaml
```

## REFERENCES 

  * https://paulelser.com/blog/gitea-actions
  * https://mortylen.hashnode.dev/gitea-self-hosted-workflow-action-for-ci
  * https://forum.gitea.com/t/runs-on-vs-container/10383/3
  * https://blog.gitea.com/hacking-on-gitea-actions/
  * https://gitea.com/gitea/act_runner/issues/427
  * https://docs.gitea.com/usage/packages/container
  * https://forum.gitea.com/t/building-container-images-inside-a-containerized-runner/10891
  * https://docs.gitea.com/next/usage/packages/overview