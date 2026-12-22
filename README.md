# [pgbouncer-docker](https://github.com/hyperized/pgbouncer-docker)
A small Alpine based pgbouncer Docker image

## To pull container

```docker pull hyperized/pgbouncer```

## To build container

```docker build -t hyperized/pgbouncer .```

## To run container 

```docker run -v $(pwd):/m -p 6543:6543 hyperized/pgbouncer /m/example.ini```

## To run container with TLS to PostgreSQL server

Commonly used with PHP as local connection pool to eliminate TLS overhead.

Expects `ca.crt`, `key.pem` and `cert.pem` to be present in current folder.

See `tls.ini` for details

```docker run -v $(pwd):/m -p 6543:6543 hyperized/pgbouncer /m/tls.ini```

Expect output to be like:

```shell script
2026-12-22 18:30:41.176 UTC [1] LOG kernel file descriptor limit: 1048576 (hard: 1048576); max_client_conn: 100, max expected fd use: 152
2026-12-22 18:30:41.183 UTC [1] LOG listening on 0.0.0.0:6543
2026-12-22 18:30:41.184 UTC [1] LOG listening on unix:/tmp/.s.PGSQL.6543
2026-12-22 18:30:41.184 UTC [1] LOG process up: PgBouncer 1.26.2, libevent 2.1.13-stable (epoll), adns: c-ares 1.34.9, tls: OpenSSL 3.5.10 1 Dec 2026
```

To log in with this example:

```
psql -h 127.0.0.1 -p 6543 -U user@secure pgbouncer
```

with the password `mypass` (as described in `password.txt`)

## To show stats

```
psql -h 127.0.0.1 -p 6543 pgbouncer

psql (18.0, server 1.25.0/bouncer)
Type "help" for help.

pgbouncer=# SHOW STATS;
```

## Releasing

Bump `build_tag`, `pandoc_tag` and the Alpine version in the `Dockerfile` in one commit titled `PgBouncer vX.Y.Z` on `master`.
Tag that commit `vX.Y.Z` and push the tag, then create a GitHub release with the same name.
The `Release` workflow builds the image for linux/amd64, smoke tests it and pushes `hyperized/pgbouncer:vX.Y.Z` and `latest` to Docker Hub.
It needs the repository secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` and fails before building if either is missing.

## Reference

Docker hub: https://hub.docker.com/r/hyperized/pgbouncer

Github: https://github.com/hyperized/pgbouncer-docker
