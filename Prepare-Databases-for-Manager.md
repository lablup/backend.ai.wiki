## Guide variables

⚠️ Prepare the values of the following variables before working with this page and replace their occurrences with the values when you follow the guide.

<table>
<tr><td><code>{NS}</code></td><td>The etcd namespace</td></tr>
<tr><td><code>{ETCDADDR}</code></td><td>The etcd cluster address (<code>{ETCDHOST}:{ETCDPORT}</code>, <code>localhost:2379</code> for development setup)</td></tr>
<tr><td><code>{DBADDR}</code></td><td>The PostgreSQL server address (<code>{DBHOST}:{DBPORT}</code>, <code>localhost:5442</code> for development setup)</td></tr>
<tr><td><code>{DBUSER}</code></td><td>The database username (e.g., <code>postgres</code> for development setup)</td></tr>
<tr><td><code>{DBPASS}</code></td><td>The database password (e.g., <code>develove</code> for development setup)</td></tr>
<tr><td><code>{STRGMOUNT}</code></td><td>The path to the mounted network-shared storage.<br>(Development setup: Use an arbitrary empty directory where Docker containers can also mount as volumes — e.g., <a href="https://docs.docker.com/docker-for-mac/#file-sharing">Docker for Mac requires explicit configuration for mountable parent folders.</a>)</td></tr>
</table>

## Load initial etcd data

[![asciicast](https://asciinema.org/a/8vM2cEHEHQzCMaOummV4ruDAm.png)](https://asciinema.org/a/8vM2cEHEHQzCMaOummV4ruDAm)

```console
$ cd backend.ai-manager
```

Copy `sample-configs/image-metadata.yml` and `sample-configs/image-aliases.yml` and edit according to your setup.

```console
$ cp sample-configs/image-metadata.yml image-metadata.yml
$ cp sample-configs/image-aliases.yml image-aliases.yml
```

By default you can pull the images listed in the sample via `docker pull lablup/kernel-xxxx:tag`(e.g. `docker pull lablup/kernel-python-tensorflow:latest` for the latest tensorflow) as they are hosted on the public Docker registry.

### Load image registry metadata

```console
$ python -m ai.backend.manager.cli etcd update-images \
>        --namespace={NS} --etcd-addr={ETCDADDR} \
>        -f image-metadata.yml
```

### Load image aliases

```console
$ python -m ai.backend.manager.cli etcd update-aliases \
>        --namespace={NS} --etcd-addr={ETCDADDR} \
>        -f image-aliases.yml
```

### Set the default storage mount for virtual folders

You need to install a local etcdctl client.  
[Unfortunately,](https://github.com/coreos/etcd/issues/7487) the client is always distributed with the server (which we don't need because we already installed our etcd cluster separately).  To get the client executable only, grab it from a decompressed release binary tar [downloaded from here](https://github.com/coreos/etcd/releases).  Ensure that the binary version matches with your cluster version.  Since the client executable is self-contained, you don't need to install or configure anything else.

```console
$ ETCDCTL_API=3 etcdctl --endpoints http://{ETCDADDR} \
>                       put /sorna/{NS}/volumes/_vfroot {STRGMOUNT}
```
(If you don't add `etcdctl-v3.x` to `$PATH`, replace `etcdctl` with `(path)/etcdctl`.)

## Database Setup

### Create a new database

```console
$ psql -h {DBHOST} -p {DBPORT} -U {DBUSER}
```

```
postgres=# CREATE DATABASE backend;
postgres=# \q
```

### Install database schema

Backend.AI uses [alembic](http://alembic.zzzcomputing.com/en/latest/) to manage database schema and its migration during version upgrades.
First, localize the sample config:

```console
$ cp alembic.ini.sample alembic.ini
```

Modify the line where `sqlalchemy.url` is set.
You may use the following shell command:
(ensure that special characters in your password are properly escaped)

```console
$ sed -i'' -e 's!^sqlalchemy.url = .*$!sqlalchemy.url = postgresql://{DBUSER}:{DBPASS}@{DBHOST}:{DBPORT}/backend!' alembic.ini
```

```console
$ python -m ai.backend.manager.cli schema oneshot head
```

NOTE: All sub-commands under "schema" uses alembic.ini to establish database connections.

### Load initial fixtures

Edit `ai/backend/manager/models/fixtures.py` so that you have a randomized admin keypair.

<span style="color:red">**(TODO: automate here!)**</span>

Then pour it to the database:

```
$ python -m ai.backend.manager.cli \
>        --db-addr={DBHOST}:{DBPORT} --db-user={DBUSER} --db-password={DBPASS} --db-name=backend \
>        fixture populate example_keypair
```