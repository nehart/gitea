<div align="center">
  <h1> MILESTONES </h1>
  <p> This tutorial was written by Norbert EHART (norbert@ehart.net) in 2025 and is licensed under the CC-BY license. </p>
  <hr>
</div>

In ***GITEA***, a milestone is a project management tool used to group and track the progress of issues and pull requests toward a specific goal or target date. This feature can be disabled in the ***service*** section of the `app.ini` configuration file.

```
[service]
SHOW_MILESTONES_DASHBOARD_PAGE = false
```

In order for the changes to take effect, the ***GITEA*** process must be restarted after the `app.ini` configuration file has been modified.

```
systemctl restart gitea.service
```