# 2.11 Your dev env

For this exercise I took the example application used in this chapter (a React
frontend, a Go backend and the Redis / Postgres databases) and set up a
containerized development environment for it, so that a new developer only
needs Docker to work on the project: no local Node, Go, Redis or Postgres
installation is required.

## What was done

The development setup is a `docker compose` stack with bind mounts so that
the source code on the host is also the code that runs inside the containers:

- **Frontend (React)**: runs the development server (`npm start`) in a
  `node:20` container. The project directory is bind mounted to the container
  and a named volume for `node_modules` is used so the dependencies installed
  in the image are not overwritten by the host directory. Changes made in the
  editor are picked up immediately by the dev server.
- **Backend (Go)**: runs in a `golang` container with the source bind mounted;
  it is restarted on changes (e.g. with `air` or `go run` in a watcher) and
  connects to the database and cache through the Compose network using the
  `REDIS_HOST` and `POSTGRES_HOST` environment variables.
- **Redis and Postgres**: started as containers (`redis` and `postgres:18`)
  instead of installing them on the host. Postgres stores its data in a bind
  mount (`./database`) so the local database survives restarts.
- **Nginx** (reverse proxy): added in front of the app so everything is
  reachable through a single port, http://localhost:8000, and the frontend
  talks to the backend through the `/api` path.

## How to run it

```console
$ docker compose up
```

The application is then available at http://localhost:8000, and the source
files can be edited locally as usual.

## Why

Containerizing the development environment removes the "works on my machine"
problem: Docker is the only required tool, every developer gets exactly the
same runtime versions and services (Go, Node, Postgres, Redis), and the
database or the cache can be reset by simply removing a container or the
`database` directory.
