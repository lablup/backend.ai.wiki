[This meta-repository](https://github.com/lablup/backend.ai) provides a docker-compose configuration to fire up a single-node Backend.AI clustering running on your PC.

All you have to do is:

* Clone the repository
* `docker-compose up -d`

To access this local cluster, set the following configurations to your favoriate Backend.AI client:

```console
$ export BACKEND_ENDPOINT="http://localhost:8081"
$ export BACKEND_ACCESS_KEY="AKIAIOSFODNN7EXAMPLE"
$ export BACKEND_SECRET_KEY="wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
```