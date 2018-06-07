# Trouble shooting
## Error on vagrant up
Getting a following error on ```vagrant up```

```
Vagrant was unable to mount VirtualBox shared folders. This is usually
because the filesystem "vboxsf" is not available. This filesystem is
made available via the VirtualBox Guest Additions and kernel module.
Please verify that these guest additions are properly installed in the
guest. This is not a bug in Vagrant and is usually caused by a faulty
Vagrant box. For context, the command attempted was:

mount -t vboxsf -o uid=1000,gid=1000 vagrant /vagrant

The error output from the command was:

mount: /vagrant: unknown filesystem type 'vboxsf'.
```

### Solution
1. Update VirtualBox to latest version.
2. Install ```vagrant-vbguest``` plugin to Vagrant.
```
vagrant plugin install vagrant-vbguest
```
3. ```vagrant up```
