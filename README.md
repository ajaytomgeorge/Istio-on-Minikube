## Setup Minikube
minikube start --cpus 6 --memory 8192 --container-runtime=containerd

## Setup Services
kubectl apply  -f microservices-demo/kubernetes-manifests


## Setup istio
curl -L https://istio.io/downloadIstio | sh -
Add to path
istioctl install on cluster

## Setup injection in pods
verify no labels
kubectl get ns --show-labels
Add label
kubectl label namespace default istio-injection=enabled
Recreate
kubectl delete -f microservices-demo/kubernetes-manifests
kubectl apply  -f microservices-demo/kubernetes-manifests

## Istio add-ons
kubectl apply -f istio-1.90/sample/addons

## Access traceing add on
kubcetl get svc -n istio-system (all add on run here)
Port foward cluster Ip  to relevant nodeport
kubectl port-forward svc/kiali in istio-system 20001
displayes on localhost 20001


