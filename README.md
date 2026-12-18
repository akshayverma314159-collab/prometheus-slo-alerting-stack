# SLO-Based Alerting Stack (Prometheus & Grafana)

This repository demonstrates a Site Reliability Engineering (SRE) observability stack deployed on Kubernetes via Terraform and Helm. By tracking RED metrics (Rate, Errors, Duration) and using multi-window burn-rate alerting, it focuses paging on real SLO risk rather than static CPU thresholds.

## Repository structure

    .
    ├── .gitignore
    ├── main.tf
    ├── slo-alerts.yaml
    └── README.md

## Architecture & SRE controls

* **Automated stack deployment:** Uses the Terraform Helm provider (`main.tf`) to deploy `kube-prometheus-stack` (Prometheus, Grafana, and Alertmanager).
* **Error budget math:** Implements a 99.9% availability SLO over a 30-day rolling window, allowing about 43.2 minutes of downtime per month.
* **Multi-window burn-rate alerts:** Defines PromQL `PrometheusRule` alerts (`slo-alerts.yaml`) evaluating error rates across short and long windows (including a 5-minute window) to catch fast and slow budget burn.
* **Alert-fatigue reduction:** Routes low-burn-rate anomalies to ticket queues while reserving pages for critical budget burn.

## Usage instructions

**1. Deploy the Prometheus/Grafana stack via Terraform and Helm:**

    terraform init
    terraform plan
    terraform apply

Append `-auto-approve` to `terraform apply` only after reviewing the plan.

**2. Apply the custom SLO `PrometheusRule` definitions:**

    kubectl apply -f slo-alerts.yaml

**3. Verify the alerting rules are registered:**

    kubectl get prometheusrule -n monitoring
