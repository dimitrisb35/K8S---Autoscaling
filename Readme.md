 # Kubernetes Autoscaling Guide

## Overview

Kubernetes provides three distinct autoscaling mechanisms that work together to optimize resource utilization and application performance. This guide covers the configuration and use cases for each autoscaling layer.

---

## Autoscaling Layers

### 1. Horizontal Pod Autoscaler (HPA)

**Purpose**: Automatically scales the number of pod replicas based on observed metrics.

**Use Case**: 
- Handle varying application load
- Scale workloads based on CPU, memory, or custom metrics
- Maintain application responsiveness during traffic spikes

**How it works**:
- Monitors pod metrics (CPU, memory, custom metrics)
- Adjusts the number of replicas in a Deployment, ReplicaSet, or StatefulSet
- Scales horizontally by adding or removing pods

**Example Configuration**:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

**Apply HPA**:

```bash
kubectl apply -f hpa.yaml
```

**Monitor HPA status**:

```bash
kubectl get hpa
kubectl describe hpa my-app-hpa
```

---

### 2. Vertical Pod Autoscaler (VPA)

**Purpose**: Automatically adjusts CPU and memory requests/limits for containers based on usage patterns.

**Use Case**:
- Right-size pod resources automatically
- Prevent over-provisioning or under-provisioning
- Optimize resource allocation without manual tuning

**How it works**:
- Analyzes historical resource usage
- Recommends or automatically updates resource requests/limits
- Can operate in recommendation mode or automatic mode

**Installation**:

```bash
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler
./hack/vpa-up.sh
```

**Example Configuration**:

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: my-app
  updatePolicy:
    updateMode: "Auto"  # Options: "Off", "Initial", "Recreate", "Auto"
  resourcePolicy:
    containerPolicies:
    - containerName: "*"
      minAllowed:
        cpu: 100m
        memory: 128Mi
      maxAllowed:
        cpu: 2
        memory: 2Gi
```

**Apply VPA**:

```bash
kubectl apply -f vpa.yaml
```

**View VPA recommendations**:

```bash
kubectl describe vpa my-app-vpa
```

---

### 3. Cluster Autoscaler

**Purpose**: Automatically adjusts the number of nodes in a cluster based on pod resource requirements.

**Use Case**:
- Scale cluster capacity up when pods cannot be scheduled
- Scale cluster capacity down when nodes are underutilized
- Optimize infrastructure costs

**How it works**:
- Monitors unschedulable pods
- Adds nodes when resources are insufficient
- Removes nodes when they are underutilized for a sustained period

---

## Enabling Cluster Autoscaler on Azure AKS

There are three methods to enable Cluster Autoscaler on Azure Kubernetes Service:

### Method 1: Azure Portal UI

1. Navigate to your AKS cluster in the Azure Portal
2. Go to **Settings** → **Node pools**
3. Select the node pool you want to autoscale
4. Click **Scale**
5. Enable **Autoscale**
6. Set minimum and maximum node counts
7. Click **Save**

### Method 2: Azure CLI

**Enable autoscaler on existing cluster**:

```bash
az aks update \
  --resource-group <resource-group-name> \
  --name <cluster-name> \
  --enable-cluster-autoscaler \
  --min-count 1 \
  --max-count 10
```

**Update autoscaler settings**:

```bash
az aks update \
  --resource-group <resource-group-name> \
  --name <cluster-name> \
  --update-cluster-autoscaler \
  --min-count 2 \
  --max-count 15
```

**Disable autoscaler**:

```bash
az aks update \
  --resource-group <resource-group-name> \
  --name <cluster-name> \
  --disable-cluster-autoscaler
```

### Method 3: Kubernetes Configuration

**Install Cluster Autoscaler via Helm**:

```bash
helm repo add autoscaler https://kubernetes.github.io/autoscaler
helm install cluster-autoscaler autoscaler/cluster-autoscaler \
  --namespace kube-system \
  --set autoDiscovery.clusterName=<cluster-name> \
  --set cloudProvider=azure
```

**Manual deployment with YAML**:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cluster-autoscaler
  namespace: kube-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cluster-autoscaler
  template:
    metadata:
      labels:
        app: cluster-autoscaler
    spec:
      serviceAccountName: cluster-autoscaler
      containers:
      - image: k8s.gcr.io/autoscaling/cluster-autoscaler:v1.27.0
        name: cluster-autoscaler
        command:
        - ./cluster-autoscaler
        - --v=4
        - --cloud-provider=azure
        - --skip-nodes-with-local-storage=false
        - --skip-nodes-with-system-pods=false
        - --nodes=1:10:nodepool1
```

---

## Autoscaling Strategy Comparison

| Feature | HPA | VPA | Cluster Autoscaler |
|---------|-----|-----|--------------------|
| **Scope** | Pod replicas | Pod resources | Cluster nodes |
| **Scales** | Horizontally | Vertically | Infrastructure |
| **Trigger** | Metrics-based | Usage patterns | Pod scheduling |
| **Speed** | Fast (seconds) | Slow (minutes) | Slow (minutes) |
| **Use with** | Stateless apps | Resource optimization | Any workload |

---

## Best Practices

### Combining Autoscalers

1. **HPA + Cluster Autoscaler**: Common combination for handling variable load
   - HPA scales pods first
   - Cluster Autoscaler adds nodes when pods can't be scheduled

2. **Avoid HPA + VPA on same metric**: Don't use both on CPU/memory simultaneously
   - VPA changes resource requests
   - HPA uses resource requests for calculations
   - This creates conflicts and unpredictable behavior

3. **VPA + Cluster Autoscaler**: Use together for resource optimization
   - VPA right-sizes pods
   - Cluster Autoscaler adjusts node count accordingly

### Configuration Tips

- Set appropriate min/max values to prevent over-scaling
- Use resource requests and limits on all pods
- Monitor autoscaler events: `kubectl get events -n kube-system`
- Test autoscaling behavior under load before production deployment
- Consider cost implications of automatic node scaling

---

<img width="503" height="166" alt="image" src="https://github.com/user-attachments/assets/c1531095-50bb-4a07-a9d8-bc08d25685da" />

---
<img width="566" height="53" alt="image" src="https://github.com/user-attachments/assets/0404a232-59ac-4764-80bb-fc7e56fda730" />



