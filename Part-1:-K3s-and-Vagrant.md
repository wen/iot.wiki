# Specify Vagrantfile
<details>
<summary>The environmental variable</summary><br/>

`VAGRANT_VAGRANTFILE` allows to specify the filename of the [Vagrantfile](https://www.vagrantup.com/docs/vagrantfile) that [Vagrant](https://learn.hashicorp.com/tutorials/vagrant/getting-started-index?in=vagrant/getting-started) searches for. By default, this is "Vagrantfile".<br/>
It is useful where a single folder may contain multiple Vagrantfiles representing different configurations. Note that this is not a file path, but just a filename. [⧉](https://www.vagrantup.com/docs/other/environmental-variables#vagrant_vagrantfile)

To use a different filename, either export the variable :
 ```shell
export VAGRANT_VAGRANTFILE=Vagrantfile_one
vagrant up
[...]
export VAGRANT_VAGRANTFILE=Vagrantfile_two
vagrant up
```
or set it at run time :
 ```shell
VAGRANT_VAGRANTFILE=Vagrantfile_one vagrant up
VAGRANT_VAGRANTFILE=Vagrantfile_one vagrant ssh
[...]
VAGRANT_VAGRANTFILE=Vagrantfile_two vagrant up
VAGRANT_VAGRANTFILE=Vagrantfile_two vagrant ssh
```
</details>

# Vagrantfile #1
<details>
<summary>First implementation of p1</summary><br/>

The IP addresses are dedicated on the eth1 interface.<br/>
The IP of the first machine (Server) is 192.168.42.110/24<br/>
The IP of the second machine (ServerWorker) is 192.168.42.111/24

```shell
VAGRANT_VAGRANTFILE=Vagrantfile vagrant up
Bringing machine 'yewenS' up with 'virtualbox' provider...
Bringing machine 'yewenSW' up with 'virtualbox' provider...
[...]
VAGRANT_VAGRANTFILE=Vagrantfile vagrant ssh yewenS --command "kubectl get node -o wide"
NAME      STATUS   ROLES                  AGE   VERSION        INTERNAL-IP      EXTERNAL-IP   OS-IMAGE                KERNEL-VERSION           CONTAINER-RUNTIME
yewensw   Ready    <none>                 10m   v1.22.7+k3s1   192.168.42.111   <none>        CentOS Linux 7 (Core)   3.10.0-1127.el7.x86_64   containerd://1.5.9-k3s1
yewens    Ready    control-plane,master   15m   v1.22.7+k3s1   192.168.42.110   <none>        CentOS Linux 7 (Core)   3.10.0-1127.el7.x86_64   containerd://1.5.9-k3s1
Connection to 127.0.0.1 closed.
```
</details>

# Vagrantfile #2
<details>
<summary>Second implementation of p1</summary>

```shell
VAGRANT_VAGRANTFILE=Vagrantfile_nfs vagrant up
Bringing machine 'amalsagoS' up with 'virtualbox' provider...
Bringing machine 'amalsagoSW' up with 'virtualbox' provider...
==> amalsagoS: Importing base box 'centos/7'...
[...]
VAGRANT_VAGRANTFILE=Vagrantfile_nfs vagrant ssh amalsagoS --command "kubectl get node -o wide"
NAME         STATUS   ROLES                  AGE     VERSION        INTERNAL-IP      EXTERNAL-IP   OS-IMAGE                KERNEL-VERSION           CONTAINER-RUNTIME
amalsagos    Ready    control-plane,master   8m24s   v1.22.7+k3s1   192.168.42.110   <none>        CentOS Linux 7 (Core)   3.10.0-1127.el7.x86_64   containerd://1.5.9-k3s1
amalsagosw   Ready    <none>                 2m12s   v1.22.7+k3s1   192.168.42.111   <none>        CentOS Linux 7 (Core)   3.10.0-1127.el7.x86_64   containerd://1.5.9-k3s1
Connection to 127.0.0.1 closed.
```
</details>