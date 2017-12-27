## Ubuntu

Ensure your system is up-to-date:

```console
$ sudo apt-get update
$ sudo apt-get upgrade
```

Install dependencies for Backend.AI daemonization:

```console
$ sudo apt-get install -y \
  ca-certificates nginx \
  redis-server redis-tools \
  supervisor
```

Install dependencies for Python builds:

```console
$ sudo apt-get install -y \
  build-essential git-core \
  libreadline-dev libsqlite3-dev libssl-dev libbz2-dev libzmq3-dev tk-dev
```

Here are some optional but useful packages:

```console
$ sudo apt-get install vim tmux htop
```

## CentOS / RHEL

(TODO)