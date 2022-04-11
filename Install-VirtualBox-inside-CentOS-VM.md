Check the SHA256 hash before installing 
```
echo "$(curl https://www.virtualbox.org/download/hashes/6.1.32/SHA256SUMS | grep VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm | cut -d' ' -f1) VirtualBox-6.1-6.1.32_149290_el7-1.x86_64.rpm" | sha256sum -c -
```