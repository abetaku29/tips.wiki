![Ansible](https://www.skyarch.net/blog/wp-content/uploads/2017/07/ansible.jpg)


# This is wiki for Ansible

## Install 

```
$ sudo -y yum install epel-release
$ sudo -y yum install ansible
```

## Regist ssh keys

サーバ1（ip：ipaddress1）、サーバ２（ip：ipaddress2）に接続する場合

```
$ ssh-keygen -t rsa
$ ssh-copy-id ipaddress1
$ ssh-copy-id ipaddress2
```

## Inventory File

```
$ mkdir ansible
$ vi hosts
```

hosts
```
[localhosts]
localhost

[all]
ipaddress1
ipaddress2
```

## Sample ansible
```
$ ansible -i hosts all -m ping
```

```
192.168.2.101 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
192.168.2.102 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

## Links
[How to install](https://liginc.co.jp/288071)

[Modules](http://docs.ansible.com/ansible/latest/modules/modules_by_category.html)
