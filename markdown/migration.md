```mermaid
flowchart TB
  TITLE(["&nbsp;&nbsp;&nbsp;GITEA&nbsp;SERVER&nbsp;(MIGRATION)&nbsp;&nbsp;&nbsp;"])

classDef title fill:#e6e6e6,stroke:#b3b3b3,stroke-width:4px,font-size:52px,font-weight:bold;
class TITLE title;
```

<div style="page-break-after: always;"></div>

## AUTHOR AND LICENSING

This document was written by Norbert EHART (norbert@ehart.net) in 2026 and is licensed under the CC-BY license.

<div style="page-break-after: always;"></div>

## INTRODUCTION

***GITEA-SERVER*** can be installed with the pre-compiled binaries or as a containerized application. Sometimes, it is necessary to migrate the ***GITEA-SERVER*** from one host to another. This document describes the steps required to perform such a migration from a host running ***GITEA-SERVER*** installed with the pre-compiled binaries to a host running ***GITEA-SERVER*** as a containerized application, both running on a DEBIAN system. It is important that both hosts are running the same version of ***GITEA-SERVER***. It is required to have a basic installation of ***GITEA-SERVER*** on the source node in order to perform the restore. If not otherwise mentioned, all commands are executed with root privileges. It is also recommended to check if the target host has enough disk space to restore the backup.

<div style="page-break-after: always;"></div>

## BACKUP THE SOURCE NODE

***GITEA-SERVER*** stores its data in a database and in a data directory. The database can be either MySQL, MariaDB, PostgreSQL or SQLite. The data directory contains the repositories and other data. In order to backup the source node, you need to backup both the database and the data directory. Fortunately, ***GITEA-SERVER*** provides a command to backup the database and the data directory. It is recommended to stop the ***GITEA-SERVER*** service before performing the backup. The reson for this is that the backup command does not lock the database and the data directory, which means that if the ***GITEA-SERVER*** service is running, it is possible that the backup will be inconsistent.

```
systemctl stop gitea.service
```

```
su - git
```

```
gitea dump -c /etc/gitea/app.ini
```

The command will create an output similar to the following.

```
[...]

2026/08/21 22:44:45 cmd/dump.go:171:runDump() [I] Dumping local repositories...
2026/08/21 22:45:23 cmd/dump.go:216:runDump() [I] Dumping database...
2026/08/21 22:45:27 cmd/dump.go:228:runDump() [I] Adding custom configuration file...
2026/08/21 22:45:27 cmd/dump.go:255:runDump() [I] Packing data directory...
2026/08/21 22:47:44 cmd/dump.go:334:runDump() [I] Finish dumping in file /var/lib/gitea/gitea-dump-1787352285.zip
```

The file in this example (`/var/lib/gitea/gitea-dump-1787352285.zip`) contains everyting needed to restore the ***GITEA-SERVER*** on another host. This file should be copied to the target host using ***SCP*** or any other method.

<div style="page-break-after: always;"></div>

## DESTINATION NODE

First, unpack the backup file into the installation directory of the ***GITEA-SERVER*** and remove the backup file afterwards.

```
unzip gitea-dump-1787352285.zip -d backup
```

```
rm -rf gitea-dump-1787352285.zip
```

Then, change the ownership of the unpacked files to the user running the ***GITEA-SERVER*** service.

```
chown -R 1000:1000 backup
```

Next, copy the ***MARIADB*** backup file to the ***MARIADB*** container

```
cp backup/gitea-db.sql mariadb/
```

The configuration of the ***GITEA-SERVER*** container is usually done via environment variables, but the following configuration items should be set in the `app.ini` file of the ***GITEA-SERVER***, if not used as environment variables. These values are responsible for encrypting and decrypting the data in ***GITEA-SERVER***. If these values are not set correctly, the ***GITEA-SERVER*** migration will fail.

```
LFS_JWT_SECRET = zYR[...]ZvA
INTERNAL_TOKEN = eyJ[...]_xg
JWT_SECRET = XRv[..]hCw
```

Then, enter the ***GITEA-SERVER*** container, restore the files from the backup directory, and regenerate the git hooks.

```
docker compose exec gitea-server-entrypoint bash
```

```
su - git
```

```
cp -R /data/backup/data/* /data/gitea/
cp -R /data/backup/repos/* /data/git/repositories/
cp -R /data/backup/custom/public/* /data/gitea/public/
```

```
gitea admin regenerate hooks
```

```
exit
```

Next, enter the ***MARIADB*** container and restore the database from the backup file. Before restoring the database, it is recommended to check if the database is empty. If not, it is recommended to drop the database and create a new one.

```
docker compose exec gitea-server-mariadb bash
```

```
mariadb --user=${MYSQL_USER} --password=${MYSQL_PASSWORD}
```

```
drop database gitea;
create database gitea;
exit;
```

```
mariadb --user=${MYSQL_USER} --password=${MYSQL_PASSWORD} ${MYSQL_DATABASE} < /var/lib/mysql/gitea-db.sql
```

```
exit
```

Finally, start the ***GITEA-SERVER*** service and check the logs for any errors.

```
docker compose up --detach --force-recreate
```

If everything went well, the ***GITEA-SERVER*** should be up and running on the new host. Now, it is possible to remove the backup directory and the backup file from the target host.

```
rm -rf backup
```

```
rm -rf mariadb/gitea-db.sql
```

<div style="page-break-after: always;"></div>

## REFERENCES

* https://docs.gitea.com/administration/backup-and-restore/#using-docker-dump
* https://medium.com/@johnmohan00/mariadb-backup-and-restore-ac3b102aee82
* https://mariadb.com/docs/server/mariadb-quickstart-guides/mariadb-restore-guide