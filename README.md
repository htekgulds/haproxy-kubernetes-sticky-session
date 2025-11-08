# haproxy-kubernetes-sticky-session
HAProxy Sticky Session Example on Kubernetes Environment

- Send request to http://echo.local
- HAProxy will load balance the request to the echoheaders pods
- HAProxy will set a cookie with the pod ip and a secret key
- HAProxy will use the cookie to route the request to the same pod

## Setup

```bash
# If you use kind, you need to create a cluster first with the given config.
kind create cluster --config kind-config.yaml
# Then add ingress controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# Then apply the manifests
kubectl apply -f example.yaml
kubectl apply -f haproxy.yaml
kubectl apply -f ingress.yaml
```

## Source

https://medium.com/@vaklinov81/deploy-nginx-ingress-on-kind-cluster-23b7cfb5ce66
https://www.haproxy.com/blog/haproxy-configuration-basics-load-balance-your-servers