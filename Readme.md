Task 2

minikube start --cpus=4 --memory=8192 --driver=docker
minikube addons enable metrics-server

Part 1
kubectl apply -f deployment.yaml
kubectl top pods
kubectl apply -f hpa-memory.yaml
kubectl port-forward svc/test-app-service 8080:8080

py -m locust

Part 2

choco install kubernetes-helm
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install adapter prometheus-community/prometheus-adapter -f prometheus-adapter-values.yaml

helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack
kubectl apply -f servicemonitor.yaml
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090

kubectl apply -f hpa-rps.yaml