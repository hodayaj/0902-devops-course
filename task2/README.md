# Kubernetes Assignment - DevOps Course
This project demonstrates the deployment and management of a dockerized web application using Kubernetes and Minikube.



## Table of Contents

## 1\. Cluster Setup

## 2\. Application Deployment

## 3\. Architecture and Manifests


## 1. Cluster Setup
------------------------------------------

To set up the local Kubernetes environment, Minikube was used with Docker as the driver.

\*\*Commands to start the cluster:\*\*

```bash

# Start Minikube

minikube start

Enable the metrics server (required for HPA)

minikube addons enable metrics-server

To verify the cluster is running:

minikube status

kubectl get nodes '''



## 2. Deploying the Application

Step 1: Load the Docker Image

Since the image was built locally, it was loaded directly into Minikube's internal registry:



minikube  image load my-app-web



#Step 2: Apply Configuration and Secrets

First, apply the ConfigMaps and Secrets so the deployment can reference them:



kubectl apply -f config-and-secrets.yaml



#Step 3: Deploy the Application and Service

Apply the Deployment (which manages the ReplicaSet and 3 Pods) and the NodePort Service:


kubectl apply -f pod-task-2.yml
kubectl apply -f replicaSet-task-2.yml
kubectl apply -f Service-task-2.yaml


## -- below an example for command ro check the configuration you exec in command above :
PS C:\Users\HodayaJ> kubectl get deployments
NAME                    READY   UP-TO-DATE   AVAILABLE   AGE
hello-node              3/3     3            3           28d
my-web-app-deployment   3/3     3            3           14s
nginx-deployment        0/1     1            0           22d
PS C:\Users\HodayaJ> kubectl get replicaset
NAME                               DESIRED   CURRENT   READY   AGE
hello-node-5759646f5f              3         3         3       28d
my-web-app-deployment-86d7d86bfb   3         3         3       47s
nginx-deployment-8678796f98        1         1         0       22d
PS C:\Users\HodayaJ> notepad Service-task-2.yaml
PS C:\Users\HodayaJ>
PS C:\Users\HodayaJ> kubectl apply -f Service-task-2.yaml
service/my-web-app-service created
PS C:\Users\HodayaJ> kubectl get service
NAME                 TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
hello-node           ClusterIP   10.110.126.144   <none>        80/TCP           28d
kubernetes           ClusterIP   10.96.0.1        <none>        443/TCP          29d
my-web-app-service   NodePort    10.104.241.12    <none>        5000:30001/TCP   9s
PS C:\Users\HodayaJ> minikube service my-web-app-service
┌───────────┬────────────────────┬─────────────┬───────────────────────────┐
│ NAMESPACE │        NAME        │ TARGET PORT │            URL            │
├───────────┼────────────────────┼─────────────┼───────────────────────────┤
│ default   │ my-web-app-service │ 5000        │ http://192.168.49.2:30001 │
└───────────┴────────────────────┴─────────────┴───────────────────────────┘
🏃  Starting tunnel for service my-web-app-service./┌───────────┬────────────────────┬─────────────┬────────────────────────┐
│ NAMESPACE │        NAME        │ TARGET PORT │          URL           │
├───────────┼────────────────────┼─────────────┼────────────────────────┤
│ default   │ my-web-app-service │             │ http://127.0.0.1:56833 │
└───────────┴────────────────────┴─────────────┴────────────────────────┘



#Step 4: Enable Autoscaling (HPA)

The Horizontal Pod Autoscaler was configured to scale between 2 to 5 replicas based on a 50% CPU utilization target:



kubectl autoscale deployment my-web-app-deployment --cpu-percent=50 --min=2 --max=5

#Step 5: Setup ConfigMaps and Secrets to manage configuration

kubectl apply -f  config-and-secrets.yaml

#Step 6: Setup Periodic Tasks (CronJob)

A CronJob was deployed to automate periodic background tasks every minute:



kubectl apply -f cronjob.yaml

## command for example to check the cronjob

cronjob.batch/my-periodic-task created
PS C:\Users\HodayaJ> kubectl get cronjobs
NAME               SCHEDULE      TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
my-periodic-task   */1 * * * *   <none>     False     0        <none>          9s
PS C:\Users\HodayaJ> kubectl get jobs
NAME                        STATUS    COMPLETIONS   DURATION   AGE
my-periodic-task-29683947   Running   0/1           22s        22s
PS C:\Users\HodayaJ> kubectl get pods
NAME                                     READY   STATUS              RESTARTS          AGE
my-periodic-task-29683948-r4r4t          0/1     ContainerCreating   0                 0s


#Step7: Implement Liveness and Readiness Probes for monitoring application health. 

kubectl apply -f rediness.yaml
kubectl apply -f Liveness.yaml

\## 3. Accessing the Application

To expose and access the application externally from the local browser, the following Minikube command was used:



minikube service my-web-app-service



This automatically opens the application web page using the allocated NodePort.







