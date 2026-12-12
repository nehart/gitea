---
export_on_save:
  puppeteer: ["pdf"]
---

<!-- @import "style.less"; -->

<div class="titlepage">
	<div class="title">GITEA</div>
	<div class="subtitle">PRESERVING HTML CLASS ATTRIBUTES</div>
  <div class="image"><img src="./cover.png"/></div>
	<div class="meta">Norbert EHART (norbert@ehart.net)</div>
  <div class="meta">12.12.2006</div>
</div>

By default, ***GITEA*** runs rendered Markdown through its built-in ***BLUEMONDAY*** ***HTML*** sanitizer, which strips class attributes from raw ***HTML*** elements. This can be an issue if you want to use custom ***CSS*** classes in your rendered Markdown, because the class attributes will be removed by the sanitizer. In order to preserve class attributes in the rendered output, you need to define custom sanitizer rules in the `app.ini` configuration file. The naming convention for the sanitizer rules are `[markup.sanitizer.<name>]`, where `<name>` is the name of the sanitizer rule.

```
[markup.sanitizer.divclass]
ELEMENT = div
ALLOW_ATTR = class
```

When configuring Gitea through environment variables, replace every dot (`.`) in the section name with `_0X2E_`. ***GITEA***, the section name, and the key name including the value must be separated by two underscores (`__`).

```
GITEA__markup_0X2E_sanitizer_0X2E_divclass__ELEMENT=div
GITEA__markup_0X2E_sanitizer_0X2E_divclass__ALLOW_ATTR=class
```

Because ***divclass*** does not match the name of an external markup renderer, ***GITEA*** applies the rule globally, including to built-in Markdown rendering. Allowing any class value lets authors reuse existing ***CSS*** classes in their rendered Markdown. If you want to restrict the allowed class to a known set of names, you can use regular expressions.

```
[markup.sanitizer.divclass]
ELEMENT = div
ALLOW_ATTR = class
REGEXP = ^(titlepage|title|subtitle|image|meta)$
```

The equivalent environment variable configuration is

```
GITEA__markup_0X2E_sanitizer_0X2E_divclass__ELEMENT=div
GITEA__markup_0X2E_sanitizer_0X2E_divclass__ALLOW_ATTR=class
GITEA__markup_0X2E_sanitizer_0X2E_divclass__REGEXP=^(titlepage|title|subtitle|image|meta)$
```

With the rule above enabled, the following block keeps its class attributes after rendering.

```
<div class="titlepage">
  <div class="title">LATEX</div>
  <div class="subtitle">PATH RESOLUTION IN TEXLIVE</div>
  <div class="image"><img src="./cover.jpg"/></div>
  <div class="meta">12.12.2006</div>
</div>
```

The rules only preserve attributes in the rendered HTML. ***GITEA*** does not load stylesheets referenced from inside ***MARKDOWN*** files. Multiple sanitization rules can be defined as long as the rule names are unique.

## REFERENCES

* https://docs.gitea.com/installation/install-with-docker
* https://docs.gitea.com/administration/config-cheat-sheet
