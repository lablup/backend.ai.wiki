Currently we support only \*NIX-compatible platforms (Linux or macOS).

## Prepare containers for external daemons

First install an appropriate version of Docker (later than 2017.03 version) and docker-compose.
Check out the [[Install Docker]] guide.

```console
$ git clone https://github.com/lablup/backend.ai
$ cd backend.ai
$ docker-compose up -d
$ docker ps  # you should see 3 containers running
```

This will create and start PostgreSQL, Redis, and a single-instance etcd containers.
Note that PostgreSQL and Redis uses non-default ports by default (5442 and 6389 instead of 5432 and 6379)
to prevent conflicts with other application development environments.

## Prepare Python

Use [pyenv](https://github.com/pyenv/pyenv) or your favorite method to install Python 3.6 or later. 
Check out [[Install Python via pyenv]] for instructions on using pyenv.

Create three virtualenvs named `venv-manager`, `venv-agent`, `venv-common`, and `venv-client`.

## Prepare server-side source clones

Clone the Backend.AI source codes.

```console
$ git clone https://github.com/lablup/backend.ai-manager
$ git clone https://github.com/lablup/backend.ai-agent
$ git clone https://github.com/lablup/backend.ai-common
```

Inside each directory, install the sources as editable packages.

<table><tr><td>💡</td><td>
Editable packages makes Python to apply any changes of the source code in git clones immediately when importing the installed packages.
</td></tr></table>

```console
$ cd backend.ai-manager
$ pyenv local venv-manager
$ pip install -U -r requirements-dev.txt
```

```console
$ cd backend.ai-agent
$ pyenv local venv-agent
$ pip install -U -r requirements-dev.txt
```

```console
$ cd backend.ai-common
$ pyenv local venv-common
$ pip install -U -r requirements-dev.txt
```

### (Optional) Symlink backend.ai-common in the manager and agent directories to the cloned source 

If you do this, your changes the source code of the backend.ai-common directory will be reflected immediately to the manager and agent.
You should install backend.ai-common dependencies into `venv-manager` and `venv-agent` as well, but this is already done in the previous step.

```console
$ cd "$(pyenv prefix venv-manager)/src"
$ mv backend.ai-common backend.ai-common-backup
$ ln -s "~/backend.ai-common" backend.ai-common
```

```console
$ cd "$(pyenv prefix venv-agent)/src"
$ mv backend.ai-common backend.ai-common-backup
$ ln -s "~/backend.ai-common" backend.ai-common
```


## Prepare client-side source clones

```console
$ git clone https://github.com/lablup/backend.ai-client-py
```

```console
$ cd backend.ai-client
$ pyenv local venv-client
$ pip install -U -r requirements-dev.txt
```

Inside `venv-client`, now you can use the `backend.ai` command for testing and debugging.

<table><tr><td>💡</td><td>

Write a shell script like below to easily switch the API endpoint and credentials for testing:

```sh
#! /bin/sh
export BACKEND_ENDPOINT=http://127.0.0.1:8081/
export BACKEND_ACCESS_KEY=AKIAIOSFODNN7EXAMPLE
export BACKEND_SECRET_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

`source` this script before you test and debug the client.
</td></tr></table>

## Initialize databases and load fixtures

Check out the [[Prepare Databases for Manager]] guide.