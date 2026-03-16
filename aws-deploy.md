# AWS App Runner Deployment Guide

You are guiding the user through deploying a Node.js/Docker app to AWS App Runner with GitHub Actions CI/CD and optional custom domain via Squarespace DNS.

---

## Step 1: Collect Required Information

Before doing anything else, ask the user for ALL of the following. Wait for their answers, then use them to fill in every `<PLACEHOLDER>` throughout the guide:

- **App name** — used for ECR repo, IAM role names, and secret names (e.g. `my-app`)
- **AWS Account ID** — 12-digit number found in top-right of the AWS console
- **AWS Region** — e.g. `us-east-1`
- **GitHub username** — exact case as it appears in the GitHub URL
- **GitHub repository name** — exact case as it appears in the GitHub URL
- **Port your app listens on** — default is `3000`
- **Node.js version** — recommend `22`
- **Runtime secrets/env vars** — ask: *"List every secret or environment variable your app needs at runtime (e.g. DATABASE_URL, API_TOKEN). For each one, provide the name and whether it should come from AWS Secrets Manager or be set as plain text."* Provide this example:

  ```asci
  Example:
  - SANITY_TOKEN → Secrets Manager (sensitive)
  - NODE_ENV → plain text: "production"
  ```

- **Custom domain?** — yes/no. If yes, ask for the domain name and confirm they use Squarespace as their DNS provider.

Once you have all answers, confirm them back to the user before proceeding.

---

## Step 2: Prerequisites Check

Ask: *"Have you installed the AWS CLI and Docker Desktop on your machine?"*

- **AWS CLI**: required for the one-time OIDC setup and the manual first image push
- **Docker Desktop**: must be running during the manual first push

If not installed:

- AWS CLI: `brew install awscli` (Mac) or see AWS docs
- Docker Desktop: download from docker.com/products/docker-desktop

---

## Phase 1: One-Time AWS Setup

For each sub-step below, ask: *"Have you already completed this step?"* If yes, skip to the next one.

---

### 1.1 Create ECR Repository

In the AWS Console → ECR → Create repository:

- **Name**: `<APP_NAME>`
- **Region**: `<REGION>`
- **Visibility**: Private

Note the repository URI:

```asci
<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/<APP_NAME>
```

---

### 1.2 Store Secrets in AWS Secrets Manager

For each secret the user listed, create a secret in Secrets Manager:

- **Name**: `<APP_NAME>/<SECRET_NAME>` (e.g. `my-app/sanity-token`)
- **Type**: Other type of secret → Plaintext
- **Value**: the actual secret value

Note the ARN for each secret — you'll need it in step 1.3.

---

### 1.3 Create App Runner Instance Role

This role allows the running container to read secrets from Secrets Manager. Required if any env vars come from Secrets Manager.

**In IAM → Roles → Create Role:**

1. **Trusted entity type**: Custom trust policy — paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "tasks.apprunner.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

> ⚠️ App Runner does NOT appear in the IAM use case dropdown — you must use a custom trust policy.

1. **Permissions**: Attach the managed policy `AWSSecretsManagerClientReadOnlyAccess`

2. **Role name**: `<APP_NAME>-apprunner-instance`

---

### 1.4 Do the Manual First Image Push

App Runner needs an existing image in ECR before you can create the service. This is a one-time bootstrap — GitHub Actions handles all future pushes.

First build and verify the app works locally:

```bash
docker build -t <APP_NAME> .
docker run -p <PORT>:<PORT> -e SECRET_NAME=<value> <APP_NAME>
# Visit http://localhost:<PORT> — confirm the app loads
```

Then push to ECR:

```bash
# Authenticate
aws ecr get-login-password --region <REGION> | \
  docker login --username AWS --password-stdin \
  <ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com

# Tag and push
ECR="<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/<APP_NAME>"
docker tag <APP_NAME>:latest $ECR:latest
docker push $ECR:latest
```

---

### 1.5 Create App Runner Service

