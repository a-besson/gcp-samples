# GCP Samples

<p align="center">
  <img src="https://img.icons8.com/?size=100&id=fpGM2cINbbu4&format=png&color=000000" alt="Google Cloud"/>
</p>

<p align="center">
  <strong>Google Cloud Platform Samples</strong><br/>
  Terraform · Cloud Run · GKE · Security by Design · CI/CD
</p>

---

## 🚀 Getting Started

### Prerequisites

Install the required tools before running any sample:

**macOS (Homebrew)**

```bash
brew install terraform go-task/tap/go-task trivy pre-commit terraform-docs gitleaks libpq kics
# tflint is a Homebrew cask (terraform-linters/tap), not a formula
brew install --cask google-cloud-sdk terraform-linters/tap/tflint
# On macOS, link libpq to get psql
echo 'export PATH="/usr/local/opt/libpq/bin:$PATH"' >> ~/.zshrc
```

**Linux (apt + curl)**

```bash
sudo apt-get update && sudo apt-get install -y curl unzip python3-pip

# Terraform
curl -fsSL https://releases.hashicorp.com/terraform/1.17.2/terraform_1.17.2_linux_amd64.zip \
  -o terraform.zip && unzip terraform.zip && sudo mv terraform /usr/local/bin/

# Task
sh -c "$(curl --location https://taskfile.dev/install.sh)" -- -d -b /usr/local/bin

# Trivy
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh \
  | sh -s -- -b /usr/local/bin

# tflint (the old install_linux.sh one-liner was retired; verified binary download instead)
curl -sSLO https://github.com/terraform-linters/tflint/releases/latest/download/tflint_linux_amd64.zip \
  && curl -sSLO https://github.com/terraform-linters/tflint/releases/latest/download/checksums.txt \
  && sha256sum --ignore-missing -c checksums.txt \
  && unzip tflint_linux_amd64.zip && sudo mv tflint /usr/local/bin/

# terraform-docs
# (same version as the CI, otherwise the generated TFDOCS.md tables drift)
curl -sSLO https://github.com/terraform-docs/terraform-docs/releases/download/v0.25.1/terraform-docs-v0.25.1-linux-amd64.tar.gz \
  && curl -sSLO https://github.com/terraform-docs/terraform-docs/releases/download/v0.25.1/terraform-docs-v0.25.1.sha256sum \
  && sha256sum --ignore-missing -c terraform-docs-v0.25.1.sha256sum \
  && tar -xzf terraform-docs-v0.25.1-linux-amd64.tar.gz terraform-docs && sudo mv terraform-docs /usr/local/bin/

# gitleaks
curl -sSfL https://github.com/gitleaks/gitleaks/releases/latest/download/gitleaks_linux_x64_tar.gz \
  | tar -xz && sudo mv gitleaks /usr/local/bin/

# pre-commit
pip install pre-commit

# gcloud SDK
curl https://sdk.cloud.google.com | bash && exec -l $SHELL
```

### Authenticate with GCP

```bash
gcloud auth application-default login
gcloud config set project <YOUR_PROJECT_ID>
```

### Configure and run

```bash
cp .env.example .env      # then set PROJECT_ID, REGION and the TF_VAR_* values (never commit .env)
task --list               # root commands
```

| Root command | Role |
|---|---|
| `task init` | Installs the system dependencies (Homebrew) |
| `task apply-all` / `task destroy-all` | Deploys / destroys `base` first, then the samples in parallel (**billable**: check the FinOps notes of each sample first) |
| `task test-all` | Terraform tests of every sample, **offline** (`mock_provider`: no GCP credentials, nothing is created; the CI runs the same tests). Checks against deployed resources live in each sample's `task e2e` |
| `task review` | `pre-commit run --all-files` |

`gce-g2-gpu-instance` (GPU) is deliberately outside `apply-all`/`destroy-all` (its offline tests are part of `test-all`): deploy it on its own from its folder. Each sample also has its own `Taskfile.yml` (`cd samples/<name> && task --list`). Deploy [`base`](samples/base/) first: the other samples read its VPC.

---

## 📁 Samples

| Name | Description | README |
|---|---|---|
| [alb-internal](samples/alb-internal/) | API Spring Boot 4/Java 25 sur Cloud Run derrière un ALB régional interne, Cloud Armor, IAP et Cloud SQL PostgreSQL CMEK via PSC. | [→ README](samples/alb-internal/README.md) |
| [base](samples/base/) | Déploiement du réseau VPC de base avec sous-réseaux isolés. | [→ README](samples/base/README.md) |
| [cloudrun-service](samples/cloudrun-service/) | Service web Cloud Run Python déployé sur VPC privé avec Terraform. | [→ README](samples/cloudrun-service/README.md) |
| [cloudrun-job](samples/cloudrun-job/) | Job Cloud Run Python pour exécution de batchs asynchrones. | [→ README](samples/cloudrun-job/README.md) |
| [cloudrun-bastion](samples/cloudrun-bastion/) | Bastion HTTP Proxy (Tinyproxy) sur Cloud Run protégé par IAP via HTTPS Load Balancer avec Direct VPC Egress. | [→ README](samples/cloudrun-bastion/README.md) |
| [gke-base-sample](samples/gke-base-sample/) | Cluster GKE Autopilot privé avec Nginx interne sur ILB et NetworkPolicy. | [→ README](samples/gke-base-sample/README.md) |
| [gce-g2-gpu-instance](samples/gce-g2-gpu-instance/) | Instance GCE G2 avec GPU NVIDIA L4 pour exécuter des LLMs (Gemma/Ollama) via tunnel IAP privé. | [→ README](samples/gce-g2-gpu-instance/README.md) |

