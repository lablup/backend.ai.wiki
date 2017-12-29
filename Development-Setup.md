Currently we support only \*NIX-compatible platforms (Linux or macOS).

## Prepare containers for external daemons

First install an appropriate version of Docker (later than 2017.03 version).

```console
$ git clone https://github.com/lablup/backend.ai.git
$ cd backend.ai
$ docker-compose up -d
```

This will create and start PostgreSQL, Redis, and a single-instance etcd containers.
Note that PostgreSQL and Redis uses non-default ports by default (5442 and 6389 instead of 5432 and 6379)
to prevent conflicts with other application development environments.

## Prepare Python

Use [pyenv](https://github.com/pyenv/pyenv) or your favorite method to install Python 3.6 or later. 
Check out [[Install Python via pyenv]] for instructions on using pyenv.

Create three virtualenvs named "venv-manager", "venv-agent", "venv-common", and "venv-client".

## Prepare server-side source clones

Clone the Backend.AI source codes.

```console
$ git clone https://github.com/lablup/backend.ai-manager
$ git clone https://github.com/lablup/backend.ai-agent
$ git clone https://github.com/lablup/backend.ai-common
```

Inside each directory, install the sources as editable packages.

NOTE: editable packages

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

Then, replace editable installation of backend.ai-common at the manager and agent virtualenvs
with a symbolic link to the backend.ai-common source directory.

```console
$ ... (TODO)
```

<table><tr><td><g-emoji alias="bulb" fallback-src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f4a1.png" ios-version="6.0">💡</g-emoji></td><td>
FYI: `pyenv local` creates a hidden `.python-version` file at each directory specifying the Python version/virtualenv recongnized by pyenv.
pyenv-enabled shells will automatically activate/deactivate this version/virtualenv when going in/out such directories.
</td></tr></table>


## Prepare client-side source clones

```console
$ git clone https://github.com/lablup/backend.ai-client-py
```

```console
$ cd backend.ai-client
$ pyenv local venv-client
$ pip install -U -r requirements-dev.txt
```

Inside venv-client, now you can use the `backend.ai` command for testing and debugging.

<table><tr><td><g-emoji alias="bulb" fallback-src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f4a1.png" ios-version="6.0">💡</g-emoji></td><td>
Write a shell script like below to easily switch the API endpoint and credentials for testing:

```sh
#! /bin/sh
export BACKEND_ENDPOINT=http://127.0.0.1:8081/
export BACKEND_ACCESS_KEY=AKIAIOSFODNN7EXAMPLE
export BACKEND_SECRET_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

`source` the script before you test and debug the client.
</td></tr></table>
