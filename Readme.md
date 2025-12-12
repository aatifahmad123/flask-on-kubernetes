# Flask + MongoDB on Kubernetes (Minikube)

## Overview

I deployed a Flask application backed by MongoDB on a Kubernetes cluster running in Minikube. The application is containerized using Docker, persisted using Kubernetes volumes, exposed using Services, and automatically scaled using the Horizontal Pod Autoscaler (HPA). This README documents the complete setup, design choices, YAML files, Dockerfile, instructions, DNS behavior, resource management, and testing scenarios.

---

# 1. Dockerfile for the Flask Application

I used the following Dockerfile to containerize the Flask app:

```
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

I created a `requirements.txt` containing:

```
flask
pymongo
```

---

# 2. Building and Pushing the Docker Image

I built and pushed the Docker image to Docker Hub.

### Build the image

```
docker build -t flask-mongo-app:v1 .
```

### Tag with my Docker Hub username

```
docker tag flask-mongo-app:v1 aatifahmad123/flask-mongo-app:v1
```

### Push to Docker Hub

```
docker push aatifahmad123/flask-mongo-app:v1
```

This allows Kubernetes to pull the image.

---

# 3. Kubernetes YAML Files

Below are all YAML files used in the deployment.

## 3.1 Namespace

```
apiVersion: v1
kind: Namespace
metadata:
  name: flask-mongo-ns
```

## 3.2 MongoDB Secret

```
apiVersion: v1
kind: Secret
metadata:
  name: mongodb-secret
  namespace: flask-mongo-ns
type: Opaque
stringData:
  mongo-root-username: root
  mongo-root-password: rootpassword
```

## 3.3 MongoDB Headless Service

```
apiVersion: v1
kind: Service
metadata:
  name: mongodb-headless
  namespace: flask-mongo-ns
spec:
  clusterIP: None
  selector:
    app: mongodb
  ports:
    - name: mongo
      port: 27017
      targetPort: 27017
```

## 3.4 MongoDB StatefulSet

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongodb
  namespace: flask-mongo-ns
spec:
  serviceName: mongodb-headless
  replicas: 1
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      containers:
        - name: mongodb
          image: mongo:4.4
          ports:
            - containerPort: 27017
          env:
            - name: MONGO_INITDB_ROOT_USERNAME
              valueFrom:
                secretKeyRef:
                  name: mongodb-secret
                  key: mongo-root-username
            - name: MONGO_INITDB_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mongodb-secret
                  key: mongo-root-password
          volumeMounts:
            - name: mongodb-storage
              mountPath: /data/db
          resources:
            requests:
              cpu: "100m"
              memory: "200Mi"
            limits:
              cpu: "300m"
              memory: "400Mi"
  volumeClaimTemplates:
    - metadata:
        name: mongodb-storage
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

## 3.5 Flask Deployment

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-deployment
  namespace: flask-mongo-ns
spec:
  replicas: 2
  selector:
    matchLabels:
      app: flask
  template:
    metadata:
      labels:
        app: flask
    spec:
      containers:
        - name: flask
          image: aatifahmad123/flask-mongo-app:v1
          ports:
            - containerPort: 5000
          env:
            - name: MONGODB_URI
              value: "mongodb://root:rootpassword@mongodb-0.mongodb-headless.flask-mongo-ns.svc.cluster.local:27017/?authSource=admin"
          resources:
            requests:
              cpu: "200m"
              memory: "250Mi"
            limits:
              cpu: "500m"
              memory: "500Mi"
```

## 3.6 Flask Service (NodePort)

```
apiVersion: v1
kind: Service
metadata:
  name: flask-service
  namespace: flask-mongo-ns
spec:
  type: NodePort
  selector:
    app: flask
  ports:
    - port: 5000
      targetPort: 5000
      nodePort: 30080
```

## 3.7 Horizontal Pod Autoscaler

```
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: flask-hpa
  namespace: flask-mongo-ns
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: flask-deployment
  minReplicas: 2
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

---

# 4. Deployment Steps (Minikube)

## Step 1: Start Minikube

```
minikube start --memory=2048 --cpus=2 --driver=docker
```

## Step 2: Apply all YAML files

```
kubectl apply -f namespace.yaml
kubectl apply -f mongodb-secret.yaml
kubectl apply -f mongodb-headless.yaml
kubectl apply -f mongodb-statefulset.yaml
kubectl apply -f flask-deployment.yaml
kubectl apply -f flask-service.yaml
kubectl apply -f flask-hpa.yaml
```

## Step 3: Enable metrics-server

```
minikube addons enable metrics-server
```

To ensure compatibility in Minikube:

```
kubectl patch deployment metrics-server -n kube-system --type='json' \ 
  -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--kubelet-insecure-tls"}]'
```

---

# 5. Kubernetes DNS Resolution Explained

Inside Kubernetes, every Pod and Service gets a DNS entry.

MongoDB StatefulSet creates predictable pod names:

```
mongodb-0
```

The headless service creates a domain:

```
mongodb-headless.flask-mongo-ns.svc.cluster.local
```

Combined DNS for Pod 0:

```
mongodb-0.mongodb-headless.flask-mongo-ns.svc.cluster.local
```

Flask connects using this name, so even if the IP changes, DNS always resolves correctly.

---

# 6. Resource Requests and Limits in Kubernetes

I configured resource requests and limits so Kubernetes can schedule and manage pods efficiently.

### Requests

Minimum guaranteed resources.

```
cpu: 200m
memory: 250Mi
```

Kubernetes uses these to place pods on nodes.

### Limits

Maximum resources a pod can use.

```
cpu: 500m
memory: 500Mi
```

If a pod exceeds limits:

* CPU is throttled
* Memory overuse causes OOMKill

This protects the cluster from overloaded containers.

---

# 7. Design Choices and Alternatives

### 1. MongoDB StatefulSet

**Why I chose it:**

* Stable hostnames for replicas
* Persistent volume per pod
* Required for databases

**Alternative:** Deployment + PVC

* Not chosen because pod names and volumes wouldn't remain stable.

### 2. NodePort for Flask

**Why I chose it:**

* Simple, suitable for Minikube

**Alternative:** LoadBalancer

* Not supported locally without cloud integration.

### 3. CPU-based HPA

**Why I chose it:**

* Easy to configure
* Demonstrates autoscaling clearly

**Alternative:** Custom metrics

* Too advanced for this assignment.

### 4. Secrets for Credentials

**Why:**

* Cleaner than hardcoding
* More secure

### 5. mongo:4.4 instead of mongo:latest

**Reason:**

* My system CPU does not support AVX required by MongoDB 5+

---

# 8. Testing Scenarios

## 8.1 Testing Autoscaling

I generated load using:

```
kubectl run load-generator -n flask-mongo-ns --image=busybox -- /bin/sh -c "while true; do wget -qO- http://flask-service:5000/ > /dev/null; done"
```

I monitored HPA:

```
kubectl get hpa -n flask-mongo-ns -w
```

**Observed Results:**

* CPU rose above 70%
* Replicas increased from 2 → 3
* Additional pods appeared in `kubectl get pods`

## 8.2 Testing Database Interactions

### Insert data:

```
curl -X POST -H "Content-Type: application/json" -d '{"msg":"Hello"}' http://<minikube-ip>:30080/data
```

### Retrieve data:

```
curl http://<minikube-ip>:30080/data
```

**Results:**

* Data successfully persisted in MongoDB
* Restarting MongoDB pod did not delete data (PVC works)

---

# 9. Conclusion

I successfully deployed a scalable Flask + MongoDB system on Kubernetes using:

* Docker
* StatefulSets
