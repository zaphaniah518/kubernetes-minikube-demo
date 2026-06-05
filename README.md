# Kubernetes Minikube Demo

## Objective

Deploy an Nginx application on a local Kubernetes cluster using Minikube and expose it through a NodePort service.

## Tools Used

* Docker Desktop
* Kubernetes (kubectl)
* Minikube
* Visual Studio Code

## Steps Performed

1. Installed Docker Desktop, kubectl, and Minikube.
2. Started a local Kubernetes cluster using Docker driver:

   ```bash
   minikube start --driver=docker
   ```
3. Created a Deployment configuration file (`deployment.yaml`) with 2 Nginx replicas.
4. Created a Service configuration file (`service.yaml`) to expose the application using NodePort.
5. Applied the Kubernetes manifests:

   ```bash
   kubectl apply -f deployment.yaml
   kubectl apply -f service.yaml
   ```
6. Verified deployment and service status:

   ```bash
   kubectl get pods
   kubectl get svc
   ```
7. Accessed the application using:

   ```bash
   minikube service nginx-service
   ```

## Outcome

Successfully deployed an Nginx application on a Minikube Kubernetes cluster, exposed it through a NodePort service, and verified application accessibility through the browser.
