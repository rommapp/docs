---
title: Development Setup
description: Run RomM locally for development
---

<!-- trunk-ignore-all(markdownlint/MD024) -->

# Setting up RomM for development

## Prerequisites

| Tool    | Needed for                                                   |
| ------- | ------------------------------------------------------------ |
| Python  | 3.14 or newer, pinned in `.python-version`                   |
| Node.js | 26, with npm 11.10 or newer, per `frontend/package.json`     |
| uv      | Dependencies, and it fetches the Python in `.python-version` |
| Docker  | For the database, Valkey, and the optional streaming stack   |

On Windows, develop inside [WSL](https://learn.microsoft.com/windows/wsl/install), because the frontend dev dependency `@posthog/coherence` installs only on Linux and macOS.

## Option 1: Using Docker

You can run RomM for development with the provided Docker Compose configuration, which keeps all dependencies inside Docker containers.

### Environment setup

#### Create the mock structure with at least one ROM and empty config for manual testing

```sh
mkdir -p romm_mock/library/roms/switch
touch romm_mock/library/roms/switch/metroid.xci
mkdir -p romm_mock/resources
mkdir -p romm_mock/assets
mkdir -p romm_mock/config
touch romm_mock/config/config.yml
```

#### Copy env.template to .env and fill the variables

```sh
cp env.template .env
```

```dotenv
ROMM_BASE_PATH=/app/romm
DEV_MODE=true
```

#### Build the image

```sh
docker compose build  # or `docker compose build --no-cache` to rebuild from scratch
```

The dev image builds on the same Alpine base as the production image. `frontend/node_modules` lives in an anonymous volume that outlives the container, so after a rebuild that changes dependencies or the base image, recreate it with `docker compose up -d --renew-anon-volumes`.

#### Spin up the Docker containers

```sh
docker compose up -d
```

The app is then available at `http://localhost:3000`. The volume mounts reflect code changes in the app automatically.

## Option 2: Manual setup

### Environment setup

#### Create the mock structure with at least one ROM and empty config for manual testing

```sh
mkdir -p romm_mock/library/roms/switch
touch romm_mock/library/roms/switch/metroid.xci
mkdir -p romm_mock/resources
mkdir -p romm_mock/assets
mkdir -p romm_mock/config
touch romm_mock/config/config.yml
```

#### Copy env.template to .env and fill the variables

```sh
cp env.template .env
```

#### Install system dependencies

```sh
# https://mariadb.com/docs/skysql-previous-release/connect/programming-languages/c/install/#Installation_via_Package_Repository_(Linux):
sudo apt install libmariadb3 libmariadb-dev libpq-dev

# Build and configure RAHasher (optional)
# This is only required to calculate RA hashes
# Users on macOS can skip this step as RAHasher is not supported
git clone --recursive https://github.com/RetroAchievements/RALibretro.git
cd ./RALibretro
git checkout 1.8.3
git submodule update --init --recursive
make HAVE_CHD=1 -f ./Makefile.RAHasher
cp ./bin64/RAHasher /usr/bin/RAHasher
```

#### Install python dependencies

Install uv (see <https://docs.astral.sh/uv/getting-started/installation/>):

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Then create the virtual environment and install the dependencies using uv:

```sh
uv venv
source .venv/bin/activate
uv sync --all-extras --dev
```

#### Spin up the database and other services

```sh
docker compose up -d
```

The dev database is PostgreSQL. To develop against MariaDB instead, run your own server and create the test database with `backend/romm_test/setup.sql`. In `.env`, set `ROMM_DB_DRIVER=mariadb`, `DB_PORT=3306` and your server's `DB_HOST`. Tests use PostgreSQL by default, regardless of `.env`, so run them with `ROMM_DB_DRIVER=mariadb DB_PORT=3306 uv run pytest`.

Two optional stacks have their own compose files:

```sh
docker compose -f docker-compose.oidc.yml up -d      # Authentik, for testing OIDC
docker compose -f docker-compose.streaming.yml up -d # webstation, for emulator streaming
```

The streaming image is amd64 only and runs to several GB, so it's opt-in.

#### Run the backend

_Migrations will be run automatically when running the backend._

```sh
cd backend
uv run python3 main.py
```

#### Run the task workers

Manual tasks are refused, and scheduled jobs stay queued, until an RQ worker listens on their queue. Scans and streaming teardowns each have a worker of their own. Run each command in its own terminal. They read the Valkey connection from the same `REDIS_*` settings in `.env` as the backend:

```sh
cd backend
uv run rq worker -c config --worker-class handler.rq_worker.RomMWorker --with-scheduler high default low
uv run rq worker -c config --worker-class handler.rq_worker.RomMWorker --with-scheduler scans
uv run rq worker -c config --worker-class handler.rq_worker.PreloadingWorker --with-scheduler streaming
uv run rq cron -c config tasks.cron_config
```

`--with-scheduler` releases delayed jobs, such as the rescans the filesystem watcher waits out, and `rq cron` registers the recurring schedule that the workers then run.

### Setting up the frontend

#### Install node.js dependencies

```sh
cd frontend
npm install
```

#### Create symlink to library and resources

```sh
mkdir assets/romm
ln -s ../romm_mock/resources assets/romm/resources
ln -s ../romm_mock/assets assets/romm/assets
```

#### Run the frontend

```sh
npm run dev
```

Set `DEV_VUE_DEVTOOLS=true` in the repo-root `.env` to enable Vue DevTools in the dev server, toggled with Alt+Shift+D.

#### Run the frontend against a remote RomM

Set `DEV_PROXY_TARGET` in the repo-root `.env` to another instance's origin, such as a home server with a full library:

```sh
DEV_PROXY_TARGET=https://romm.example.com
```

Vite then proxies `/api`, `/ws`, `/netplay`, `/openapi.json`, the EasyRPG player's game files and `/assets/romm` to that instance instead of the local backend, which you don't need to run. Leave it empty to keep the default `http://127.0.0.1:${DEV_PORT}`. The remote's TLS certificate must be valid. Sign in with a username and password, because OIDC doesn't work through the proxy: the identity provider redirects to the remote's `OIDC_REDIRECT_URI`, so the session never reaches localhost.

## Setting up the linter

We use [Trunk](https://trunk.io) for linting, which combines multiple linters and formatters with sensible defaults and a single configuration file. You'll need to install the Trunk CLI to use it.

### Install the Trunk CLI

```sh
curl https://get.trunk.io -fsSL | bash
```

Alternative installation methods can be found [in their docs](https://docs.trunk.io/check/usage#install-the-cli). On commit, the linter will run automatically. To run it manually, use the following commands:

```sh
trunk fmt
trunk check
```

**Failing to install and run the linter will result in a failed CI check, which won't allow us to merge your PR.**

## Test setup

### Create the test user and database

```sh
docker exec -i romm-db-dev sh -c 'psql -U "$POSTGRES_USER" -d postgres' < backend/romm_test/setup_postgresql.sql
```

### Run tests

_Migrations will be run automatically when running the tests._

```sh
cd backend
# path or test file can be passed as argument to test only a subset
uv run pytest [path/file]
# or run the whole suite, with one worker per CPU core
uv run pytest -n auto
```

Each `-n` worker gets its own database (`romm_test_gw0`, `romm_test_gw1` and so on), created on demand, and the setup script grants the test user the rights to create them. On MariaDB, a new worker database is copied from a `romm_test_template_<digest>` database that the run migrates once and keeps. The digest covers `alembic/`, `models/` and `utils/`, so editing any of them builds a new template. Drop `-n auto` when debugging with `--pdb` or `-s`, which don't work under parallel workers.
