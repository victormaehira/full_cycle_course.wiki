# Kubernetes

## kind

https://kind.sigs.k8s.io/

obs: diferente do minikube. Kind roda em container.<br>
Install o go https://levelup.gitconnected.com/installing-go-on-ubuntu-b443a8f0eb55 

_go install sigs.k8s.io/kind@v0.20.0_

_kind create cluster_

Install kubectl https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

kubectl cluster-info --context kind-kind

kubectl get nodes


## Cluster multi node

kind get clusters

kind delete clusters kind

kind create cluster --config=kind.yaml --name=fullcyle

kind create cluster --config=k8s/kind.yaml --name=fullcyle

kubectl cluster-info --context kind-fullcyle

kubectl config get-clusters

kubectl apply -f fc-k8s/pod.yaml

kubectl port-forward pod/goserver 8000:80

kubectl delete pod goserver

## ReplicaSet

kubectl get replicasets

kubectl get pods (pegar o name)

kubectl delete pod <name>

Exemplo: kubectl delete pod goserver-fzx8b

kubectl describe pod <name>

Exemplo: kubectl describe pod goserver-6qrtd

kubectl delete replicaset <name>

Exemplo: kubectl delete replicaset goserver

## Deployment

kubectl apply -f deployment.yaml

kubectl get deployments

kubectl rollout history deployment <name>

Exemplo: kubectl rollout history deployment goserver

kubectl rollout undo deployment goserver

kubectl rollout undo deployment goserver --to-revisio=<numero_da_revisao>

## Sevice

kubectl apply -f service.yaml

kubectl get sevices

kubectl get svc

kubectl port-forward svc/goserver-service 8000:80

Exemplo API do kubernetes na porta 8080:<br>
kubectl proxy --port=8080

## NodePort

ClusterIP: exposes the Service on a cluster-internal IP.<br>
NodePort: exposes the Service on each Node's IP at a static port.<br>

## LoadBalancer

LoadBalancer: exposes the Service externally using an external load balancer ( type: LoadBalancer).

## Environment variables

In the first example, env variables were declared in deployment.yaml (env, name/value fields). Then, they were exported to configmap-env.yaml.

## ConfigMap

kubectl apply -f configmap-env.yaml

obs: on 2023-08-07, the environment was started with the commands below:<br>
* kind create cluster
* kubectl apply -f configmap-env.yaml
* kubectl apply -f deployment.yaml
* kubectl apply -f service.yaml
* kubectl port-forward svc/goserver-service 9000:80

Run bash inside container sample command:<br>
kubectl exec -it goserver-9f977b658-td28v /bin/bash

kubectl apply -f configmap-family.yaml

## Secret

kubectl apply -f secrect.yaml




































