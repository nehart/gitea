```
https://docs.gitea.com/next/administration/cmd-embedded

su - git

gitea embedded list

https://docs.gitea.com/administration/customizing-gitea

--> $GITEA_CUSTOM /templates/custom/
--> /var/lib/gitea/custom/public/assets/css

mkdir -p /var/lib/gitea/custom/templates/custom/
gitea embedded extract --destination '/var/lib/gitea/custom/templates/custom/' 'templates/repo/home_sidebar_bottom.tmpl'
```

```
git@gitea:~$ gitea --config /etc/gitea/app.ini embedded extract --custom 'templates/base/head_navbar.tmpl'
Using app.ini at /etc/gitea/app.ini
Extracting to /var/lib/gitea/custom:
/var/lib/gitea/custom/templates/repo/home_sidebar_bottom.tmpl
```

```
for activity --> git@gitea:~$ gitea --config /etc/gitea/app.ini embedded extract --custom 'templates/repo/header.tmpl'
```

```
Customizing Templates (Global/More Flexible)
For more advanced customization—such as hiding the Issues tab globally or for certain conditions—you can modify Gitea’s template files. This involves overriding the relevant template in Gitea's "custom" directory (see [Customizing Gitea documentation]).

Steps:
  * Find your Gitea CustomPath (often custom directory in your Gitea install).
  * Copy the template file responsible for rendering the repository tabs (typically templates/repo/header.tmpl).
  * Edit the file to remove or conditionally hide the Issues tab HTML.
  * Restart Gitea for changes to take effect.
  * Caveat: You must update your custom templates when upgrading Gitea to avoid breaking changes or missing features.

https://docs.gitea.com/administration/customizing-gitea
https://github.com/go-gitea/gitea/issues/24714
https://github.com/go-gitea/gitea/issues/10265
```

```
all templates available at 

  --> https://github.com/go-gitea/gitea/blob/release/v1.25/templates/home.tmpl
  --> choose the version you are using
```

```
$ mkdir tempdir
$ gitea embedded extract --destination tempdir 'templates/mail/**.tmpl'
Extracting to tempdir:
tempdir/templates/mail/auth/activate.tmpl
tempdir/templates/mail/auth/activate_email.tmpl
tempdir/templates/mail/auth/register_notify.tmpl
tempdir/templates/mail/auth/reset_passwd.tmpl
tempdir/templates/mail/issue/assigned.tmpl
tempdir/templates/mail/issue/default.tmpl
tempdir/templates/mail/notify/collaborator.tmpl
```