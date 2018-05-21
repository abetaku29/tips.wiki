# more than 2 boxes

## 1. vagrant box add
仮想環境をそれぞれ構築する。これはvagrantの基本コマンド

```
$ vagrant box add (保存するBox名) (BOXのURL)
``` 

例) 

```
$ vagrant box add centos7 https://github.com/CommanderK5/packer-centos-template/releases/download/0.7.2/vagrant-centos-7.2.box
$ vagrant box add samdoran/rhel7 https://vagrantcloud.com/samdoran/boxes/rhel7
```



## 2. Edit Vagrantfile
vagrantの設定ファイルにそれぞれの環境情報を記載する。ここでは"centos7"と"freebsd"の2環境を構築する例。

Vagrantfile
```
Vagrant.configure("2") do |config|
  config.vm.define "centos7" do |centos7|
    centos7.vm.box = "centos7"
    centos7.vm.network "forwarded_port", guest: 80, host: 8080
    centos7.vm.network "private_network", ip: "192.168.2.100"
  end
  
  config.vm.define "freebsd" do |freebsd|
    freebsd.vm.box = "freebsd"
    freebsd.vm.network "forwarded_port", guest: 80, host: 8081
    freebsd.vm.network "private_network", ip: "192.168.2.200"
  end
```



## 3. Connect to vagrant host

### [1] Up vagrant
```
$ vagrant up centos7
```

### [2] Use vagrant ssh
```
$ vagrant ssh centos7
```

### [3] Use ssh tools
```
$ ssh 192.168.2.100
```

vagrant環境に接続後、お互いにsshで接続することも可能。


# Links
[boxes](http://www.vagrantbox.es/   )