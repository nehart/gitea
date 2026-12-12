---
export_on_save:
  puppeteer: ["pdf"]
---

<!-- @import "style.less"; -->

<div class="titlepage">
	<div class="title">GITEA</div>
  <div class="subtitle">CUSTOMIZING THE LOOK</div>
  <div class="image"><img src="./cover.png"/></div>
	<div class="meta">Norbert EHART (norbert@ehart.net)</div>
  <div class="meta">12.12.2006</div>
</div>

***GITEA*** supports customizing the look of the web interface by placing a custom ***CSS*** file in the `${GITEA_CUSTOM}/public/assets/css` folder with the prefix `theme-` right before the name of the theme. The value of ***${GITEA_CUSTOM}*** of your instance can be queried by calling `gitea help` and looking up the value of ***CustomPath***.

```
mkdir -p /data/gitea/public/assets/css; cd $_
```

```
curl --url 'https://raw.githack.com/.../theme-github.css' --output 'theme-github.css'
curl -L -O --url 'https://raw.githack.com/.../theme-github.css'
```

***GITEA*** has two options in the `app.ini` configuration file under the ***ui*** section to enable and set the default theme. ***THEMES*** is a comma-separated list of themes that users can choose from, and ***DEFAULT_THEME*** is the default theme that will be used if the user has not selected a theme.

```
[ui]
THEMES = github
DEFAULT_THEME = github
```

As always, you need to restart your ***GITEA*** instance for the changes to take effect.

```
systemctl restart gitea.service
```

If the ***CSS*** file loads subsequent ***CSS*** files via ***HTTP***, it expects that the content-type of the ***CSS*** file is set to `text/css` in the response header. If the content-type is not set correctly, the ***CSS*** file will not be loaded by the browser. This can be an issue if the ***CSS*** file is f.e. served by a ***GITEA*** instance, because raw content are served with the content-type `text/plain` by default. To fix this, ***GITEA*** has a configuration option in the `app.ini` configuration file under the ***repository.mimetype_mapping*** section to set the content-type of raw content based on the file extension.

```
[repository.mimetype_mapping]
.css = text/css
.less = text/css
.scss = text/css
```

If you are using the ***DOCKER*** image of ***GITEA***, you can set the content-type of raw content by adding the following environment variable.

```
GITEA__repository_0X2E_mimetype_mapping___0X2E_css=text/css
GITEA__repository_0X2E_mimetype_mapping___0X2E_less=text/css
GITEA__repository_0X2E_mimetype_mapping___0X2E_scss=text/css
```

***GITHUB*** has a similar issue with the content-type of raw content, and it can be fixed by changing the URL of the raw content from `raw.githubusercontent.com` to `raw.githack.com`. Then, the content-type of the raw content will be set accordingly to the file extension, and the ***CSS*** file will be loaded by the browser.

## REFERENCES

* https://docs.gitea.com/administration/customizing-gitea
* https://gitea.com/gitea/awesome-gitea#themes
* https://github.com/go-gitea/gitea/tree/release/v1.24/web_src/css/themes
* https://github.com/sIspravnikov/gitea-lightblue
* https://github.com/catppuccin/gitea
* https://stackoverflow.com/questions/7780550
* https://docs.gitea.com/administration/config-cheat-sheet
