# Materials Intelligence — Frankfurt plant board

This repository is the **Grafana operations board** for three public materials-engineering apps. It is not the AI itself. Prometheus checks whether each website is up, how fast it answers, and how the Frankfurt computer is doing. Grafana is the wall display.

**Live board (no login as Viewer):**  
[https://shyam-gupta-chiliveri.github.io/materials-intelligence/grafana/](https://shyam-gupta-chiliveri.github.io/materials-intelligence/grafana/)

Kubernetes monitoring (node and workloads from the same plant): [https://shyam-gupta-chiliveri.github.io/materials-intelligence/k8s/](https://shyam-gupta-chiliveri.github.io/materials-intelligence/k8s/)

Hosted on Oracle Cloud Always Free (Ampere ARM, Frankfurt) with k3s, Prometheus, and Grafana. Cost: **€0**.

## Built for these apps

This Grafana was built to watch the three tools below. Green on the board means a visitor can open that application.

| Tool | What it is | Live app |
|---|---|---|
| **01 · Case desk (Agentic AI)** | Case desk for a failed steel part | [https://huggingface.co/spaces/Shyam-sunder-Chiliveri/materials-intelligence](https://huggingface.co/spaces/Shyam-sunder-Chiliveri/materials-intelligence) |
| **02 · Microscope (SEM classifier)** | SEM photo: ductile dimples vs brittle cleavage | [https://huggingface.co/spaces/Shyam-sunder-Chiliveri/sem-classifier](https://huggingface.co/spaces/Shyam-sunder-Chiliveri/sem-classifier) |
| **03 · Standards desk (RAG)** | ISO/DIN and lab-procedure questions | [https://shyam-gupta-chiliveri.github.io/materials-intelligence/rag/](https://shyam-gupta-chiliveri.github.io/materials-intelligence/rag/) |

Project page: [https://shyam-gupta-chiliveri.github.io/materials-intelligence/](https://shyam-gupta-chiliveri.github.io/materials-intelligence/)

Those apps live in separate GitHub repositories. This repo only holds the plant board and the Kubernetes / Terraform around it.

- **Case desk (Agentic AI):** [Agentic-AI__Materials-Intelligence-MI-](https://github.com/Shyam-Gupta-Chiliveri/Agentic-AI__Materials-Intelligence-MI-)
- **Microscope (SEM classifier) and Standards desk (RAG):** [AI-based-material-analysis-system-with-multimodal-learning](https://github.com/Shyam-Gupta-Chiliveri/AI-based-material-analysis-system-with-multimodal-learning)

## What the board shows

- IN SERVICE / OFFLINE for each public app
- Answer time (how long each website takes to reply)
- Share of apps open to visitors
- HTTPS certificate days left
- Disk reserve and computer uptime
- Processor load and free RAM on the 24 GB Frankfurt machine

Prometheus probes each HTTPS address every 15 seconds. The numbers are availability and machine health — not test scores for the models.

## Layout

```
k8s/
  namespaces.yaml
  apps.yaml              three Streamlit deployments (NodePorts)
  monitoring.yaml        Prometheus, node-exporter, blackbox
  grafana.yaml           Grafana + provisioned dashboard
  dashboards/platform.json
terraform/               Oracle Cloud VM and network (do not apply over the live VM)
scripts/bootstrap.sh     install k3s, import image, apply manifests
```

## Recreate from zero

1. Fill `terraform/terraform.tfvars` from the example (OCI tenancy, key, subnet).
2. `cd terraform && terraform init && terraform apply`
3. SSH to the VM and run `scripts/bootstrap.sh`

Do **not** `terraform apply` against the existing Always Free instance unless you intend to replace it. The live demo was bootstrapped with `scripts/bootstrap.sh` on the VM that already hosted the apps.
