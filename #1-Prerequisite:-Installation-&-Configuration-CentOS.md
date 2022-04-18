# Create a virtual machine on Cloud

# Deprecated : Install on local computer

This part is deprecated as it caused a lot of waste of time once the environment is configured. Unless you have a powerful computer.**
<details>
<summary>Depricated steps</summary>
~~Download and install [CentOS-7-x86_64-Minimal-2009.iso](http://centos.mirror.ate.info/7.9.2009/isos/x86_64/CentOS-7-x86_64-Minimal-2009.iso) on VirtualBox.~~

~~To be able create and run VMs within the guest VM a nested virtualization needs to be enabled through command line.~~
```shell
[~/42/2022/iot]$ VBoxManage modifyvm "Cent OS" --nested-hw-virt on
```

~~Let default network configuration attached to NAT.~~

~~Add new role to Port Forwarding to be able to connect to VM via SSH~~

![Screen Shot 2022-04-11 at 11 29 41 AM](https://user-images.githubusercontent.com/22397481/162709756-2a9ffe53-f7da-4c69-9902-c21ee6b22e3f.png)


~~Once, the CentOS is up, log as root and modify the network script `/etc/sysconfig/network-scripts/ifcfg-enp0s3` and reboot it.~~
```
[root@localhost centos]# sed -i "s/ONBOOT=no/ONBOOT=yes/g" /etc/sysconfig/network-scripts/ifcfg-enp0s3
```
~~Log into `centos` user via SSH.~~
```shell
[~/42/2022/iot]$ ssh localhost -p 4242 -l centos
The authenticity of host '[localhost]:4242 ([127.0.0.1]:4242)' can't be established.
ECDSA key fingerprint is SHA256:bdxSQNTOhFIPAxwoQ04GKH8TCpIFc7uUOwYTy0VgiJw.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '[localhost]:4242' (ECDSA) to the list of known hosts.
centos@localhost's password:
Last login: Mon Apr 11 11:28:27 2022 from gateway
[centos@localhost ~]$
```
~~Add `centos` user to `wheel` group so it use `sudo`~~
```shell
[root@localhost centos]# usermod -aG wheel centos
```~~