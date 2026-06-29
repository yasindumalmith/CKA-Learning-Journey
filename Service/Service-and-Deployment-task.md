# CKA Exam Simulation: Services & Deployments (Advanced)

## ⚠️ Important Instructions

You are working in a live Kubernetes cluster.

- Do NOT assume anything is correctly configured.
- Verify all resources before making changes.
- Avoid deleting resources unless explicitly required.
- Prefer debugging over recreation.

---

# 🎯 Task 1 - Deployment Failure (Hidden Issue)

A Deployment named:

- `web-app`

already exists in the cluster.

However:

- Pods are NOT becoming Ready
- Application is not responding

### Your Tasks:

1. Identify the root cause of Pod failure.
2. Fix the issue without deleting the Deployment.
3. Ensure:
   - 2 replicas are running
   - All Pods are in `Running` state
   - No CrashLoopBackOff

---

### ⚠️ Hidden Hint (Do NOT assume)

Possible issues include:

- Incorrect image tag
- Wrong command/args override
- Missing container port
- Liveness/readiness probe misconfiguration
- Resource limits causing eviction

---

# 🎯 Task 2 - Service Without Traffic

A Service named:

- `web-service`

already exists.

However:

- The Service has no working endpoints
- Application cannot be accessed inside the cluster

### Your Tasks:

1. Identify why Service has no endpoints.
2. Fix the issue.
3. Ensure Service correctly routes traffic to Pods.

---

### ⚠️ Likely Root Causes

- Label selector mismatch
- Pod labels do not match Service selector
- Pods not in same namespace
- Wrong targetPort configuration
- Pods not listening on expected port

---

# 🎯 Task 3 - Internal Connectivity Test

Deploy a temporary debug Pod:

- Image: `busybox`

From inside the Pod:

1. Access the Service using DNS name.
2. Access the Service using ClusterIP.

### Expected Result:

- Nginx response is returned successfully.

---

# 🎯 Task 4 - Scaling Validation Issue

Scale the Deployment:

- Replicas: 3

After scaling:

1. Ensure all Pods are Running.
2. Ensure Service still routes traffic correctly.
3. Validate load distribution across Pods.

---

### ⚠️ Hidden Behavior

After scaling, some requests may fail intermittently.

You must investigate why.

---

# 🎯 Task 5 - Expose Application Externally (No Recreation Allowed)

Business requirement has changed:

- Application must be accessible from outside the cluster.

### Constraints:

- DO NOT delete Deployment
- DO NOT delete Service
- Modify existing resources only

### Your Tasks:

1. Update Service configuration.
2. Expose application externally.
3. Verify access using Node IP + assigned port.

---

### ⚠️ Cluster Constraint

Cluster may NOT support LoadBalancer.

Choose the correct Service type accordingly.

---

# 🎯 Task 6 - External Access Failure (Debug Scenario)

External access is still NOT working.

### Your Tasks:

1. Identify root cause.
2. Investigate:
   - NodePort assignment
   - Service endpoints
   - Pod readiness
   - Security/network assumptions
3. Fix the issue.
4. Verify external access.

---

# 🧠 CKA Thinking Questions

Answer after completion:

---

### Q1

Why does changing Pod labels break Service connectivity?

---

### Q2

What happens internally when a Service receives a request?

Explain the flow step by step.

---

### Q3

Why is direct Pod IP communication discouraged in production systems?

---

### Q4

If a Pod dies during an active request, what happens to that request?

---

### Q5

Why might a Service work inside the cluster but fail externally?

List all possible reasons.

---
