**prometheus-slo-alerting-stack**

```markdown
# SLO-Based Alerting Matrix (Prometheus & Grafana)

## Overview
This repository demonstrates a modern Site Reliability Engineering (SRE) observability stack deployed on Kubernetes. It shifts the monitoring paradigm away from static, symptom-based alerts (e.g., "CPU > 90%") to user-centric Service Level Objectives (SLOs) and Error Budgets.

By tracking RED metrics (Rate, Errors, Duration) and utilizing multi-window burn rate alerting, this stack ensures on-call engineers are only paged when a system degradation genuinely threatens the monthly error budget, significantly reducing alert fatigue.

## Architecture & SRE Controls
* **Automated Stack Deployment:** Utilizes the Terraform Helm provider to programmatically deploy the `kube-prometheus-stack` (Prometheus, Grafana, Alertmanager) into the EKS cluster.
* **Error Budget Math:** Implements a 99.9% availability SLO, which permits exactly 43.2 minutes of downtime per 30-day window.
* **Multi-Window Burn Rate Alerts:** Configured PromQL rules that evaluate error rates over 5-minute and 1-hour windows simultaneously. The `SLOBurnRateCritical` alert only triggers if the current error rate would exhaust the entire 30-day budget in under 2 days.
* **Toil Reduction:** Eliminates noisy, false-positive alerts by routing low-burn-rate anomalies to ticket queues instead of paging on-call responders.

## Usage Instructions
```bash
# 1. Deploy the Prometheus/Grafana stack via Helm and Terraform
terraform init
terraform apply -auto-approve

# 2. Apply the custom SLO PrometheusRule definitions
kubectl apply -f slo-alerts.yaml

# 3. Verify the alerting rules are registered in Prometheus
kubectl get prometheusrule -n monitoring
