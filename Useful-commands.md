```
sudo kubectl get nodes -o wide
```

## Show namespaces
```
sudo kubectl get ns
```

## Show pods under namespace dev
```
sudo kubectl get pods -n dev
```

## Connect to a running pod
```kubectl exec --stdin --tty argocd-repo-server-8576d68689-5sgg2 -n argocd -- /bin/bash```

## Delete an installation
```
kubectl delete -f install.yaml
```