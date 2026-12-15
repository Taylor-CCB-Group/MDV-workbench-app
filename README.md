# MDV on Verily Workbench

This repository defines [MDV](https://github.com/Taylor-CCB-Group/MDV), the Multi-Dimensional
Viewer, as a [Verily Workbench](https://workbench.verily.com) custom app. Each member of a
workspace launches their own MDV instance from the workspace's Apps tab.

The repository holds only the app definition. The MDV code is built into a container image,
which Workbench pulls from the GitHub Container Registry when the app is created.

## Why this repository is public

Workbench clones the app definition anonymously at launch, so a public repository needs no
GitHub account link and no GitHub App installation. For the same reason, nothing in it names a
bucket, a workspace or a credential. The app finds its bucket at startup by looking up the
workspace resource named `mdv-projects`.

## Files

The repository holds 5 files:

- `.devcontainer.json`: runs Verily's startup scripts as root for user `pn`, installs the Java
  and gcloud tools those scripts need, and points the Workbench proxy at port 5055
- `docker-compose.yaml`: the `application-server` container, its single published port, the
  fuse capabilities that gcsfuse needs, the `/app/mdv` volume and MDV's environment
- `devcontainer-template.json`: the template options Workbench fills in at launch, such as the
  container's memory limit
- `mdv-config.json`: the MDV extensions to load, which leaves out the chat extension
- `README.md`: this file

## How MDV is configured

The compose file sets MDV up for a single user per instance:

- authentication is off, because the Workbench proxy decides who can reach the app and
  workspace membership decides who can see its projects
- MDV keeps its working copy of projects and the SQLite database in `/app/mdv`, on the
  instance
- per-file database sync is off, so startup does not walk every file in every project
- the chat extension is not loaded

The image must run gunicorn with a single worker, which the MDV Dockerfile does. MDV registers
projects in process memory, so a second worker would not see projects the first one created.

## Before the first launch

The workspace needs a Cloud Storage bucket resource named `mdv-projects`, which holds the
projects that members share. Without it, MDV waits 10 minutes for the bucket at startup and then
opens every project read-only.

## Updating MDV

`docker-compose.yaml` pins the image by digest, so every member who creates the app from the
same version of this repository runs the same build. To move to a newer MDV, replace the digest
and the tag in the comment above it. An app that already exists keeps the image it was created
with, so create a new app to get the newer one.

## What persists

Workbench app storage is ephemeral, so treat everything on the instance as temporary. That
includes the `mdv-data` volume holding the projects and the SQLite database, which can be lost
when the app stops or restarts and is always lost when the app is deleted.

The durable copy of a project is in the workspace bucket, and MDV syncs its working copy in
`/app/mdv` with it:

- saving or renaming a project uploads its changed files to the bucket
- starting the app, loading the catalog or pressing Rescan brings in projects that are new or
  changed in the bucket
- images and other large data in those projects are read from the bucket as needed, and a
  project's data file is copied to the instance only when someone first changes it

A project that has never been saved or renamed exists only on the instance.

## Running it locally

You can run the app definition with Docker on your own machine to check a change before
launching it in Workbench:

1. Create the network Workbench would provide, with `docker network create app-network`.
2. Copy the repository to a scratch directory, and in the copy of `docker-compose.yaml` replace
   each `${templateOption:...}` value, for example `64m` for `shmSize` and `8192m` for
   `memoryLimit`. Add `MDV_PROJECTS_RESOURCE: ""` under `environment`, which turns the sync off
   so MDV does not wait for a bucket.
3. If your machine has no `/dev/fuse`, which is the case on macOS, remove the `devices` entry
   from the copy.
4. If port 5055 is already in use, change the host side of the port mapping, for example to
   `5099:5055`.
5. Run `docker compose up -d` in the copy and open `http://localhost:5055`, or the port you
   chose.

Verily's startup scripts do not run locally, because they need a Workbench instance. To check
that MDV works behind a prefix-stripping proxy like Workbench's, put a reverse proxy in front
that serves the app under a path such as `/app/test/proxy/5055/` and strips that path before
forwarding.

## References

- [Verily Workbench custom app examples](https://github.com/verily-src/workbench-app-devcontainers)
- [MDV](https://github.com/Taylor-CCB-Group/MDV)