In AWS Console → App Runner → Create service:

| Setting | Value |
|---|---|
| Source | Amazon ECR (private, NOT ECR Public) |
| Image URI | `<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/<APP_NAME>:latest` |
| ECR access role | Create new service role (AWS auto-creates it) |
| Deployment trigger | Automatic |
| Port | `<PORT>` |
| CPU | 0.25 vCPU |
| Memory | 0.5 GB |
| Instance role | `<APP_NAME>-apprunner-instance` |

> ⚠️ The image URI must include `:latest` — the service creation will fail without it.

**Environment variables** — for each secret from Secrets Manager:

- Key: `<SECRET_NAME>`
- Value: reference from Secrets Manager → `<APP_NAME>/<SECRET_NAME>`

For plain text env vars, add them directly.

> ⚠️ If the service ends up in "Create failed" state: click the **Deploy** button to retry with the same image, or delete and recreate the service.

---

### 1.6 Set Up GitHub OIDC Provider

This enables keyless auth — GitHub Actions gets short-lived AWS credentials instead of storing static keys.

Run once via AWS CLI:

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1
```

> ⚠️ Make sure `--thumbprint-list` has two dashes. A missing dash will silently fail.

---

### 1.7 Create GitHub Actions IAM Role

**In IAM → Roles → Create Role:**

1. **Trusted entity type**: Custom trust policy — paste:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:<GITHUB_USERNAME>/<GITHUB_REPO>:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

> ⚠️ The `sub` value is **case-sensitive** — it must exactly match your GitHub username and repo name as they appear in the GitHub URL (e.g. `MadRiver44/real-estate-ropes`, not `madriver44/Real-Estate-Ropes`).

1. Skip the permissions page — we'll add an inline policy after.

2. **Role name**: `github-actions-<APP_NAME>`

3. After creating the role → **Permissions tab** → **Add permissions** → **Create inline policy** → JSON:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:PutImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload"
      ],
      "Resource": "arn:aws:ecr:<REGION>:<ACCOUNT_ID>:repository/<APP_NAME>"
    }
  ]
}
```

> ⚠️ The ECR resource ARN uses `arn:aws:ecr:` — NOT `arn:aws:iam:`.

**Policy name**: `ecr-push-<APP_NAME>`

Note the role ARN: `arn:aws:iam::<ACCOUNT_ID>:role/github-actions-<APP_NAME>`

---

### 1.8 Add GitHub Repository Secrets

In your GitHub repo → Settings → Secrets and variables → Actions → New repository secret:

| Secret name | Value |
|---|---|
| `AWS_ROLE_ARN` | `arn:aws:iam::<ACCOUNT_ID>:role/github-actions-<APP_NAME>` |
| `AWS_REGION` | `<REGION>` |
| `ECR_REGISTRY` | `<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com` |

For each runtime secret the user listed:

| Secret name | Value |
|---|---|
| `<SECRET_NAME>` | the actual secret value |

---

## Phase 2: Code & Config Files

Ask: *"Do you already have a Dockerfile in your project?"*

### 2.1 Dockerfile

Create or update `Dockerfile` at your app root:

```dockerfile
FROM node:<NODE_VERSION>-alpine AS development-dependencies-env
COPY . /app
WORKDIR /app
RUN npm ci

FROM node:<NODE_VERSION>-alpine AS production-dependencies-env
COPY ./package.json package-lock.json /app/
WORKDIR /app
RUN npm ci --omit=dev --ignore-scripts

FROM node:<NODE_VERSION>-alpine AS build-env
COPY . /app/
COPY --from=development-dependencies-env /app/node_modules /app/node_modules
WORKDIR /app
RUN npm run build

FROM node:<NODE_VERSION>-alpine
ENV NODE_ENV=production
COPY ./package.json package-lock.json /app/
COPY --from=production-dependencies-env /app/node_modules /app/node_modules
COPY --from=build-env /app/build /app/build
WORKDIR /app
EXPOSE <PORT>
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
CMD ["npm", "run", "start"]
```

