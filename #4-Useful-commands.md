<details>
<summary>Vagrant useful commands</summary>

> <details>
> <summary>Show list of all added boxes</summary>
> 
> ```shell
> vagrant box list
> ```
> </details>
</details>

<details>
<summary>K* useful commands</summary>

> <details>
> <summary>Show list of all nodes in wide format</summary>
> 
> ```shell
> kubectl get nodes -o wide
> ```
> </details>
> <details>
> <summary>Show namespaces</summary>
> 
> ```shell
> kubectl get ns
> ```
> </details>
> <details>
> <summary>Show pods under namespace dev</summary>
> 
> ```shell
> kubectl get pods -n dev
> ```
> </details>
> <details>
> <summary>Connect to a running pod</summary>
> 
> ```shell
> kubectl exec --stdin --tty argocd-repo-server-8576d68689-5sgg2 -n argocd -- /bin/bash
> ```
> </details>
> <details>
> <summary>Delete an installation</summary>
> 
> ```shell
> kubectl delete -f install.yaml
> ```
> </details>
</details>


<details>
<summary>Show list of all added boxes</summary>

```shell
vagrant box list
```
</details>

<details>
<summary>Show list of all nodes in wide format</summary>

```shell
kubectl get nodes -o wide
```
</details>
<details>
<summary>Show namespaces</summary>

```shell
kubectl get ns
```
</details>
<details>
<summary>Show pods under namespace dev</summary>

```shell
kubectl get pods -n dev
```
</details>
<details>
<summary>Connect to a running pod</summary>

```shell
kubectl exec --stdin --tty argocd-repo-server-8576d68689-5sgg2 -n argocd -- /bin/bash
```
</details>
<details>
<summary>Delete an installation</summary>

```shell
kubectl delete -f install.yaml
```
</details>
