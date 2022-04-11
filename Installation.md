Download and install [CentOS-7-x86_64-Minimal-2009.iso](http://centos.mirror.ate.info/7.9.2009/isos/x86_64/CentOS-7-x86_64-Minimal-2009.iso) on VirtualBox.

Let default network configuration attached to NAT.

Once, the CentOS is up, log as root and modify the network script `/etc/sysconfig/network-scripts/ifcfg-enp0s3`
```
[...]
ONBOOT=yes
```