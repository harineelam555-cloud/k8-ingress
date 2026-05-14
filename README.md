# Version 1: NGINX Ingress Controller (Old API Style)

## API Evolution

| Kubernetes Version | API Group | Status |
|-------------------|-----------|---------|
| < 1.14 | `extensions/v1beta1` | Removed in Kubernetes 1.22 |
| 1.14 - 1.18 | `networking.k8s.io/v1beta1` | Removed in Kubernetes 1.22 |
| 1.19+ | `networking.k8s.io/v1` | Current Stable API |

> This folder demonstrates the older `v1beta1` Ingress style for learning and understanding API evolution in Kubernetes.

---

# How It Works

1. Install the NGINX Ingress Controller inside the Kubernetes cluster.
2. The controller runs as pods and continuously watches Ingress resources.
3. Based on the Ingress rules, it dynamically configures NGINX routing.
4. Incoming traffic is routed to the correct application service.

---

# Traffic Flow

```text
Internet
   ↓
LoadBalancer Service
   ↓
NGINX Ingress Controller Pod
   ↓
Application Service
   ↓
Application Pod
```

---

# Install NGINX Ingress Controller

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.0/deploy/static/provider/aws/deploy.yaml
```

---

# Apply Application Manifests

## Deploy App1

```bash
kubectl apply -f app1/manifest.yaml
```

## Deploy App2

```bash
kubectl apply -f app2/manifest.yaml
```

---

# Key Differences Between Old v1beta1 and New v1 API

| Feature | Old API (`v1beta1`) | New API (`v1`) |
|----------|--------------------|----------------|
| `pathType` | Not required | Mandatory |
| Backend Service Format | `serviceName` + `servicePort` | Nested `service.name` + `service.port.number` |
| Ingress Class | Annotation based (`kubernetes.io/ingress.class`) | Uses `spec.ingressClassName` |
| API Stability | Deprecated | Stable |

---

# Example Old API Backend Format

```yaml
backend:
  serviceName: app1
  servicePort: 80
```

---

# Example New API Backend Format

```yaml
backend:
  service:
    name: app1
    port:
      number: 80
```

---

# Learning Objective

This example helps in understanding:

- Kubernetes Ingress fundamentals
- NGINX Ingress Controller architecture
- API evolution in Kubernetes
- Differences between deprecated and stable APIs
- Real-world traffic routing inside Kubernetes

---

# Useful Commands

## Check Ingress Resources

```bash
kubectl get ingress
```

## Check Ingress Controller Pods

```bash
kubectl get pods -n ingress-nginx
```

## Describe Ingress

```bash
kubectl describe ingress
```

---

# Author

Hari Neelam
