How to use

# 1. Install cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml

# 2. Fix: remove the nginx admission webhook (blocks cert-manager HTTP-01 challenge with pathType Exact)
kubectl delete validatingwebhookconfiguration ingress-nginx-admission

# 3. Apply the Let's Encrypt ClusterIssuer (edit email in ClusterIssuer.yaml first)
kubectl apply -f ClusterIssuer.yaml

# 4. Install the Helm chart
helm install webapp webapp/ \
  --namespace <namespace> \
  --create-namespace \
  --set labels.owner=<owner> \
  --set ingress.path=<path>

# 5. Verify
helm status webapp -n <namespace>
kubectl get certificate -n <namespace> -w

curl https://20.250.179.54.nip.io/<namespace>/
