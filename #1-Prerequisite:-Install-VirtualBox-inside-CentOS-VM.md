Download the VirtualBox for Linux Host [Oracle Linux 7 / Red Hat Enterprise Linux 7 / CentOS 7](https://www.virtualbox.org/wiki/Linux_Downloads).
```shell
[centos@localhost ~]$ curl -LO https://download.virtualbox.org/virtualbox/6.1.32/VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 96.9M  100 96.9M    0     0  3112k      0  0:00:31  0:00:31 --:--:-- 4267k
[centos@localhost ~]$ ls
VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm
```

Check the SHA256 hash before install it.
```shell
[centos@localhost ~]$ echo "$(curl https://www.virtualbox.org/download/hashes/6.1.32/SHA256SUMS | grep VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm | cut -d' ' -f1) VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm" | sha256sum -c -
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  2732  100  2732    0     0   4356      0 --:--:-- --:--:-- --:--:--  4364
VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm: OK
```
If the check of shasum shows OK in output, install the rpm file using `yum`
```shell
[centos@localhost ~]$ sudo yum install -y VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm
Loaded plugins: fastestmirror
Examining VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm: VirtualBox-6.1-6.1.32_149290_el7-1.x86_64
Marking VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm to be installed
Resolving Dependencies
[...]
```
Install the following packages
```
[centos@localhost ~]$ sudo yum install -y kernel-devel kernel-devel-3.10.0-1160.el7.x86_64
Loaded plugins: fastestmirror
```
Install vagrant following official instructions at [Linux > CentOS/RHEL](https://www.vagrantup.com/downloads) 
```shell
[centos@localhost ~]$ sudo yum install -y yum-utils
[centos@localhost ~]$ sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
[centos@localhost ~]$ sudo yum -y install vagrant
[centos@localhost ~]$ vagrant --version
Vagrant 2.2.19
```

Install some other dependencies: `sudo yum install -y gcc rsync git`

Build the VirtualBox kernel modules (as per [this](https://gist.github.com/geraldvillorente/977d16624e079ba12741)):
`sudo /sbin/vboxconfig`

Test vagrant
```
vagrant init centos/7
vagrant up --provider=virtualbox # the provider thing _is_ necessary
```