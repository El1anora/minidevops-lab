Vagrant.configure("2") do |config|
  config.vm.box = "almalinux/9"

config.vbguest.auto_update = false
config.vm.synced_folder ".", "/vagrant", disabled: true

  config.vm.provider "virtualbox" do |vb|
    vb.name = "gogs-lab"
    vb.memory = "1024"
    vb.cpus = 1
  end

  config.vm.network "private_network", ip: "192.168.56.10"
end
