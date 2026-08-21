<div align="center">
  <h1> LFS </h1>
  <p> This tutorial was written by Norbert EHART (norbert@ehart.net) in 2025 and is licensed under the CC-BY license. </p>
  <hr>
</div>

***GITEA*** also offers ***LFS*** support, which allows users to store large files outside the ***GIT*** repository, making it easier to work with large files in ***GIT***. In order to use the built-in ***LFS*** support, the `app.ini` configuration file needs to be modified.

```
[server]
LFS_START_SERVER = true
```

```
[lfs]
PATH = /home/gitea/data/lfs
```

In order for the changes to take effect, the ***GITEA*** process must be restarted after the `app.ini` configuration file has been modified.

```
systemctl restart gitea.service
```

***LFS*** can now be used on the client. The following steps must be completed for each repository and file extension that needs to use ***LFS***.

```
git lfs install
```

```
git lfs track "*.tar.gz"
```

These commands create a `.gitattributes` file containing the necessary settings, which must be included in the repository. Subsequently, the standard ***GIT*** commands can be used to work in the repository. ***GIT*** and ***LFS*** will handle the rest.

## REFERENCES

  * https://hostedgitea.com/article/gitea-lfs-support
  * https://docs.gitea.com/administration/git-lfs-setup
  * https://microsoft.github.io/code-with-engineering-playbook/source-control/git-guidance/git-lfs-and-vfs/
  * https://joebordes.com/large-file-control-in-git-using-gitea