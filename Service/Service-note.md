# Kubernetes Service

## 🌍 Real-World Scenario

Imagine an e-commerce application running inside a Kubernetes cluster. To handle increasing customer traffic, the application is deployed with multiple Pods.

```
Pod 1
10.244.1.10

Pod 2
10.244.1.15

Pod 3
10.244.1.20
```

Everything appears to work correctly.

However, Pods are **ephemeral**, meaning they can be terminated and recreated at any time. Whenever a Pod is recreated, it receives a new IP address.

If another application or an external client communicates directly with a Pod's IP, that communication will fail once the Pod is replaced.

How can we provide a stable way to access the application without worrying about changing Pod IP addresses?

This is the problem solved by **Kubernetes Services**.

---

# ❓ Problem

Pods have their own IP addresses, but those IP addresses are **not permanent**.

Some common situations where Pod IPs change are:

- Pod crashes
- Deployment rollout
- Node failure
- Scaling operations

Because of this, applications should **not** rely on Pod IP addresses for communication.

---

# 💡 Solution

A **Kubernetes Service** provides a stable network endpoint that sits in front of one or more Pods.

Instead of sending traffic directly to Pod IPs, clients send requests to the Service.

The Service automatically forwards traffic to healthy Pods that match its label selector.

```
Client
   │
   ▼
Kubernetes Service
   │
   ▼
Pod A

Pod B

Pod C
```

This allows applications to continue working even when Pods are recreated.

---

# 📖 What is a Kubernetes Service?

A Kubernetes Service is an abstraction that provides a **stable endpoint** for accessing a group of Pods.

A Service identifies Pods using **labels and selectors** and forwards incoming requests to the appropriate Pods.

This removes the need for clients to know individual Pod IP addresses.

---

# 🏗 Types of Kubernetes Services

## 1. ClusterIP (Default)

ClusterIP exposes the application **only inside the Kubernetes cluster**.

It is commonly used for communication between internal services.

### Example

```
Frontend Pod
      │
      ▼
ClusterIP Service
      │
      ▼
Backend Pods
```

### Use Cases

- Backend APIs
- Databases
- Internal microservices

---

## 2. NodePort

NodePort exposes the application through a port on every Kubernetes node.

The application becomes accessible using:

```
<NodeIP>:<NodePort>
```

Example:

```
192.168.1.20:30080
```

The default NodePort range is:

```
30000 - 32767
```

### Use Cases

- Development environments
- Testing
- Small on-premises clusters

---

## 3. LoadBalancer

LoadBalancer is primarily used in cloud environments.

When a Service of type LoadBalancer is created, Kubernetes requests the cloud provider to provision an external load balancer.

```
Internet
     │
     ▼
Cloud Load Balancer
     │
     ▼
Kubernetes Service
     │
     ▼
Pods
```

The external load balancer distributes incoming traffic across healthy Pods.

### Use Cases

- Production web applications
- Public APIs
- Customer-facing services

---

# 🔄 How Service Ports Work

Suppose the container is listening on:

```
80
```

The Service exposes:

```
port: 8080
targetPort: 80
```

Traffic flow:

```
Client

↓

Service Port (8080)

↓

Target Port (80)

↓

Container
```

Example:

```yaml
ports:
  - port: 8080
    targetPort: 80
```

---

# 📝 Key Concepts

- Every Pod has its own IP address.
- Pod IP addresses are temporary.
- Services provide a stable endpoint.
- Services locate Pods using labels and selectors.
- A Service automatically routes traffic to healthy Pods.
- Scaling a Deployment does not require changing the Service because it automatically discovers matching Pods.

---

# 🚨 Common Mistakes

### ❌ Using Pod IPs directly

Pod IPs change when Pods are recreated.

Always communicate through a Service.

---

### ❌ Incorrect label selector

If the Service selector does not match the Pod labels, the Service will have **no endpoints**.

---

### ❌ Wrong targetPort

The targetPort must match the port exposed by the container.

---

# 🛠 Troubleshooting

## Problem

Pods are running, but the Service is not responding.

### Step 1

Check the Service.

```bash
kubectl get svc
```

### Step 2

Verify Endpoints.

```bash
kubectl get endpoints
```

If no endpoints are listed, check the labels.

### Step 3

Verify Pod labels.

```bash
kubectl get pods --show-labels
```

### Step 4

Compare the selector.

```bash
kubectl describe svc <service-name>
```

---

# 🎤 Interview Questions

## Why shouldn't applications communicate directly with Pod IPs?

Pods are temporary resources. Their IP addresses can change whenever they are recreated. Kubernetes Services provide a stable endpoint that continues to work even when Pods are replaced.

---

## What is the difference between port and targetPort?

- **port** is the port exposed by the Service.
- **targetPort** is the port on the container where the application is running.

---

## When would you use each Service type?

| Service Type | Typical Use Case                          |
| ------------ | ----------------------------------------- |
| ClusterIP    | Internal communication between services   |
| NodePort     | Development, testing, on-premises access  |
| LoadBalancer | Public applications in cloud environments |

---

# 🚀 Production Notes

Although NodePort can expose an application externally, production environments typically use an **Ingress Controller** or a **cloud Load Balancer** in front of ClusterIP Services.

This provides better scalability, security, and routing capabilities.

---

# 📌 Summary

- Pods have temporary IP addresses.
- Kubernetes Services provide stable networking for Pods.
- ClusterIP is used for internal communication.
- NodePort allows external access through a node's IP and a port between **30000–32767**.
- LoadBalancer exposes applications externally by integrating with the cloud provider.
- Services use labels and selectors to discover Pods automatically.
