### Installation
For local development, we use lando and platform CLI. use for lando isntallation.
you can install CLI using this command. More detail available here https://github.com/platformsh/platformsh-cli/blob/master/README.md#installation
> curl -sS https://platform.sh/cli/installer | php

### list available projects on platform
> platform projects

download a specific project
> platform get [project-id] my-project

Build the project on local env
> platform build

### Download and import data from remote to local env
Download
> platform db:dump --gzip -f database.sql.gz

Import
> lando db-import database.sql.gz

### Get services detail information on remote cluster (database, redis etc)
login to remote cluster
> platform ssh

> echo $PLATFORM_RELATIONSHIPS | base64 --decode | json_pp

### rsync local between 2 remote server (mainly used in migration to platform.sh)
ssh to platform cluster (where you want to import the files)
> rsync -avzP uname@xx.xx.xx.xx:/path/to/your/drupal/files/directory/ ~/path/to/platform.sh/drupal/files/

### db dump between from remote any database into platform
> mysqldump -u db_uname -p password -h xx.xx.xx.xx db_name --single-transaction | ssh -C platform.branch.ssh.url 'mysql -u uname -p psswrd -h host.xxx db_name'

###  Import DB into remote database (destructive - you know what you doing)
_import_
> platform sql < my_database_snapshot.sql

_when there are multiple databases_
> platform sql --relationship database_name -e master < my_database_snapshot.sql

### Check Disk space
ssh to cluster
> df -h -x tmpfs -x squashfs | grep -v /run/shared