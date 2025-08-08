
# 🚀 Kubernetes Helm Chart Deployment Guide

This guide explains how to use **Helm** to package, install, and manage Kubernetes applications using Helm charts.

---

## 📌 What is Helm?

Helm is the **package manager for Kubernetes**. It helps you define, install, upgrade, and manage complex Kubernetes applications using packaged configurations called **charts**.

---

## 📦 Helm Chart Structure

When you create a Helm chart, it will look like this:

```
mychart/
├── Chart.yaml          # Metadata about the chart
├── values.yaml         # Default config values
└── templates/          # Kubernetes manifest templates
    ├── deployment.yaml
    ├── service.yaml
    └── _helpers.tpl
```

---

## 🛠️ Helm Installation

```bash
curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash
helm version
```

---

## 🧪 Step-by-Step Deployment with Helm

### ✅ Step 1: Create a Helm Chart

```bash
helm create mychart
cd mychart
```

### ✅ Step 2: Edit `values.yaml`

```yaml
replicaCount: 2

image:
  repository: nginx
  tag: latest
  pullPolicy: IfNotPresent

service:
  type: NodePort
  port: 80
```

### ✅ Step 3: Install the Chart

```bash
helm install mynginx ./mychart
```

### ✅ Step 4: Check Resources

```bash
kubectl get all
```

### ✅ Step 5: Upgrade the Chart

Change `replicaCount: 3` in `values.yaml`

```bash
helm upgrade mynginx ./mychart
```

### ✅ Step 6: Uninstall the Chart

```bash
helm uninstall mynginx
```

---

## 📚 Common Helm Commands

| Command | Description |
|--------|-------------|
| `helm create <chart>` | Create new chart |
| `helm install <release> <chart>` | Install chart |
| `helm upgrade <release> <chart>` | Upgrade chart |
| `helm uninstall <release>` | Uninstall chart |
| `helm list` | List releases |
| `helm repo add <name> <url>` | Add chart repo |
| `helm repo update` | Update chart repos |
| `helm search repo <name>` | Search charts |
| `helm show values <chart>` | View default values |
| `helm template <chart>` | Render templates |
| `helm lint <chart>` | Lint your chart |
| `helm pull <chart>` | Download chart |

---

## 🌐 Use External Charts (Example)

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm install mynginx bitnami/nginx
```

---

## 🔄 Reuse with Custom Config

Override values from custom YAML:

```bash
helm install mynginx ./mychart -f my-values.yaml
```

Or inline:

```bash
helm install mynginx ./mychart --set replicaCount=5
```

---

## 📁 Chart Files Description

| File | Purpose |
|------|---------|
| `Chart.yaml` | Chart metadata (name, version, etc.) |
| `values.yaml` | Default values used in templates |
| `templates/deployment.yaml` | Deployment resource |
| `templates/service.yaml` | Service resource |
| `_helpers.tpl` | Template functions (optional) |

---

## 📌 Example Deployment Output

```bash
kubectl get all

NAME                             READY   STATUS    RESTARTS   AGE
pod/mynginx-xxxxx-yyyyy          1/1     Running   0          1m

NAME                 TYPE       CLUSTER-IP      PORT(S)        AGE
service/mynginx      NodePort   10.96.x.x       80:30001/TCP   1m

NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/mynginx     1/1     1            1           1m
```

---

## ✅ Real-World Example: WordPress Chart

```bash
helm install mywp bitnami/wordpress
```

---

## 📌 Tips

- Use `helm template` to see generated YAML
- Use `--dry-run` before applying changes
- Use `helm lint` to catch errors
- Store your charts in Git for CI/CD

---

## 📎 References

- [Helm Official Site](https://helm.sh/)
- [ArtifactHub (Helm Chart Repository)](https://artifacthub.io/)
- [Kubernetes Official Docs](https://kubernetes.io/)

---

## ✨ Author

Suraj Molke – DevOps & AWS Enthusiast  
📧 [your-email@example.com]
