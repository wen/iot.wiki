```v
sudo kubectl get nodes -o wide
```

## Show namespaces
```shell
sudo kubectl get ns
```

## Show pods under namespace dev
```shell
sudo kubectl get pods -n dev
```

## Connect to a running pod
```shell
kubectl exec --stdin --tty argocd-repo-server-8576d68689-5sgg2 -n argocd -- /bin/bash
```

## Delete an installation
```shell
kubectl delete -f install.yaml
```