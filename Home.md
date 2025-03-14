Welcome to the ewc-playbooks wiki!

# Some issues and solutions

These playbooks have been test on podman 4.3.1 to work. On podman < 3, it doesn't. On EWC, it means one needs to upgrade from ubuntu 22 to eg 24.04:
```shell
sudo apt update
sudo apt upgrade
sudo apt dist-upgrade
sudo apt do-release-upgrade
```
To be able to sudo as bob, add this to the /etc/sudoers file:
```
<my_username> ALL=(bob) NOPASSWD: ALL
```


These playbooks assume podman in working. On the EWC, we have noticed that a new user needs to be assigned subuids and subgids, eg:
```shell
sudo usermod -v 10000-65535 bob
sudo usermod -w 10000-65535 bob
```
and then as that user:
```
podman system migrate
```
And also to make `podman logs` work for bob:
```
sudo usermod -a -G systemd-journal bob
```

For transfering data with scp, using nohup (eg with the move_it.py script), the target host needs to have a `.ssh/authorized_keys` file, with 600 permissions (and the .ssh directory needs to be 700). One solution to have this is to use the following command:
```
ssh-copy-id -i ~/.ssh/id_rsa.pub <ip of the machine to send to>
```

To use ansible to a machine
```
sudo mkdir /home/bob
sudo chown bob:bob /home/bob
sudo apt install acl
```

If dns in not enabled for podman networks, but aardvark-dns is installed, you can try to reset podman:
```
podman system reset
```
followed by a vm restart.