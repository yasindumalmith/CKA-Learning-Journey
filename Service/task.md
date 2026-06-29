# Kubernetes Task: Services & Deployments (myapp)

## 📋 Task Description

Create and manage Kubernetes resources and test internal + external connectivity.

---

## 🎯 Objectives

You are required to:

- Create a Deployment
- Create a ClusterIP Service
- Scale the Deployment
- Test internal connectivity using a temporary Pod
- Test external connectivity
- Modify Service type to allow external access
- Understand Service vs Deployment relationship

---

## 🛠️ Task 1 — Create Deployment

Create a Deployment with the following:

- Name: `myapp`
- Image: `nginx:1.23.4-alpine`
- Replicas: `1`
- Container Port: `80`

---

## 🛠️ Task 2 — Create Service (ClusterIP)

Create a Service with:

- Name: `myapp`
- Type: `ClusterIP`
- Port: `80`
- TargetPort: `80`

---

## 🛠️ Task 3 — Scale Deployment

Scale the Deployment:

- Replicas: `2`

Verify both Pods are running.

---

## 🛠️ Task 4 — Internal Test (Inside Cluster)

Create a temporary Pod using:

- Image: `busybox`

From inside the Pod:

- Run `wget` against the **Service ClusterIP**

Verify response.

---

## 🛠️ Task 5 — External Access Test

Run a `wget` command from outside the cluster using:

- Node IP + Service exposure method

Verify access.

---

## 🛠️ Task 6 — Change Service Type

Modify the Service:

- Change type from `ClusterIP` → `NodePort`

Do NOT delete the Service.

---

## 🛠️ Task 7 — External Verification

From outside the cluster:

- Run `wget` using Node IP + NodePort

Verify application is accessible.

---

## 📸 Output / Proof

## ![Task Result 1](./answers/1.png)

![Task Result 2](./answers/2.png)
