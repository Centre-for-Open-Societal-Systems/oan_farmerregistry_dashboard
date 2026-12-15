# Deployment ownership

This repository contains the farmer dashboard application and its Dockerfile.
It has no deployment pipeline or Helm chart. The owning registry repository
builds and publishes this image, runs verification, and deploys it using
`helm/farmer-registry-dashboard`. That chart retains the existing component
release/resource names; no release adoption or second release is performed.

Configure image references, IAM URLs, cookie domain, ingress, Secret references,
client identity and role bootstrap exclusively in the registry Helm values.
No staff user receives access by default. Role assignments are IAM policy;
approved bootstrap grants, if needed, are registry environment configuration.

The registry chart runs `iam/keycloak-setup.mjs` and `iam/register.mjs`, followed
by `iam/smoke.mjs` using this image. Smoke checks reject anonymous API access
and require real chart responses using the BFF service-account credentials.
`/api/health` remains a lightweight public liveness endpoint.

Never put credentials in source or bake environment URLs into the image.
Use `.env.example` only for isolated local development. The production browser
gate requires an IAM session and the dashboard client role. The API requires
its own service-account token; browser tokens are never forwarded to it.

Deploy only after the registry pipeline's ownership, backup, hook-rehearsal and
environment checks pass. The registry's staging deployment guards remain in
force. Merging this repository does not deploy the dashboard.

## Production (from `main`)

Production takes the immutable image UAT ran; nothing is rebuilt from `main`.

1. Promote `develop` → `staging` → `main` with merge commits. On `main`, the
   production gate (`ci/check_promotion.sh main`) passes only when main's tree is
   the tree of a `staging` commit, and archives `reports/release.json`.
2. The farmer-registry gated operator job reads the digest staging runs, requires
   its `org.opencontainers.image.revision` tree to equal main's tree, and copies
   that digest, unchanged, to `eoan/farmer-registry/dashboard-ui:main-<commit12>`.
   It proposes a prod pin by digest, committed to farmer-registry through pull requests.
3. The gated prod job deploys the pin after release approval and verifies the
   rollout: the running pod's imageID equals the pinned digest, `/api/health`
   answers, and anonymous dashboard and API access is refused.

Status: prod (ATI) has no dashboard UI release yet. Steps 2 and 3 need the
farmer-registry job, an ATI release with its values (IAM client, Secret, Master
Data URL, ingress) and the dashboard client in ATI's staff realm. Until they
exist, the gate on `main` only guarantees what such a release may run.
