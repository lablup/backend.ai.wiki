We assume that your system is configured with a sudoable admin user named `devops`.
Also, you should already have a running etcd cluster, PostgreSQL and Redis servers as guided in previous step guides.

## Guide variables

⚠️ Prepare the values of the following variables before working with this page and replace their occurrences with the values when you follow the guide.

<table>
<tr><td><code>{NS}</code></td><td>The etcd namespace (just create a unique string like domain names)</td></tr>
<tr><td><code>{ETCDADDR}</code></td><td>The etcd cluster address (<code>{ETCDHOST}:{ETCDPORT}</code>, <code>localhost:2379</code> for development setup)</td></tr>
<tr><td><code>{REDISADDR}</code></td><td>The Redis server address (<code>{REDISHOST}:{REDISPORT}</code>, <code>localhost:6389</code> for development setup)</td></tr>
<tr><td><code>{DBADDR}</code></td><td>The PostgreSQL server address (<code>{DBHOST}:{DBPORT}</code>, <code>localhost:5442</code> for development setup)</td></tr>
<tr><td><code>{DBUSER}</code></td><td>The database username (e.g., <code>postgres</code> for development setup)</td></tr>
<tr><td><code>{DBPASS}</code></td><td>The database password (e.g., <code>develove</code> for development setup)</td></tr>
<tr><td><code>{ENDPOINT}</code></td><td>The DNS hostname of the API server (depending on your environment, this may be either a publicly registered domain or a local private domain)</td></tr>
</table>

### Optional variables
<table>
<tr><td><code>{SSLCERT}</code></td><td>The SSL certificate (bundled with CA chain certificates)</td></tr>
<tr><td><code>{SSLPKEY}</code></td><td>The SSL private key</td></tr>
<tr><td><code>{DDAPIKEY}</code></td><td>The Datadog API key</td></tr>
<tr><td><code>{DDAPPKEY}</code></td><td>The Datadog application key</td></tr>
<tr><td><code>{SENTRYURL}</code></td><td>The private Sentry report URL</td></tr>
</table>

## Install dependencies for daemonization

### Ubuntu

```console
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install -y ca-certificates git-core nginx supervisor
```

Here are some optional but useful packages:

```console
$ sudo apt-get install vim tmux htop
```

### CentOS / RHEL

(TODO)

## Prepare Python 3.6+

Check out [[Install Python via pyenv]] for instructions.  
Create a virtualenv named "venv-manager".

## Install Backend.AI Manager from Source

```console
$ pyenv shell venv-manager
$ git clone --branch=master "https://github.com/lablup/backend.ai-manager" "backend.ai-manager"
$ cd backend.ai-manager
$ pip install -U pip setuptools
$ pip install -U -r requirements.txt
```

## Configure NGINX 

```console
$ sudo vi /etc/nginx/sites-available/gateway
```

### (For testing) Without SSL

```config
map http_connection connection_upgrade {
    default upgrade;
    ''      close;
}
server {
    server_name {ENDPOINT};
    charset utf-8;
    client_max_body_size 32M;
    add_header Strict-Transport-Security "max-age=31536000; includeSubdomains";
    location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_pass_request_headers on;
        proxy_set_header Host "{ENDPOINT}";
        proxy_redirect off;
        proxy_buffering off;
        proxy_read_timeout 600s;
    }
    location ~ ^/v\d+/stream/ {
        proxy_pass http://127.0.0.1:8081;
        proxy_pass_request_headers on;
        proxy_set_header Host "{ENDPOINT}";
        proxy_redirect off;
        proxy_buffering off;
        proxy_read_timeout 60s;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}
```

### (For production) With SSL

```config
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
ssl_ciphers EECDH+CHACHA20:EECDH+AES128:RSA+AES128:EECDH+AES256:RSA+AES256:EECDH+3DES:RSA+3DES:!MD5;

map http_connection connection_upgrade {
    default upgrade;
    ''      close;
}
server {
    listen 443 ssl;
    server_name {ENDPOINT};
    charset utf-8;
    client_max_body_size 32M;
    ssl_certificate {SSLCERT};
    ssl_certificate_key {SSLPKEY};
    add_header Strict-Transport-Security "max-age=31536000; includeSubdomains";
    location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_pass_request_headers on;
        proxy_set_header Host "{ENDPOINT}";
        proxy_redirect off;
        proxy_buffering off;
        proxy_read_timeout 600s;
    }
    location ~ ^/v\d+/stream/ {
        proxy_pass http://127.0.0.1:8081;
        proxy_pass_request_headers on;
        proxy_set_header Host "{ENDPOINT}";
        proxy_redirect off;
        proxy_buffering off;
        proxy_read_timeout 60s;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}
```

## Monitoring and Logging (optional)

Backend.AI can use several 3rd-party monitoring and logging services.
Using them is completely optional.

### Install Datadog agent

[Datadog](https://www.datadoghq.com) is a 3rd-party service to monitor the server resource usage.

```console
$ DD_API_KEY={DDAPIKEY} bash -c "$(curl -L https://raw.githubusercontent.com/DataDog/dd-agent/master/packaging/datadog-agent/source/install_agent.sh)"
```

### Install Raven (Sentry client)

(TODO)

## Configure supervisord

supervisord eases the management of daemonization lifecycles of user-defined programs.

```console
$ sudo vi /etc/supervisor/conf.d/apps.conf
```

```dosini
[program:backendai-manager]
user = devops
stopsignal = TERM
stopasgroup = true
command = /home/devops/run-manager.sh
```

```console
$ sudo vi /home/devops/run-manager.sh
```

```shell
#!/bin/bash
source /home/devops/init-venv.sh
umask 0002
export AWS_ACCESS_KEY_ID="{S3AKEY}"
export AWS_SECRET_ACCESS_KEY="{S3SKEY}"
export DATADOG_API_KEY={DDAPIKEY}
export DATADOG_APP_KEY={DDAPPKEY}
export RAVEN_URI="{SENTRYURL}"
exec python -m ai.backend.gateway.server \
            --db-addr={DBHOST}:{DBPORT} \
            --db-user={DBUSER} \
            --db-password='{DBPASS}' \
            --db-name=backend \
            --etcd-addr {ETCDHOST}:{ETCDPORT} \
            --namespace NS \
            --redis-addr {REDISHOST}:{REDISPORT} \
            --events-port 5002 \
            --service-ip 127.0.0.1 \
            --service-port 8081
```

## Initialize database and load intial fixtures

See the [[Prepare Databases for Manager]] guide.

## Restart nginx

```console
$ sudo cp /etc/nginx/sites-enabled/default ../nginx.site-enabled.default
$ sudo rm /etc/nginx/sites-enabled/default
$ ln -s ../sites-available/gateway /etc/nginx/sites-enabled/gateway
$ sudo systemctl restart nginx
```

## Finally, Run!
```console
$ sudo supervisorctl start backendai-manager
$ sudo service nginx restart
```
