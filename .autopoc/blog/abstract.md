# Blog Abstract: terraform-review-agent on OpenShift

## Thesis
Deploying a LangGraph multi-agent Terraform PR reviewer on OpenShift proves that agentic AI workloads, including those bundling external tool binaries, can run seamlessly as containerized jobs on Red Hat OpenShift AI.

## Target Audience
Platform engineers, DevOps practitioners, and ML engineers interested in deploying multi-agent AI systems on Kubernetes.

## Blog Type
Red Hat Developer Blog

## Key Points
1. A multi-agent LangGraph system with 5 scanner binaries can be containerized with UBI images and deployed on OpenShift
2. Job-based deployment model is the right pattern for CLI-oriented AI agent workloads
3. The containerization challenges (Python version constraints, binary bundling) have straightforward solutions

## Products/Projects
- Red Hat OpenShift AI
- Open Data Hub
- LangGraph (multi-agent orchestration)
- Terraform ecosystem scanners (tfsec, tflint, infracost, checkov)

## CTA
Try deploying your own agentic AI tools on OpenShift using the patterns demonstrated in this PoC.

## Proposed Section Outline
1. What is terraform-review-agent?
2. Why multi-agent AI tools matter for platform teams
3. Containerizing for OpenShift with UBI images
4. Deploying as Kubernetes Jobs
5. PoC test results
6. What we learned
7. Try it yourself
