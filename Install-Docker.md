For platform-specific instructions, please consult [the official documentation](https://docs.docker.com/engine/installation/).

## Install docker-compose (only for development/single-server setup)

<script src="https://asciinema.org/a/rLQ0pJhTwaXEJdybm3nyiHw0T.js" id="asciicast-rLQ0pJhTwaXEJdybm3nyiHw0T" async></script>


You need to install docker-compose separately.  
Check out [the official documentation](https://docs.docker.com/compose/install/).

## Run docker commands without sudo (required)

By default, you need sudo to execute docker commands.  
To do so without sudo, add yourself to the system `docker` group.

```console
$ sudo usermod -aG docker $USER
```

It will work after restarting your login session.

## Install nvidia-docker (only for GPU-enabled agents)

Check out [the official repository](https://github.com/NVIDIA/nvidia-docker) for instructions.
