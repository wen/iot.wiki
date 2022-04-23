<details>
<summary>Virtual Box useful commands</summary>

> <details>
> <summary>List all available virtual machines</summary>
> 
> ```shell
> vboxmanage list vms
> ```
> </details>
> <details>
> <summary>List all running virtual machines</summary>
> 
> ```shell
> vboxmanage list runningvms
> ```
> </details>
</details>

<details>
<summary>Vagrant useful commands</summary>

> <details>
> <summary>Specify Vagrantfile with customized name</summary>
> 
> ```shell
> VAGRANT_VAGRANTFILE=<Vagrantfile> vagrant up
> ```
> </details>
> <details>
> <summary>Show list of all added boxes</summary>
> 
> ```shell
> vagrant box list
> ```
> </details>
> <details>
> <summary>Stop and delete the vagrant machine</summary>
> 
> ```shell
> vagrant destroy <vm_name|vm_id>
> ```
> </details>
> <details>
> <summary>Overview global status Vagrant environments</summary>
> 
> ```shell
> vagrant global-status
> ```
> </details>
> <details>
> <summary>Execute an SSH command directly</summary>
> 
> ```shell
> vagrant ssh <vm_name|vm_id> --command "<shell_command>"
> ```
> </details>
> <details>
> <summary></summary>
> 
> ```shell
> 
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