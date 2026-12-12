## AUTHOR AND LICENSING

This document was written by Norbert EHART ***(norbert@ehart.net)*** in 2026 and is licensed under the CC-BY license.

## INTRODUCTION

This repository contains the source code for a ***GITEA*** style that has a more modern and clean look. The installation instructions are based on the docker deployment of ***GITEA***. If you are using a different deployment method, please adapt the instructions accordingly.

## INSTALLATION

First, you need to download the style from the repository into the `public/assets/css` folder of your ***GITEA*** installation.

```
docker compose exec -it --user git gitea-server-entrypoint bash
```

```
mkdir -p /data/gitea/public/assets/css; cd $_
```

```
curl --url 'https://raw.githack.com/nehart/gitea/refs/heads/main/styles/github/config/theme-github.css' --output 'theme-github.css'
```

Then, you need to change the following environment variables in your `.env` file.

```
GITEA_THEMES_ENABLED="github"
GITEA_THEMES_DEFAULT="github"
```

Finally, you need to restart your ***GITEA*** instance and the style will be applied. There is no need to update the style manually, because the actual content is loaded from the `raw.githack.com` server.

```
docker compose up --detach --force-recreate
```

# REFERENCES

* https://github.com/lutinglt/gitea-github-theme
* https://docs.gitea.com/administration/customizing-gitea/