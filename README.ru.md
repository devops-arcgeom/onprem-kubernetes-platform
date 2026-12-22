<div align="right">
  🌍 <a href="README.md"><b>English</b></a> &nbsp;|&nbsp; <b>Русский</b>
</div>

<div align="left">
  ⬅️ Назад к <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#track-b"><b>DevOps-портфолио</b></a> &nbsp;·&nbsp; <b>Тег:</b> on-prem &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/ansible-k8s-automation/blob/main/README.ru.md"><b>ansible-k8s-automation</b></a>
</div>

<div align="center">

# On-Premises Kubernetes Platform

### Ролевая изоляция нод. Свой Vault. Лёгкий мониторинг.

**Независимая bare-metal архитектура Kubernetes с квотами, Vault-секретами и телеметрией в &lt; 750 МиБ RAM.**

<br />

[![Observability](https://img.shields.io/badge/МОНИТОРИНГ%20RAM-~75%25%20МЕНЬШЕ-621773?style=for-the-badge&logo=grafana&logoColor=white)](#overview)
[![Footprint](https://img.shields.io/badge/ОБЩИЙ%20ОБЪЁМ-%3C%20750%20МИБ-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](#overview)
[![Protection](https://img.shields.io/badge/ПРИОРИТЕТ%20PROD-100%25%20ЗАЩИТА-10B981?style=for-the-badge)](#security)
[![Vault ESO](https://img.shields.io/badge/СЕКРЕТЫ-VAULT%20%2B%20ESO%20V1-000000?style=for-the-badge&logo=vault&logoColor=white)](#features)

<p>
  <a href="#overview">💎 <b>Обзор</b></a> &nbsp;·&nbsp;
  <a href="#features">✨ <b>Возможности</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works">⚡ <b>Как работает</b></a> &nbsp;·&nbsp;
  <a href="#security">🛡️ <b>Безопасность</b></a> &nbsp;·&nbsp;
  <a href="#deploy">🚀 <b>Запуск</b></a> &nbsp;·&nbsp;
  <a href="#files">📚 <b>Файлы</b></a> &nbsp;·&nbsp;
  <a href="#faq">❓ <b>FAQ</b></a>
</p>

<p>
  <a href="#deploy"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20БЫСТРЫЙ%20СТАРТ-0066FF?style=for-the-badge" alt="Быстрый старт" /></a>
  <a href="topology/namespace-isolation.yaml"><img src="https://img.shields.io/badge/МАНИФЕСТЫ%20ИЗОЛЯЦИИ-181717?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Манифесты изоляции" /></a>
  <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#projects"><img src="https://img.shields.io/badge/%E2%AC%85%20ВСЕ%20РЕПО-10B981?style=for-the-badge" alt="Все репо" /></a>
</p>

</div>

---

<a id="overview"></a>
## 💎 Обзор и измеримый эффект

Определяет **runtime-архитектуру bare-metal Kubernetes**, разворачиваемую с помощью **[ansible-k8s-automation →](https://github.com/devops-arcgeom/ansible-k8s-automation/blob/main/README.ru.md)**. Заменяет тяжёлые облачные стеки лёгкими локальными сервисами со строгой изоляцией ролей.

| Задача | Было | **Стало (измеримый эффект)** |
| :--- | :--- | :--- |
| **Тяжёлая телеметрия** | ELK + Prometheus требуют 3–4 ГиБ RAM | **~75% меньше RAM** — метрики и логи в **&lt; 750 МиБ** |
| **Шумные соседи** | Всплески dev вытесняют prod | **100% защита prod** (3 уровня PriorityClass + PDB) |
| **Статичные секреты** | Открытые секреты в Git | **Ежечасная синхронизация Vault** через ESO v1 |
| **Переполнение диска** | Бесконечные логи забивают ноды | **Retention 14 дней** и лимиты PVC 20 ГиБ / 10 ГиБ |

> 🏢 Тег: **on-prem** — без зависимостей от AWS.

---

<a id="features"></a>
## ✨ Ключевые возможности

<table>
<tr>
<td valign="top" width="50%">

### 🧱 Изоляция окружений
* **3 уровня PriorityClass** (prod 100000 / stage 50000 / dev 10000) защищают трафик
* **ResourceQuota и LimitRange** задают безопасные дефолты и верхние границы
* **Выделенные ingress-ноды** отделяют L7-маршрутизацию от приложений

</td>
<td valign="top" width="50%">

### 📊 Vault и лёгкая телеметрия
* **Self-hosted Vault AppRole** синхронизирует секреты и registry через ESO v1
* **VictoriaMetrics и VictoriaLogs** дают PromQL и LogsQL в &lt; 750 МиБ RAM
* **Fluent Bit DaemonSet** отправляет gzip-сжатые логи со всех нод

</td>
</tr>
</table>

---

<a id="how-it-works"></a>
## ⚡ Как это работает

1. **Подготовьте пулы нод с taint** через Ansible и Kubespray.
2. **Примените приоритеты, квоты и PDB** для prod, stage и dev.
3. **Подключите Vault к ESO v1** для автоматической доставки секретов.
4. **Разверните лёгкий мониторинг** строго на выделенных monitoring-нодах.

```mermaid
flowchart LR
    ING["Ingress-ноды\n(prod · stage · dev)"] --> WRK["Worker-ноды\nPriorityClass · Quota · PDB"]
    WRK -->|метрики и gzip-логи| MON["Monitoring-ноды\nVictoriaMetrics · VictoriaLogs\n(< 750 МиБ RAM)"]
    VAULT["Свой Vault\n(AppRole → ESO v1)"] -.->|синхронизация| WRK
```

---

<a id="security"></a>
## 🛡️ Безопасность и надёжность

<table>
<tr>
<td valign="top" width="50%">

### 🔐 Короткоживущий AppRole
Ноль секретов в Git — объекты Secret обновляются автоматически из Vault.

</td>
<td valign="top" width="50%">

### 🛡️ Гарантия ресурсов prod
При нехватке памяти сначала вытесняется dev, затем stage — prod остаётся в строю.

</td>
</tr>
<tr>
<td valign="top" width="50%">

### 🧱 Разделение через taints
NoSchedule taints не дают сбору логов и ingress мешать бизнес-сервисам.

</td>
<td valign="top" width="50%">

### 📉 Ограниченное хранение 14d
Фиксированный retention и лимиты PVC защищают диски bare-metal нод.

</td>
</tr>
</table>

---

<a id="deploy"></a>
## 🚀 Быстрый старт

| Шаг | Компонент | Назначение |
| :-: | :--- | :--- |
| **1** | topology/namespace-isolation.yaml | PriorityClass, квоты, лимиты и PDB |
| **2** | security/vault-eso-store.yaml | Vault ClusterSecretStore и ExternalSecrets |
| **3** | networking/ingress-gateway.yaml | Выделенные ingress-сервисы окружений |
| **4** | observability/* | VictoriaMetrics, VictoriaLogs и Fluent Bit |

<details>
<summary>📋 <b>Показать команды развёртывания</b></summary>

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
## 🏗️ Стек и ключевые файлы

<div align="center">
  <img src="https://skillicons.dev/icons?i=kubernetes,grafana,linux" alt="Kubernetes, Grafana, Linux" />
</div>

<br />

| Файл | Назначение |
| :--- | :--- |
| **[topology/namespace-isolation.yaml](topology/namespace-isolation.yaml)** | 3 уровня PriorityClass, Quota, LimitRange и PDB |
| **[security/vault-eso-store.yaml](security/vault-eso-store.yaml)** | Vault AppRole ClusterSecretStore и ExternalSecrets |
| **[networking/ingress-gateway.yaml](networking/ingress-gateway.yaml)** | Ingress-сервисы и маршрутизация окружений |
| **[observability/victoria-metrics-values.yaml](observability/victoria-metrics-values.yaml)** | Лёгкие values VictoriaMetrics и Grafana |
| **[observability/victoria-logs-values.yaml](observability/victoria-logs-values.yaml)** | Values VictoriaLogs (retention 14d) |
| **[observability/fluent-bit.yaml](observability/fluent-bit.yaml)** | DaemonSet отправки сжатых CRI-логов |

<details>
<summary>📂 <b>Показать дерево файлов</b></summary>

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
## ❓ Частые вопросы

<details>
<summary><b>Почему VictoriaMetrics + VictoriaLogs вместо ELK?</b></summary>

Дают быстрый PromQL и LogsQL в суммарных 600–750 МиБ RAM — экономят ~75% памяти для полезных нагрузок.

</details>

<details>
<summary><b>Можно ли держать кластер полностью без открытых портов?</b></summary>

Да — подключите **[cloudflare-zero-trust-edge](https://github.com/devops-arcgeom/cloudflare-zero-trust-edge/blob/main/README.ru.md)** через исходящие туннели.

</details>

---

<div align="center">

<p>
  <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#track-b">🏠 <b>Назад к портфолио</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/ansible-k8s-automation/blob/main/README.ru.md"><b>ansible-k8s-automation</b></a> &nbsp;·&nbsp;
  <a href="#deploy">запуск</a> &nbsp;·&nbsp;
  <a href="#security">безопасность</a> &nbsp;·&nbsp;
  <a href="#faq">faq</a>
</p>

<p><b>Часть <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md">DevOps-портфолио</a> — Тег: on-prem.</b></p>

<p><sub>#OnPremises &nbsp;·&nbsp; #Kubernetes &nbsp;·&nbsp; #VictoriaMetrics &nbsp;·&nbsp; #VictoriaLogs &nbsp;·&nbsp; #Vault</sub></p>

</div>
