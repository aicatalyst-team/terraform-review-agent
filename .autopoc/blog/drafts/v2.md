## Deploying a Multi-Agent Terraform Reviewer on OpenShift

Five binary scanners, a Python multi-agent framework, and three Large Language Model providers, all running inside a single container on OpenShift. That's what we set out to prove when we deployed infiniumtek's terraform-review-agent as a Proof of Concept on [Red Hat OpenShift AI](https://www.redhat.com/en/technologies/cloud-computing/openshift/openshift-ai).

## What is terraform-review-agent?

The [terraform-review-agent](https://github.com/infiniumtek/terraform-review-agent) is a LangGraph-powered system that reviews Terraform pull requests using three parallel specialist agents:

- A **Security Agent** running tfsec and checkov to catch misconfigurations and insecure defaults
- A **Cost Agent** using infracost to estimate monthly cost deltas from PR changes
- A **Style Agent** running tflint and terraform fmt to flag lint findings and formatting drift

Each scanner owns detection and severity. The LLM only rewords findings into concise, actionable sentences, keeping the finding set deterministic across runs. Results are merged, de-duplicated, severity-ranked, and posted as a single sticky comment on the PR.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#EE0000', 'primaryTextColor': '#fff', 'primaryBorderColor': '#A30000', 'lineColor': '#6A6E73', 'secondaryColor': '#F0F0F0', 'tertiaryColor': '#0066CC'}}}%%
graph LR
    PR[GitHub PR] --> Start[Start Node]
    Start --> Sec[Security Agent<br/>tfsec + checkov]
    Start --> Cost[Cost Agent<br/>infracost]
    Start --> Style[Style Agent<br/>tflint + fmt]
    Sec --> Agg[Aggregator]
    Cost --> Agg
    Style --> Agg
    Agg --> Comment[Sticky PR Comment]
```
*Figure 1: The terraform-review-agent runs three specialist agents in parallel via LangGraph, merges their findings, and posts a single severity-ranked comment.*

## Why this matters for platform teams

Infrastructure teams adopting AI-assisted workflows face a practical question: can these tools actually run on our platform? The terraform-review-agent bundles five binary scanners alongside a Python LangGraph application. It's the kind of heterogeneous dependency set that platform teams encounter daily.

Running this on [OpenShift AI](https://developers.redhat.com/products/red-hat-openshift-ai/overview) validates three things. Multi-agent orchestration frameworks work in containerized environments. External binary tools coexist with Python ML stacks in Universal Base Image (UBI) containers. And Job-based workloads are a viable deployment model for event-driven AI agents.

## Containerizing for OpenShift with UBI images

The original project ships a multi-stage Dockerfile built on python:3.13-slim and debian:bookworm-slim. For OpenShift, we adapted this to [Red Hat UBI9 images](https://catalog.redhat.com/software/base-images), which are freely redistributable, enterprise-supported, and designed for OpenShift's security model.

The first challenge: Python version compatibility. The project specifies a Python 3.13 requirement, but the UBI9 image provides Python 3.12. After checking the source code for 3.13-specific features (there were none), we relaxed the constraint during the build. Many projects pin to the latest Python version without using version-specific features. A quick grep for syntax features can determine whether relaxing the constraint is safe.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#EE0000', 'primaryTextColor': '#fff', 'primaryBorderColor': '#A30000', 'lineColor': '#6A6E73', 'secondaryColor': '#F0F0F0', 'tertiaryColor': '#0066CC'}}}%%
graph TD
    S1[Stage 1: ubi9/ubi-minimal] -->|Download & verify| BINS[terraform + tfsec +<br/>tflint + infracost]
    S2[Stage 2: ubi9/python-312] -->|pip install| APP[Python app +<br/>checkov + LangGraph]
    BINS -->|COPY --from| FINAL[Final Image]
    APP --> FINAL
    FINAL -->|USER 1001| OCP[OpenShift-Ready<br/>Container]
```
*Figure 2: Two-stage UBI build separates scanner binary downloads from Python dependency installation, producing a single OpenShift-compatible image.*

Key adaptations for OpenShift compatibility:

- Final USER set to 1001 (non-root) with group-0 permissions for arbitrary UID support
- Scanner binaries placed in /usr/local/bin/ with appropriate group permissions
- No privileged ports required (the tool is a command-line interface, not a server)

The full build installs over 100 Python packages including LangGraph, LangChain, Pydantic v2, and checkov with its transitive dependency tree.

## Deploying as Kubernetes Jobs

Since terraform-review-agent is a command-line interface (CLI) tool that runs to completion rather than a long-running server, we deployed it as Kubernetes Jobs instead of Deployments. This matches how the tool works in practice: a PR event triggers a review, the agent runs, posts results, and exits.

We created three Job manifests targeting different validation scenarios, all pulling from the same container image at quay.io/aicatalyst/terraform-review-agent:latest.

One lesson from the deployment: the target namespace needed an image pull secret linked to the default ServiceAccount. Without it, pods failed with ErrImagePull. This is a common gotcha when deploying to namespaces that don't share the build namespace's registry credentials.

## PoC test results

All three test scenarios passed on the first run after resolving the pull secret:

| Scenario | Result | What it validated |
|---|---|---|
| Smoke test | PASS | All 5 scanner binaries resolve on PATH and execute: terraform v1.15.3, tfsec, tflint v0.62.1, infracost v0.10.44, checkov 3.2.529. Python agent module imports correctly. |
| Help output | PASS | Entrypoint shows --repository and --pr-number arguments |
| Dry run | PASS | Agent exits with a clear error when no repository is provided |

The smoke test carries the most weight. It verifies that all five binary tools downloaded during the scanner stage are the correct architecture, executable, and producing valid version output. This catches wrong-arch binaries, truncated downloads, and PATH issues that would otherwise surface only at review time.

## What we learned

Python version constraints are frequently overstated. This project declared a hard dependency on Python 3.13 but ran without issues on 3.12. Before investing time in custom base images or version workarounds, check whether the project actually uses version-specific features.

The two-stage UBI build pattern proved effective for heterogeneous dependencies. Using ubi-minimal for binary downloads and ubi9/python-312 for the application runtime keeps the build stages clean and the final image OpenShift-compatible. This pattern works for any project combining CLI tools with Python or Node.js applications.

Testing Job-based deployments requires a different strategy than testing Deployments with HTTP health checks. We verified behavior through Job completion status and log content parsing, which is the right approach for AI agents triggered by webhooks, message queues, or cron schedules.

## Try it yourself

The PoC artifacts are available in the [aicatalyst-team fork](https://github.com/aicatalyst-team/terraform-review-agent):

- [UBI Dockerfile](https://github.com/aicatalyst-team/terraform-review-agent/blob/main/Dockerfile.ubi)
- [Kubernetes manifests](https://github.com/aicatalyst-team/terraform-review-agent/tree/main/kubernetes)
- [Full PoC report](https://github.com/aicatalyst-team/terraform-review-agent/blob/autopoc-artifacts/poc-report.md)

To reproduce the deployment on your cluster, start by building the image with an OpenShift binary build, then apply the Job manifests to a dedicated namespace. The [Red Hat OpenShift AI documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/) covers cluster setup and workload deployment in detail.

For a complete end-to-end run reviewing a real Terraform PR, configure a GitHub token, repository coordinates, PR number, and your preferred LLM API key as Kubernetes secrets in the deployment namespace.

If you're exploring agentic AI workloads on OpenShift, the patterns demonstrated here (UBI multi-stage builds, Job-based deployment, binary tool bundling) apply broadly to any CLI-oriented agent system. Check out the [Red Hat Developer hub](https://developers.redhat.com/) for more resources on deploying AI workloads on OpenShift.
