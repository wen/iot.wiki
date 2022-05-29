**Requirements**
  - GitLab instance must run locally
  - CGitLab must work with the cluster
  - A dedicated namespace named `gitlab` must be created
  - Everything done in [Part 3](https://github.com/42lan/inception-of-things/wiki/Part-3:-K3d-and-Argo-CD) must work with the local GitLab
    
There are couple different ways to achieve, and our group is decided to just add GitLab on Vagrant VM.

For the base image, the Debian will be used, and following script is for installing GitLab for Debian

```shell
#!/bin/bash

echo "start - install GitLab - "$HOST_IP
echo "[1]: install gitlab"
# https://serverfault.com/questions/362903/how-do-you-set-a-locale-non-interactively-on-debian-ubuntu
echo 'debconf debconf/frontend select Noninteractive' | sudo debconf-set-selections

sudo locale-gen --purge en_US.UTF-8
sudo sh -c 'echo "LANG=en_US.UTF-8\nLANGUAGE=en_US.UTF-8\nLC_ALL=en_US.UTF-8\nLC_CTYPE=en_US.UTF-8" > /etc/default/locale'

echo "export LANGUAGE=en_US.UTF-8\nexport LANG=en_US.UTF-8\nexport LC_ALL=en_US.UTF-8\nexport LC_CTYPE=en_US.UTF-8">>~/.bash_profile

sudo apt-get update -qq >/dev/null
sudo apt-get install -qq -y vim git wget curl git >/dev/null
curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash
sudo apt-get update -qq >/dev/null
sudo apt install -y gitlab-ce

# add port number 9999
sudo sed -i 's|external_url \x27http://gitlab.example.com\x27|external_url \x27http://'"$HOST_IP"':9999\x27|g' /etc/gitlab/gitlab.rb 

sudo gitlab-ctl reconfigure
echo "---------END - install gitlab---------\n"
sudo cat /etc/gitlab/initial_root_password
echo "---------END - install gitlab---------\n"
```

Once the installation is complete, GitLab can be accessed with `http://IP_ADDR:9999`
Redoing the [P3](https://github.com/42lan/inception-of-things/wiki/Part-3:-K3d-and-Argo-CD), but instead of using GitHub, the application configuration is on GitLab which is just deployed.

```shell
HOST_IP=$(hostname -I | cut -d " " -f1)

k3d cluster edit k3s-default --port-add 8889:30889@loadbalancer

kubectl create namespace gitlab

echo "########## BONUS ##########"
echo "Installing project to ArgoCD"

if grep -q HOST_IP ../confs/project.yaml; then 
  sed -i 's/HOST_IP/'"$HOST_IP"'/g' ../confs/project.yaml
fi

kubectl apply -f ../confs/project.yaml -n argocd
echo "installed project to argocd"
sleep 3

echo "Installing application to ArgoCD"

if grep -q HOST_IP ../confs/application.yaml; then 
	sed -i 's/HOST_IP/'"$HOST_IP"'/g' ../confs/application.yaml
fi

kubectl apply -f ../confs/application.yaml -n argocd
echo "Installed application to ArgoCD"

echo "########## BONUS ##########"

echo "DONE!"
```