---

## 🗂️ Project Structure

```text
gcp-samples/
├── AGENTS.md             # Single agent instruction file (Claude Code, Gemini CLI, Antigravity)
│                         # Global rules & skills live at the workstation level, not in this repo.
├── Taskfile.yml          # Root orchestration (apply-all, destroy-all, test-all, review)
├── CHANGELOG.md          # One "Daily Log" entry per day
├── renovate.json         # Renovate dependency updates (automerge minor/patch, 7-day cooling-off)
├── .env.example          # Template of the shared .env read by every Taskfile
├── samples/              # GCP use-case samples
│   ├── alb-internal/
│   ├── base/
│   ├── cloudrun-service/
│   ├── cloudrun-job/
│   ├── cloudrun-bastion/
│   ├── gce-g2-gpu-instance/
│   └── gke-base-sample/
├── .github/workflows/    # CI (no cloud credentials): see "CI" below
├── .pre-commit-config.yaml   # Hygiene, gitleaks, Terraform fmt/validate/docs/tflint, conventional commits
├── .tflint.hcl           # Shared TFLint config (pre-commit + CI)
├── .terraform-docs.yml   # Shared terraform-docs template of every TFDOCS.md
├── kics.config           # Shared KICS config (task/CI)
├── trivy.yaml            # Shared Trivy config (CI)
└── .trivyignore.yaml     # Scoped, justified Trivy exceptions
```

---

## 🔁 CI

GitHub Actions workflows live in `.github/workflows/` and run **on pull requests only** (no `push` trigger). CI is offline: it never runs `plan`, `apply` or e2e tests and holds no cloud credentials (the only secrets are `DHI_USERNAME`/`DHI_TOKEN`, used to pull Docker Hardened Images for the container scan).

| Workflow | Role |
|---|---|
| `build-<sample>.yml` (x7: `base`, `alb-internal`, `cloudrun-bastion`, `cloudrun-job`, `cloudrun-service`, `gce-g2-gpu-instance`, `gke-base-sample`) | One per sample, filtered on `samples/<sample>/**`: `terraform fmt` → `init -backend=false` + `validate` (every root) → `tflint` → `terraform test` (offline, mock providers) and, for `alb-internal`, `mvn compile/test/package/verify` |
| `_build-sample.yml` | Reusable workflow called by every `build-*` |
| `check-quality.yml` | Repo-wide `pre-commit run --all-files` (gitleaks, fmt, validate, tflint, generated `TFDOCS.md`) |
| `check-cyber.yml` | Repo-wide KICS, Trivy `config` + `fs` (vuln, secret) and a Trivy image scan per Dockerfile/Containerfile |

Adding a sample means adding a `build-<sample>.yml` caller (copy an existing one). Actions are pinned by commit SHA and every workflow uses `permissions: contents: read`. Run the same checks locally with `pre-commit run --all-files`, `actionlint` and `trivy config --config trivy.yaml .`. Commit messages must follow Conventional Commits (`conventional-pre-commit`, run `pre-commit install` once: it installs the `pre-commit` and `commit-msg` hooks).

### 🔄 Dependency updates

[Renovate](https://docs.renovatebot.com/) (`renovate.json`) keeps GitHub Actions, Docker base images, Terraform providers/modules, pip and Maven dependencies, and `pre-commit` hook revisions up to date. Actions and images are pinned by digest, updates wait 7 days after release (`minimumReleaseAge`) and at most 5 PRs stay open. Minor/patch/digest updates are squash-automerged once the CI is green; major updates need approval from the Dependency Dashboard. Image references outside Dockerfiles are tracked too: the GKE manifests (`kubernetes` manager) and, through regex `customManagers`, image literals in Terraform resources (`cloud-sql-proxy`), the curl test image of `gke-base-sample` and the KICS image of `check-cyber.yml`.

> [!IMPORTANT]
> Two repository settings are prerequisites: the [Renovate GitHub App](https://github.com/apps/renovate) must be installed on the repository, and **Issues must be enabled**, since the Dependency Dashboard (where major updates are approved) is an issue.

Each Terraform root commits its `.terraform.lock.hcl`, with provider hashes for `linux_amd64`, `darwin_arm64` and `darwin_amd64`; CI and the `terraform_validate` hook run `terraform init -lockfile=readonly`, so a provider changes only through a reviewed lock-file diff. Renovate updates these lock files for in-range provider releases (`rangeStrategy: update-lockfile`, after the 7-day cooling-off) and refreshes them weekly (`lockFileMaintenance`, never automerged: Terraform applies no release-age cooldown to that refresh).

Renovate cannot regenerate documentation, so `TFDOCS.md` carries no module version and no locked provider version (`.terraform-docs.yml`): a version bump does not fail `check-quality`. A changed provider `~>` constraint still shows there and needs a `pre-commit run --all-files`.

> [!WARNING]
> Renovate reads a `~> 0.x` provider constraint as `0.x.*` only (npm caret range), so lock file maintenance downgrades a locked provider to the series written in the constraint. Keep that constraint on the locked minor (e.g. `~> 0.14` for `0.14.2`).

---

## 📜 License

This project is intended for educational and demonstration purposes.