> ⚠️ **Gotchas:**
>
> - Use `node:22-alpine` or later — older versions have unpatched vulnerabilities
> - `--ignore-scripts` on the prod install stage prevents Husky and other dev lifecycle scripts from running and crashing the build
> - `ENV NODE_ENV=production`, `EXPOSE <PORT>`, and the non-root user (`appuser`) are all required

---

### 2.2 .dockerignore

Create `.dockerignore` at your app root:

```
.react-router
build
node_modules
coverage
cypress
.env
.env.*
*.md
.husky
.gitignore
.prettierignore
.prettierrc
```

> ⚠️ **Do NOT add** `vite.config.ts`, `tsconfig.json`, or any other config files needed at build time — the build stage needs them. Only the final image stage is lean (it only copies `package.json`, `node_modules`, and `build/`).

> ⚠️ Always include `.env` and `.env.*` — this prevents secrets from leaking into the image.

---

### 2.3 Check Production Dependencies

Before building the Docker image, verify that every package your app imports at **runtime** is in `dependencies` — not `devDependencies`.

A common trap: a package gets installed transitively through a dev tool, works locally, then disappears in production when `--omit=dev` strips dev packages.

Check your `package.json`. Any package imported in your server-side code (loaders, API routes, utilities) must be in `dependencies`. Run:

```bash
npm install <package-name>
```

to move it from transitive/dev to an explicit production dependency.

---

### 2.4 GitHub Actions Workflow

**First, find your git root:**

```bash
git rev-parse --show-toplevel
```

Create `.github/workflows/deploy.yml` **at the git root** (not inside a subdirectory). If your app code is in a subdirectory, set `working-directory` accordingly.

> ⚠️ GitHub Actions only detects workflows in `.github/workflows/` at the repository root. Placing the file anywhere else means it will never trigger.

```yaml
name: CI/CD — Build & Deploy

on:
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

jobs:
  test-and-deploy:
    name: Test, Build & Deploy to AWS App Runner
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '<NODE_VERSION>'
          cache: 'npm'
          cache-dependency-path: <PATH_TO_PACKAGE_LOCK>

      - name: Install dependencies
        working-directory: <APP_SUBDIRECTORY>
        run: npm ci

      - name: Lint
        working-directory: <APP_SUBDIRECTORY>
        run: npm run lint

      - name: Type check
        working-directory: <APP_SUBDIRECTORY>
        run: npm run typecheck

      - name: Unit tests
        working-directory: <APP_SUBDIRECTORY>
        run: npm run test

      - name: Build app
        working-directory: <APP_SUBDIRECTORY>
        run: npm run build
        env:
          <SECRET_NAME>: ${{ secrets.<SECRET_NAME> }}

      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Log in to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, tag, and push Docker image to ECR
        working-directory: <APP_SUBDIRECTORY>
        env:
          IMAGE_URI: ${{ secrets.ECR_REGISTRY }}/<APP_NAME>
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $IMAGE_URI:$IMAGE_TAG -t $IMAGE_URI:latest .
          docker push $IMAGE_URI:$IMAGE_TAG
          docker push $IMAGE_URI:latest

      # App Runner auto-deploys when it detects the new :latest push to ECR.
```

> ⚠️ If the app directory is the git root, omit `working-directory` and set `cache-dependency-path: package-lock.json`.

> ⚠️ The Node version here should match the version in your Dockerfile.

---

### 2.5 .env.example

Create `.env.example` documenting all required env vars (never commit the actual `.env`):

```
# Example — copy to .env and fill in real values
# In production: stored in AWS Secrets Manager as "<APP_NAME>/<SECRET_NAME>"
<SECRET_NAME>=your_value_here
```

---

## Phase 3: Verify the Pipeline

Push to `main` and watch the pipeline:

