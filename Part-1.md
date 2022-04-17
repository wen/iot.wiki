# Specify Vagrantfile
The environmental variable `VAGRANT_VAGRANTFILE` allows to specify the filename of the Vagrantfile that Vagrant searches for. <br/>
By default, this is "Vagrantfile". Note that this is not a file path, but just a filename. <br/>
It is useful where a single folder may contain multiple Vagrantfiles representing different configurations.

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