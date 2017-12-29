For platform-specific instructions, please consult [the official documentation](https://docs.docker.com/engine/installation/).

## Install docker-compose

You need to install docker-compose separately.  
Check out [the official documentation](https://docs.docker.com/compose/install/).

## Remove necessity of sudo when executing docker commands

By default, you need sudo to execute docker commands.  
To do so without sudo, add yourself to the system `docker` group.

```console
$ sudo usermod -aG docker $USER
```

It will work after restarting your login session.