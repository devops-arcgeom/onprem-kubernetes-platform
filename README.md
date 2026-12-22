<div align="right">
  🌍 <b>English</b> &nbsp;|&nbsp; <a href="README.ru.md"><b>Русский</b></a>
</div>

<div align="left">
  ⬅️ Back to <a href="https://github.com/devops-arcgeom/devops-portfolio#track-b"><b>DevOps Portfolio</b></a> &nbsp;·&nbsp; <b>Topic:</b> on-prem &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/ansible-k8s-automation"><b>ansible-k8s-automation</b></a>
</div>

<div align="center">

# On-Premises Kubernetes Platform

### Role-Isolated Nodes. Self-Hosted Vault. Lean Observability.

**Sovereign bare-metal Kubernetes architecture with tiered quotas, Vault secrets, and telemetry in &lt; 750 MiB RAM.**

<br />

[![Observability](https://img.shields.io/badge/MONITORING%20RAM-~75%25%20LESS-621773?style=for-the-badge&logo=grafana&logoColor=white)](#overview)
[![Footprint](https://img.shields.io/badge/TOTAL%20FOOTPRINT-%3C%20750%20MIB-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](#overview)
[![Protection](https://img.shields.io/badge/PROD%20PRIORITY-100%25%20GUARDED-10B981?style=for-the-badge)](#security)
[![Vault ESO](https://img.shields.io/badge/SECRETS-VAULT%20%2B%20ESO%20V1-000000?style=for-the-badge&logo=vault&logoColor=white)](#features)

<p>
  <a href="#overview">💎 <b>Overview</b></a> &nbsp;·&nbsp;
  <a href="#features">✨ <b>Features</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works">⚡ <b>How It Works</b></a> &nbsp;·&nbsp;
  <a href="#security">🛡️ <b>Security</b></a> &nbsp;·&nbsp;
  <a href="#deploy">🚀 <b>Quick Start</b></a> &nbsp;·&nbsp;
  <a href="#files">📚 <b>Files</b></a> &nbsp;·&nbsp;
  <a href="#faq">❓ <b>FAQ</b></a>
</p>

<p>
  <a href="#deploy"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20QUICK%20START-0066FF?style=for-the-badge" alt="Quick Start" /></a>
  <a href="topology/namespace-isolation.yaml"><img src="https://img.shields.io/badge/ISOLATION%20MANIFESTS-181717?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Isolation Manifests" /></a>
  <a href="https://github.com/devops-arcgeom/devops-portfolio#projects"><img src="https://img.shields.io/badge/%E2%AC%85%20ALL%20REPOS-10B981?style=for-the-badge" alt="All Repos" /></a>
</p>

</div>

---

<a id="overview"></a>
## 💎 Overview &amp; Measured Impact

Defines the **bare-metal Kubernetes runtime layer** built on clusters provisioned by **[ansible-k8s-automation →](https://github.com/devops-arcgeom/ansible-k8s-automation)**. Replaces heavy cloud stacks with lean, sovereign self-hosted services and strict node isolation.

| Challenge | Before | **After (Measured Impact)** |
| :--- | :--- | :--- |
| **Heavy Telemetry** | ELK + Prometheus use 3–4 GiB RAM | **~75% less RAM** — full metrics &amp; logs in **&lt; 750 MiB** |
| **Noisy Neighbors** | Dev spikes starve production pods | **100% prod protection** via 3-tier PriorityClass + PDB |
| **Static Secrets** | Plaintext secrets committed in Git | **Hourly Vault sync** via External Secrets Operator v1 |
| **Disk Exhaustion** | Unbounded logs fill node storage | **14-day retention** with explicit 20 GiB / 10 GiB PVC caps |

> 🏢 Topic: **on-prem** — zero AWS dependencies.

---

<a id="features"></a>
## ✨ Key Features

<table>
<tr>
<td valign="top" width="50%">

### 🧱 Multi-Environment Isolation
* **3-tier PriorityClass** (prod 100000 / stage 50000 / dev 10000) protects live traffic
* **ResourceQuota &amp; LimitRange** enforce sane defaults and strict ceilings
* **Dedicated ingress nodes** isolate L7 routing from application workloads

</td>
<td valign="top" width="50%">

### 📊 Vault &amp; Lean Telemetry
* **Self-hosted Vault AppRole** syncs registry and runtime secrets via ESO v1
* **VictoriaMetrics + VictoriaLogs** deliver PromQL and LogsQL in &lt; 750 MiB RAM
* **Fluent Bit DaemonSet** ships gzip-compressed container logs from all nodes

</td>
</tr>
</table>

---

<a id="how-it-works"></a>
## ⚡ How It Works

1. **Provision tainted node pools** via Ansible &amp; Kubespray.
2. **Apply priority, quota &amp; PDB guards** across prod, stage, and dev namespaces.
3. **Wire self-hosted Vault to ESO v1** so runtime and registry secrets sync hourly.
4. **Launch compact observability** pinned strictly to dedicated monitoring nodes.

```mermaid
flowchart LR
    ING["Ingress Nodes\n(prod · stage · dev)"] --> WRK["Worker Nodes\nPriorityClass · Quota · PDB"]
    WRK -->|metrics & gzip logs| MON["Monitoring Nodes\nVictoriaMetrics · VictoriaLogs\n(< 750 MiB RAM)"]
    VAULT["Self-Hosted Vault\n(AppRole → ESO v1)"] -.->|secret sync| WRK
```

---

<a id="security"></a>
## 🛡️ Security &amp; Reliability

<table>
<tr>
<td valign="top" width="50%">

### 🔐 Short-Lived AppRole Sync
Zero plaintext secrets in Git — Kubernetes secrets refresh automatically from Vault.

</td>
<td valign="top" width="50%">

### 🛡️ Guaranteed Prod Capacity
Under pressure, Kubernetes evicts dev first, then stage, shielding production.

</td>
</tr>
<tr>
<td valign="top" width="50%">

### 🧱 Role-Taint Separation
NoSchedule taints keep log ingestion and ingress isolated from business apps.

</td>
<td valign="top" width="50%">

### 📉 Bounded 14d Storage
Explicit retention and PVC limits keep bare-metal disks safe and predictable.

</td>
</tr>
</table>

---

<a id="deploy"></a>
## 🚀 Quick Start

| Step | Component | Target |
| :-: | :--- | :--- |
| **1** | topology/namespace-isolation.yaml | PriorityClass, Quota, Limits &amp; PDB |
| **2** | security/vault-eso-store.yaml | Vault ClusterSecretStore &amp; ExternalSecrets |
| **3** | networking/ingress-gateway.yaml | Dedicated environment ingress services |
| **4** | observability/* | VictoriaMetrics, VictoriaLogs &amp; Fluent Bit |

<details>
<summary>📋 <b>View Deployment Commands</b></summary>

```console
kubectl apply -f topology/namespace-isolation.yaml
kubectl apply -f security/vault-eso-store.yaml
kubectl apply -f networking/ingress-gateway.yaml
helm repo add vm https://victoriametrics.github.io/helm-charts/
helm upgrade --install monitoring vm/victoria-metrics-k8s-stack \
  --namespace monitoring --create-namespace \
  -f observability/victoria-metrics-values.yaml --wait
helm upgrade --install victoria-logs vm/victoria-logs-single \
  --namespace monitoring \
  -f observability/victoria-logs-values.yaml --wait
kubectl apply -f observability/fluent-bit.yaml
kubectl apply -f observability/vmscrapes.yaml
```

</details>

---

<a id="files"></a>
## 🏗️ Tech Stack &amp; Key Files

<div align="center">
  <img src="https://skillicons.dev/icons?i=kubernetes,grafana,linux" alt="Kubernetes, Grafana, Linux" />
</div>

<br />

| File | Purpose |
| :--- | :--- |
| **[topology/namespace-isolation.yaml](topology/namespace-isolation.yaml)** | 3-tier PriorityClass, Quota, LimitRange &amp; PDB |
| **[security/vault-eso-store.yaml](security/vault-eso-store.yaml)** | Vault AppRole ClusterSecretStore &amp; ExternalSecrets |
| **[networking/ingress-gateway.yaml](networking/ingress-gateway.yaml)** | Environment ingress services &amp; routing |
| **[observability/victoria-metrics-values.yaml](observability/victoria-metrics-values.yaml)** | Lean VictoriaMetrics &amp; Grafana values |
| **[observability/victoria-logs-values.yaml](observability/victoria-logs-values.yaml)** | VictoriaLogs values (14d retention) |
| **[observability/fluent-bit.yaml](observability/fluent-bit.yaml)** | Compressed CRI log shipping DaemonSet |

<details>
<summary>📂 <b>View Directory Tree</b></summary>

```text
onprem-kubernetes-platform/
├── topology/       # namespace-isolation.yaml
├── networking/     # ingress-gateway.yaml
├── security/       # vault-eso-store.yaml
├── observability/  # victoria-metrics, victoria-logs, fluent-bit, vmscrapes
├── .gitignore
├── LICENSE
├── README.md
└── README.ru.md
```

</details>

---

<a id="faq"></a>
## ❓ Quick FAQ

<details>
<summary><b>Why VictoriaMetrics + VictoriaLogs instead of ELK?</b></summary>

Delivers fast PromQL and LogsQL telemetry in roughly 600–750 MiB RAM total — saving ~75% memory for real workloads.

</details>

<details>
<summary><b>Can this cluster stay private with zero open ports?</b></summary>

Yes — pair it with **[cloudflare-zero-trust-edge](https://github.com/devops-arcgeom/cloudflare-zero-trust-edge)** over outbound-only tunnels.

</details>

---

<div align="center">

<p>
  <a href="https://github.com/devops-arcgeom/devops-portfolio#track-b">🏠 <b>Back to Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/ansible-k8s-automation"><b>ansible-k8s-automation</b></a> &nbsp;·&nbsp;
  <a href="#deploy">quick start</a> &nbsp;·&nbsp;
  <a href="#security">security</a> &nbsp;·&nbsp;
  <a href="#faq">faq</a>
</p>

<p><b>Part of the <a href="https://github.com/devops-arcgeom/devops-portfolio">DevOps Portfolio</a> — Topic: on-prem.</b></p>

<p><sub>#OnPremises &nbsp;·&nbsp; #Kubernetes &nbsp;·&nbsp; #VictoriaMetrics &nbsp;·&nbsp; #VictoriaLogs &nbsp;·&nbsp; #Vault</sub></p>

</div>
