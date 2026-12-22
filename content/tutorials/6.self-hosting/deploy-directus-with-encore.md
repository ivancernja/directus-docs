---
stableId: f9ed2f79-0ec1-4203-a560-49acfcf9b41c
slug: deploy-directus-with-encore
title: Deploy Directus to AWS or GCP with Encore
technologies:
  - encore
authors:
  - name: Ivan Cernja
    title: Guest Author
description: Run Directus locally and deploy it to AWS or GCP with Encore, using Postgres, Redis and the built-in Directus file storage drivers.
---

Run Directus locally with Postgres, log into the Studio and upload a file. Then deploy the same project to your AWS or Google Cloud account. [Encore](https://encore.dev/docs/quick-start) starts Postgres directly on your machine, and Directus stores local uploads in `./uploads`.

In your cloud, Encore provisions compute, Postgres (RDS or Cloud SQL), Redis (ElastiCache or Memorystore) and networking. Directus uses its built-in S3 or Google Cloud Storage driver for uploads. You supply a private bucket and grant access to the service. You can use a bucket you already manage with Terraform.

## Before You Start

- Node.js 26 or later, which Directus 12.6 and later require.
- Git and npm.
- The Encore CLI, installed with Homebrew or by following the [installation guide](https://encore.dev/docs/installation) for other platforms.

```bash [Terminal]
brew install encoredev/tap/encore
```

Deploying also needs an [Encore account](https://app.encore.dev) on [Pro or Enterprise](https://encore.dev/pricing) and an AWS account or Google Cloud project. Your cloud provider bills separately for the resources you deploy.

## Step 1: Create the project

Install the Directus CLI and the Encore Cloud SDK. These steps target Directus 12.7.0 and Encore 2.0.6.

```bash [Terminal]
mkdir my-directus && cd my-directus
git init
npm init -y
npm pkg set type=module
npm i --save-exact directus@12.7.0 @encore.dev/sdk@2.0.6
echo 26 > .nvmrc
```

Encore builds the production image on the Node.js version in `.nvmrc`. Keep packages, local files and secrets out of Git:

```bash [.gitignore]
node_modules/
uploads/
.env
secrets.user.toml
.encore/
```

## Step 2: Describe the app

Create `encore.app.json` to mark the root of the Encore app, and `encore.gateway.json` for the `api` gateway that receives incoming HTTP requests.

```json [encore.app.json]
{
  "$schema": "https://encore.dev/schemas/app.schema.json"
}
```

```json [encore.gateway.json]
{
  "name": "api"
}
```

Then describe Directus as a service, the unit Encore runs, builds and deploys, in `encore.service.json`. `dev.cmd` runs `server.ts` locally. For production, the build copies the script and npm manifests into the release directory and installs dependencies from the lockfile. Directus loads migrations, extensions and Studio files from disk, so this preserves the package layout and nested dependencies. `start` runs the same script in the release. The `expose` rule routes every request on the `api` gateway to Directus (`{*rest}` matches any path).

```json [encore.service.json]
{
  "name": "directus",
  "lang": "typescript",
  "dev": { "cmd": ["node", "server.ts"] },
  "build": {
    "cmd": ["sh", "-c", "cp server.ts package.json package-lock.json \"$ENCORE_OUTPUT_DIR\" && cd \"$ENCORE_OUTPUT_DIR\" && npm ci --omit=dev"]
  },
  "start": ["node", "server.ts"],
  "api": {
    "specs": [{ "type": "http", "prefix": "/", "name": "directus" }],
    "expose": [{ "gateway": "api", "path": "/{*rest}" }]
  }
}
```

## Step 3: Start Directus from Encore

Create `server.ts`, which declares the infrastructure, sets the [configuration variables](/configuration/general) Directus reads, and runs the Directus CLI to bootstrap and start the server.

```ts [server.ts]
import { spawn, spawnSync } from 'node:child_process'
import { join } from 'node:path'
import directus from 'directus/package.json' with { type: 'json' }
import { appMeta, gateway } from '@encore.dev/sdk/env'
import { secret } from '@encore.dev/sdk/config'
import { Database } from '@encore.dev/sdk/storage/postgres'
import { Database as Redis } from '@encore.dev/sdk/storage/redis'

// Directus's own migrations manage the schema, so it connects with admin access.
const db = new Database('directus')

// Shared cache, messages and scheduling for when Directus runs as several instances.
const redis = new Redis('directus-cache')

/** The secret Directus signs tokens with: a random string of at least 32 characters. */
const directusSecret = secret('DirectusSecret')

/** The password of the first admin user, created on the first start. */
const adminPassword = secret('DirectusAdminPassword')

const uploadsBucket = secret('UploadsBucket')

const cloud = appMeta().environment.cloud
const local = cloud === 'local'
const env = process.env

// Locally the connection string points at a Unix socket and has no hostname,
// which knex only parses with one in place.
env.DB_CLIENT = 'pg'
env.DB_CONNECTION_STRING = db.admin().connectionString.replace('@/', '@localhost/')

// Locally Directus runs as a single process and keeps its cache in memory.
if (!local) {
  env.REDIS = redis.connectionString
  env.CACHE_ENABLED ||= 'true'
  env.CACHE_STORE ||= 'redis'
  env.CACHE_AUTO_PURGE ||= 'true'
  // Scheduled Flows run once across all instances, not once per instance.
  env.SYNCHRONIZATION_STORE ||= 'redis'
}

// Encore passes the address to listen on as ENCORE_LISTEN_ADDR (host:port).
const addr = env.ENCORE_LISTEN_ADDR
if (addr) {
  env.HOST = addr.slice(0, addr.lastIndexOf(':'))
  env.PORT = addr.slice(addr.lastIndexOf(':') + 1)
}

env.PUBLIC_URL ||= gateway('api').url
env.SECRET ||= directusSecret() || (local ? 'local-development-only-secret-0123456789' : '')
env.ADMIN_EMAIL ||= 'admin@example.com'
env.ADMIN_PASSWORD ||= adminPassword() || (local ? 'directus' : '')

// Local files stay on disk. In the cloud, use the service identity.
if (local) {
  env.STORAGE_LOCATIONS = 'local'
  env.STORAGE_LOCAL_DRIVER = 'local'
  env.STORAGE_LOCAL_ROOT = './uploads'
} else if (cloud === 'aws') {
  if (!env.AWS_REGION) throw new Error('Expected AWS_REGION on ECS')
  env.STORAGE_LOCATIONS = 's3'
  env.STORAGE_S3_DRIVER = 's3'
  env.STORAGE_S3_BUCKET = uploadsBucket()
  env.STORAGE_S3_REGION = env.AWS_REGION
} else if (cloud === 'gcp') {
  env.STORAGE_LOCATIONS = 'gcs'
  env.STORAGE_GCS_DRIVER = 'gcs'
  env.STORAGE_GCS_BUCKET = uploadsBucket()
} else {
  throw new Error('Configure a storage driver for this environment')
}

// Install Directus's system tables on the first start and migrate them on
// later ones, creating the first admin user along with them.
const cli = join('node_modules', 'directus', directus.bin.directus)
const bootstrap = spawnSync(process.execPath, [cli, 'bootstrap'], {
  stdio: 'inherit',
})
if (bootstrap.status !== 0) process.exit(bootstrap.status ?? 1)

const server = spawn(process.execPath, [cli, 'start'], {
  stdio: 'inherit',
})
process.on('SIGTERM', () => server.kill('SIGTERM'))
process.on('SIGINT', () => server.kill('SIGINT'))
server.on('exit', (code) => process.exit(code ?? 1))
```

The gateway sets the public URL by default. You can override `PUBLIC_URL`, `SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` and the cache settings in your environment. The script sets the database, listen address, upload location and deployed Redis connection directly. Redis synchronizes scheduled Flows across replicas.

## Step 4: Choose file storage

The [Directus storage drivers](/configuration/files) accept the actual cloud bucket name. Encore SDK 2.0.6 doesn't expose that name for a bucket declared in code, so this guide uses a separate bucket. No cloud account is needed for the local test.

Before you deploy, create a private bucket or choose a dedicated one in your account. Record its name without `s3://` or `gs://`. In step 6 you'll save it as `UploadsBucket` for the deployed environment. Configure access for the running service once its identity exists.

- **AWS** — Use Amazon ECS and an S3 bucket in the same region. Allow the [ECS task role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html) to list that bucket and read, write and delete its objects. For large files, include permission to abort multipart uploads.
- **Google Cloud** — Use Cloud Run. Grant the [service identity](https://docs.cloud.google.com/run/docs/securing/service-identity) the Storage Object User role on that bucket.

Leave the driver credentials unset so the drivers use the service's identity. Local uploads stay on your machine when you deploy.

## Step 5: Run Directus locally

Start the app from the project's root.

```bash [Terminal]
encore run
```

The first start installs the Directus system tables and creates the admin user. Open the Studio at `http://api.localhost:4000/admin` and log in as `admin@example.com` with the password `directus`. In **File Library**, upload a small image, download it and compare it with the original. Check `./uploads` for the stored file. If you see a different port in the terminal, use that port in the Studio URL.

## Step 6: Deploy to AWS or GCP

Deployments go through the Encore Platform, which builds each pushed Git commit into a container image and provisions the service, database and Redis in an AWS or GCP account you connect to it.

Log in, and link the app to the Encore Platform. Linking creates the app there, records its ID in `encore.app.json` and adds an `encore` Git remote.

```bash [Terminal]
encore auth login
encore platform link
```

In the [Encore dashboard](https://app.encore.dev), connect your AWS or GCP account and create an environment named `production` with **Manual deployment**, as Encore's [AWS](https://encore.dev/docs/platform/deploy/aws) and [GCP](https://encore.dev/docs/platform/deploy/gcp) guides describe. New apps also come with a `staging` environment on Encore Cloud that deploys every push to `main`: to deploy only to your own cloud, set it to manual deployment under **staging** > **Settings** > **Deployment** before you push.

Use a fresh signing secret and a unique admin password, and enter the bucket name from step 4 at the last prompt. Set them for `production` with the Encore CLI, which reads each value from stdin:

```bash [Terminal]
node -e "console.log(require('node:crypto').randomBytes(32).toString('base64url'))" | encore secret set --service directus --env production DirectusSecret
encore secret set --service directus --env production DirectusAdminPassword
encore secret set --service directus --env production UploadsBucket
```

The Encore Platform builds from Git, so commit the project and push it, then deploy the branch to `production`:

```bash [Terminal]
git add .gitignore .nvmrc package.json package-lock.json encore.app.json encore.gateway.json encore.service.json server.ts
git commit -m "Deploy Directus with Encore"
git push encore HEAD:refs/heads/directus-deploy
encore deploy new --env production --commit HEAD --wait
encore env list
```

Grant bucket access as described in step 4 before accepting uploads. Once the deployment is live, open `/admin` on the `api` gateway's URL, which the Encore dashboard lists for the environment, and log in as `admin@example.com` with the password you set. Change the admin's email address under **User Directory** afterwards, since the address is only used to create the user on the first start.

Upload and download a new image. Look for its object in the cloud bucket. If the driver reports access denied, check that you granted access to the running task or service account and that the bucket name is correct. The identity used for deployment may be different.

## Next Steps

- [Configuration](/configuration/general) lists the variables you can add to the environment, such as email and authentication settings.
- [Encore's documentation](https://encore.dev/docs) covers environments, preview environments for pull requests, and the infrastructure Encore provisions.
