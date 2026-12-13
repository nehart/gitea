## AUTHOR AND LICENSING

This document was written by Norbert EHART (norbert@ehart.net) in 2026 and is licensed under the CC-BY license.

## INTRODUCTION

***GITEA*** is a self-hosted git service written in go and the fastest way of setting up a self-hosted development service, including git hosting, code management, code review, package registry, ***CI/CD***, and more. This tutorial will guide you through the installation of ***GITEA*** with ***DOCKER*** and ***TRAEFIK*** on a ***DEBIAN*** server. The ***TRAEFIK*** service can be configured completely via environment variables through the `.env` file. It is expected that every command in this tutorial is executed as a user with root privileges.

## INSTALLATION

First, you need to create a directory for the ***GITEA*** installation. 

```
mkdir -p /usr/local/src/gitea; cd $_
```

Then, you can download the necessary files for the installation.

```
curl -fsSL https://github.com/nehart/gitea/archive/refs/heads/main.tar.gz | tar -xz --strip-components=2 -C . 'gitea-main/configuration'
```

Next, you need to create the `.env` file from the `example.conf` file and modify it according to your needs. The file is proberly commented, so you can easily understand what each variable does. It is not intended that the `compose.yaml` file is modified under any circumstances.

```
cp example.conf .env
```

```
vi .env
```

Finally, you can start the container.

```
docker compose up --detach --force-recreate
```

Unfortunately, the image of ***GITEA*** does not do the initial setup of the folder structure, the database, or the root user. Therefore, you need to execute the following commands inside the containerto start the initial setup of the ***GITEA*** service.

```
docker compose exec -it --user git gitea-server-entrypoint bash
```

```
gitea migrate
```

```
gitea admin user create \
--username root \
--password 'root' \
--email 'root@example.com' \
--admin \
--must-change-password=false
```

```
exit
```

Now, you can access the ***GITEA*** service via your web browser at the ***URL*** which you have configured in the `.env` file.

## UPGRADE

In order to upgrade the ***GITEA*** service, you need to change the `GITEA_VERSION` variable in the `.env` file to the desired version and then execute the following command to recreate the container. It is recommended to check the `environment.conf` file in the repository for any new environment variables that may have been added in the new version.

```
docker compose up --detach --force-recreate
```

It is sometimes possible that the `compose.yaml` file has changed in the new version. In this case, you need to download the new `compose.yaml` file and then recreate the container.

```
curl --url 'https://coding.ans.or.at:8080/docker/gitea-server/raw/branch/main/compose.yaml' > 'compose.yaml'
```

## LDAP

***GITEA*** authenticates users to verify their identity before granting access to repositories and settings. The most straightforward method is to use a local user database, where ***GITEA*** will manage usernames and passwords directly. However, a key strength of the system is within its ability to integrate with a variety of external authentication sources, such as ***LDAP***. This can either be done by configuring the ***LDAP*** settings in the ***GITEA*** web interface or by executing a command inside the container. The following example shows how to configure the ***LDAP*** settings via the command line.

```
docker compose exec -it --user git gitea-server-entrypoint bash
```

```
gitea admin auth add-ldap \
 --name "ldap.example.com" \
 --host "ldap.example.com" \
 --port 636 \
 --security-protocol "ldaps" \
 --bind-dn "cn=gitea,ou=applications,dc=example,dc=com" \
 --bind-password 'ThisIsASuperSecretPassword!' \
 --user-search-base "ou=users,dc=example,dc=com" \
 --user-filter "(&(&(|(objectclass=posixAccount))(|(memberof=cn=gitea-user,ou=groups,dc=example,dc=com)))(|(uid=%[1]s)))" \
 --admin-filter "(memberof=cn=gitea-admin,ou=groups,dc=example,dc=com)" \
 --username-attribute "uid" \
 --firstname-attribute "givenName" \
 --surname-attribute "sn" \
 --email-attribute "mail" \
 --public-ssh-key-attribute "sshPublicKey" \
 --avatar-attribute "jpegPhoto" \
 --attributes-in-bind \
 --synchronize-users
```

```
exit
```

Now, you can access the ***GITEA*** web interface with your ***LDAP*** credentials.

## REFERENCES

* https://github.com/go-gitea/gitea
* https://docs.gitea.com/installation/install-with-docker
* https://docs.gitea.com/administration/command-line
* https://docs.gitea.com/administration/config-cheat-sheet
* https://weisser-zwerg.dev/posts/digital-civil-rights-gitea
* https://mariadb.org/mariadb-server-docker-official-images-healthcheck-without-mysqladmin
* https://docs.gitea.com/usage/authentication
* https://gitlab-public.fz-juelich.de/m.risse/gitea/-/tree/v1.7.0-rc1/modules/auth/ldap
* https://forum.gitea.com/t/moving-from-ldap-simple-to-ldap-bind/1156/7
* https://forum.gitea.com/t/ldap-search-looks-for-empty-attribute-causing-it-to-fail/4894
* https://atablog.hashnode.dev/gitea-build-your-own-on-premises-version-control-service
* https://kb.symas.com/reference/using-openldap-with-gitea