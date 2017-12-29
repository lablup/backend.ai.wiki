We highly recommend [pyenv](https://github.com/pyenv/pyenv) to install multiple Python versions side-by-side,
which does not interfere with system-default Pythons.

## Install pyenv

NOTE: Change `~/.profile` accroding to your shell and system configuration if needed.

```console
$ git clone https://github.com/pyenv/pyenv.git ~/.pyenv
...
$ echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.profile
$ echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.profile
$ echo 'eval "$(pyenv init -)"' >> ~/.profile
$ exec $SHELL -l
$ pyenv  # check installation
pyenv 1.2.0-6-g9619e6b
Usage: pyenv <command> [<args>]

Some useful pyenv commands are:
   ...
```

## Install pyenv's virtualenv Plugin

```console
$ git clone https://github.com/pyenv/pyenv-virtualenv.git ~/.pyenv/plugins/pyenv-virtualenv
...
$ echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.profile
$ exec $SHELL -l
$ pyenv virtualenv  # check installation
pyenv-virtualenv: no virtualenv name given.
```

## Install Python via pyenv
Install Python3 latest version. 

```console
$ pyenv install 3.6.4
```

## Create a virtualenv

Change "myvenv" to specific names required in other guide pages.

```console
$ pyenv virtualenv 3.6.4 myvenv
```

## Activate the virtualenv for the Current Shell

```console
$ pyenv shell myvenv
```