1. GitHub → **Actions** tab — confirm all steps pass: Lint → Typecheck → Tests → Build → ECR Push
2. AWS App Runner console → **Deployments** tab — status should go `In progress` → `Succeeded`
3. Visit the App Runner URL (`xxxxxx.<REGION>.awsapprunner.com`) — confirm the app loads

---

## Phase 4: Custom Domain via Squarespace DNS

Skip this phase if the user has no custom domain.

### 4.1 Link Domain in App Runner

In App Runner console → your service → **Custom domains** → **Link domain**:

1. Enter the apex domain (e.g. `example.com`) → confirm
2. Note all DNS records App Runner provides
3. Repeat for `www.example.com`

App Runner will give you:

- **Validation CNAMEs** (for SSL certificate via ACM) — one set per domain
- **Routing records** (CNAME/ALIAS pointing to your App Runner URL) — one per domain

### 4.2 Update Squarespace DNS

Go to **Squarespace → Domains → your domain → DNS Settings**.

**First, delete all existing default records** for `@` and `www` — Squarespace creates A records and a CNAME pointing to their own servers. These must be removed before your new records will work.

> ⚠️ Squarespace default records look like:
>
> - `@` A `198.185.159.145` (and 3 more A records)
> - `www` CNAME `ext-sq.squarespace.com`
> - `@` HTTPS record
> Delete all of them.

**Add validation CNAMEs** — for each record App Runner provided:

| Host | Type | Data |
|---|---|---|
| `<PREFIX_ONLY>` | CNAME | `<acm-validations-value>` |

> ⚠️ In the Squarespace HOST field, enter **only the prefix** — do NOT include `.yourdomain.com` at the end. Squarespace appends the domain automatically. If you include the domain, the record will be created at `prefix.yourdomain.com.yourdomain.com` which will never validate.
>
> Example — App Runner gives: `_abc123.example.com.`
> Enter in Squarespace HOST: `_abc123` ← just this part

**Add routing records:**

| Host | Type | Data |
|---|---|---|
| `@` | ALIAS | `<your-app-runner-url>.awsapprunner.com` |
| `www` | CNAME | `<your-app-runner-url>.awsapprunner.com` |

> ⚠️ The apex (`@`) record must be **ALIAS** type, not CNAME. Squarespace supports ALIAS for root domains.

### 4.3 Wait for Propagation

- DNS propagation: up to 4 hours (TTL from deleted records)
- SSL certificate validation: up to 48 hours after DNS propagates
- Monitor in App Runner → Custom domains — status: `Pending certificate DNS validation` → `Active`
- Track DNS propagation at **dnschecker.org** — search for your domain with CNAME type

Once status shows **Active**, visit `https://yourdomain.com` — the site is live. 🎉

---

## Common Errors Reference

| Error | Cause | Fix |
|---|---|---|
| `npm ci --omit=dev` fails with `husky: not found` | Husky prepare script runs without husky installed | Add `--ignore-scripts` to the command |
| `React Router Vite plugin not found` | `vite.config.ts` excluded from Docker build context | Remove `vite.config.ts` from `.dockerignore` |
| `Cannot find package 'X'` on startup | Package is in `devDependencies` but used at runtime | Run `npm install X` to move it to `dependencies` |
| `Health check failed on TCP port <PORT>` | Container not starting — check application logs | Run image locally with `docker run` to see startup errors |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Trust policy repo name case mismatch | Update trust policy `sub` to match exact GitHub URL casing |
| `Invalid ARN` in IAM policy | Used `arn:aws:iam::` instead of `arn:aws:ecr::` | Fix resource ARN prefix to `arn:aws:ecr:<REGION>:<ACCOUNT_ID>:repository/<APP_NAME>` |
| GitHub Actions workflow not triggering | Workflow file not at git root | Run `git rev-parse --show-toplevel` to find git root, move file there |
| App Runner image URI invalid | Missing `:latest` tag | Append `:latest` to the image URI |
| DNS not propagating / cert pending after 8+ hours | HOST field includes domain suffix in Squarespace | Delete and re-add CNAME records with prefix only |
