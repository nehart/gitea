## TODO - docu

```
docker compose exec -it --user git gitea-server-entrypoint bash

mkdir -p /data/gitea/public/assets/css

cd /data/gitea/public/assets/css

curl --url 'https://coding.ans.or.at:8080/themes/gitea-ans/raw/branch/main/theme-ans.css' --output 'theme-github.css'

change the env vars

--> theme name is now ans

docker compose up --detach --force-recreate

https://docs.gitea.com/1.26/administration/customizing-gitea/
```

The built-in themes are `gitea-light`, `gitea-dark`, and `gitea-auto` (which automatically adapts to OS settings). The default theme can be changed in the ***ui*** section of the `app.ini` configuration file.

```
[ui]
DEFAULT_THEME = gitea-light
```

***GITEA*** also supports custom themes by placing a custom CSS file in the `/var/lib/gitea/custom/public/assets/css` folder with the prefix `theme-` right before the name of the theme. The following commands are required to install a theme on the ***GITEA*** server.

```
mkdir -p /var/lib/gitea/custom/public/assets/css
```

```
cd /var/lib/gitea/custom/public/assets/css
```

```
curl -fsSL https://git.ans.co.at/gitea-misc/config/raw/branch/main/CSS/theme-github.css >theme-github.css
```

```
systemctl restart gitea.service
```

The list of themes that users can choose from can also be configured in the ***ui*** section of the `app.ini` configuration file.

```
[ui]
THEMES = github
```

```
## REFERENCES

  * https://docs.gitea.com/administration/customizing-gitea
  * https://gitea.com/gitea/awesome-gitea#themes
  * https://github.com/go-gitea/gitea/tree/release/v1.24/web_src/css/themes
  * https://github.com/sIspravnikov/gitea-lightblue
  * https://raw.githubusercontent.com/sIspravnikov/gitea-lightblue/refs/heads/main/theme-gitea-blue.css
  * https://github.com/catppuccin/gitea/releases/download/v1.0.2/catppuccin-gitea.tar.gz
```

## CSS change

```
try with ...

@import "./theme-github-dark.css" (prefers-color-scheme: dark);
@import "./theme-github-light.css" (prefers-color-scheme: light);
gitea-theme-meta-info{--theme-color-scheme:auto;--theme-display-name:GitHub Default Auto}

... keep the original theme and add new lines in a new file
```

```
###########################
# gitea
#########################

.v-main .contents .prismjs {
    margin-top: 0 !important;
    margin-bottom: 0 !important;
}

.file-view.markup {
    padding-left: 0 !important;
    padding-right: 0 !important;
}

.file-view.markup {
    padding: 0 !important;
}

.markup h1 .anchor {
    display: none;
}

.markup .anchor {
    display: none;
}

.markup .code-block-container:hover .code-copy, .markup .code-block:hover .code-copy {
    visibility: hidden !important;
}

labels (don't display)

.flex-item-main>.label-list .ui.label, #repo-topics .ui.label.repo-topic {
    display: none;
}


don't display last update

.page-content.organization.profile>.ui.container>.ui.stackable>.ui.eleven>.flex-list:not(#activity-feed)>.flex-item>.flex-item-main>.flex-item-body:last-child, .page-content.user.profile>.ui.container>.ui.stackable>.ui.twelve>.flex-list:not(#activity-feed)>.flex-item>.flex-item-main>.flex-item-body:last-child, .page-content.explore.repositories>.ui.container>.flex-list:not(#activity-feed)>.flex-item>.flex-item-main>.flex-item-body:last-child {
    display: none;
}


spacing in tables in tables

.markdown table>tbody>tr>td>table {
    margin: 12px;
}

left/right spacing in markdown rendering

.flex-container-nav {
    height: fit-content;
}

----

fit content on nav menu issues and pull requests
```

## ToDo

```
change

gitea-theme-meta-info {
    --theme-display-name: "github";
}

to 

gitea-theme-meta-info {
    --theme-display-name: "ans";
}
```