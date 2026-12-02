# QA Test Platform Infrastructure

This repository builds an independent platform for running automated tests. It does not store product test cases or replace the existing Jenkins or remote Selenium Grid setup.

Phase 1 goals:

1. Keep the existing `Jenkins -> remote Selenium Grid` production workflow.
2. Set up a fallback Selenium Grid on local Kubernetes.
3. Let Jenkins or an operator select the remote or local Grid before a test starts.
4. Add a Kubernetes Job to run the pytest runner in a later phase.
5. Use Terraform only for future cloud infrastructure; it will not manage short-lived test Jobs.

## Responsibilities

| Layer | Responsibility |
|---|---|
| Jenkins | Test entry point, scheduling, parameters, and Grid selection |
| pytest repository | Test cases, fixtures, assertions, and runner image |
| Selenium Grid | Accepts WebDriver sessions and assigns browser nodes |
| Kubernetes / Helm | Deploy, restart, scale, and clean up local Grid components |
| Terraform | Creates cloud networking, clusters, registries, storage, and IAM resources |

## Repository layout

```text
qa-test-platform-infra/
├── docs/
│   ├── architecture.md
│   └── jenkins-integration.md
├── helm/
│   └── selenium-grid/
│       └── values-local.yaml
├── kubernetes/
│   ├── namespaces/
│   │   └── qa-platform.yaml
│   └── test-runner/
│       ├── configmap.example.yaml
│       └── job-web-smoke.example.yaml
├── scripts/
│   ├── check-prerequisites.sh
│   └── select-grid.sh
└── terraform/
    └── README.md
```

## Prerequisites

- Docker
- A local Kubernetes cluster, such as Docker Desktop Kubernetes, kind, or k3d
- `kubectl`
- Helm 3
- `curl`
- Terraform only when starting the cloud phase

Check the local tools:

```bash
./scripts/check-prerequisites.sh
```

## Phase 1: local fallback Grid

Create namespaces:

```bash
kubectl apply -f kubernetes/namespaces/qa-platform.yaml
```

Install the official Selenium Grid chart:

```bash
helm repo add docker-selenium https://www.selenium.dev/docker-selenium
helm repo update
helm upgrade --install selenium-grid docker-selenium/selenium-grid \
  --namespace selenium-grid \
  --create-namespace \
  --values helm/selenium-grid/values-local.yaml
```

For local inspection, forward the Grid router without exposing it permanently:

```bash
kubectl port-forward \
  --namespace selenium-grid \
  service/selenium-grid-router \
  4444:4444
```

Open `http://127.0.0.1:4444/ui`.

> Service names can change between chart versions. Confirm them with
> `kubectl get service -n selenium-grid` after installation.

## Grid selection

The selector checks health before a test starts. It does not migrate an active browser session.

```bash
GRID_MODE=auto \
REMOTE_GRID_URL=http://remote-grid.example:4444/wd/hub \
LOCAL_GRID_URL=http://127.0.0.1:4444/wd/hub \
./scripts/select-grid.sh
```

Supported modes:

- `remote`: require the remote Grid.
- `local`: require the local Grid.
- `auto`: prefer remote, then fall back to local.

Use the printed URL as the existing pytest option:

```bash
SELECTED_GRID_URL="$(GRID_MODE=auto \
  REMOTE_GRID_URL="$REMOTE_GRID_URL" \
  LOCAL_GRID_URL="$LOCAL_GRID_URL" \
  ./scripts/select-grid.sh)"

pytest tests/hk_sanity_web \
  -m part_3 \
  -n 1 \
  --use-grid \
  --selenium-grid-url="$SELECTED_GRID_URL" \
  --web-headless
```

## Phase 2: test-runner Job

`kubernetes/test-runner/job-web-smoke.example.yaml` is intentionally an example. Before applying it:

1. Build an immutable test-runner image from the test repository.
2. Replace the example image with a real registry tag or digest.
3. Set the selected Grid URL through ConfigMap or Jenkins.
4. Start with read-only tests and one browser session.
5. Upload Allure, logs, and screenshots before the Pod is deleted.

## Phase 3: Terraform and cloud

Terraform is intentionally deferred until the local architecture works. See `terraform/README.md` for its boundary and planned resources.

## Safety rules

- Never commit credentials, OTPs, cookies, API keys, or cloud credentials.
- Fallback occurs before session creation; an active WebDriver session cannot move between Grids.
- Keep `backoffLimit: 0` for tests that create accounts, orders, payments, or inventory changes.
- Do not use `latest` image tags for repeatable test execution.
- Keep the current Jenkins/Grid flow available during the experiment.

