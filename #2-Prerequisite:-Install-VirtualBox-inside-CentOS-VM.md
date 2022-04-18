Download the VirtualBox for Linux Host [Oracle Linux 7 / Red Hat Enterprise Linux 7 / CentOS 7](https://www.virtualbox.org/wiki/Linux_Downloads).
```shell
curl -LO https://download.virtualbox.org/virtualbox/6.1.32/VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm
```

Check the SHA256 hash before install it.
```shell
echo "$(curl https://www.virtualbox.org/download/hashes/6.1.32/SHA256SUMS | grep VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm | cut -d' ' -f1) VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm" | sha256sum -c -
VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm: OK
```
If the check of shasum shows OK in output, install the rpm file using `yum`
```shell
yum install -y VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm
```
Install the following packages
```
yum install -y kernel-devel kernel-devel-3.10.0-1160.el7.x86_64
```
Install vagrant following official instructions at [Linux > CentOS/RHEL](https://www.vagrantup.com/downloads) 
```shell
yum install -y yum-utils
yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
yum -y install vagrant
vagrant --version
# Vagrant 2.2.19
```

Install some other dependencies: 
```shell
yum install -y gcc rsync git
```

Build the VirtualBox kernel modules (as per [this](https://gist.github.com/geraldvillorente/977d16624e079ba12741)):
```shell
sudo /sbin/vboxconfig
```

Test vagrant
```
vagrant init centos/7
vagrant up --provider=virtualbox
```