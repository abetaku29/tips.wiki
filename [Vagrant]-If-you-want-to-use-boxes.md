# more than 2 boxes

1. vagrant box add

`vagrant box add (保存するBox名) (BOXのURL)
` 

例) 
`vagrant box add centos65 https://github.com/2creatives/vagrant-centos/releases/download/v6.5.3/centos65-x86_64-20140116.box`


2. Edit Vagrantfile


Vagrant.configure("2") do |config|

  config.vm.define "centos7" do |centos7|

    centos7.vm.box = "centos7"

    config.vm.network "forwarded_port", guest: 80, host: 8080

  end
  
  config.vm.define "freebsd" do |freebsd|

    freebsd.vm.box = "freebsd"

    config.vm.network "forwarded_port", guest: 80, host: 8081

  end

> 

3. vagrant ssh




# Links
[boxes](http://www.vagrantbox.es/   )