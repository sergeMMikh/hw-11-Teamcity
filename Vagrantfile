Vagrant.configure("2") do |config|
  config.vm.boot_timeout = 600

  ssh_pub_key_path = File.expand_path("~/.ssh/id_rsa_meta.pub")
  ssh_pub_key = File.read(ssh_pub_key_path).strip

  config.vm.provision "shell", name: "vagrant-nopasswd", inline: <<-SHELL
    echo 'vagrant ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/99-vagrant-nopasswd
    chmod 0440 /etc/sudoers.d/99-vagrant-nopasswd
    visudo -cf /etc/sudoers.d/99-vagrant-nopasswd
  SHELL

  machines = {
    "vm11" => "192.168.33.111",
    "vm12" => "192.168.33.112",
    "vm13" => "192.168.33.113"
  }

  machines.each do |name, ip|
    config.vm.define name do |machine|
      machine.vm.box = "bento/ubuntu-22.04"
      machine.vm.box_version = "202309.08.0"
      machine.vm.network "private_network", ip: ip

      machine.vm.provider "virtualbox" do |vb|
        vb.gui = true
        vb.memory = "8192"
        vb.cpus = "4"
      end

      machine.vm.provision "shell", inline: <<-SHELL
        echo "#{ssh_pub_key}" >> /home/vagrant/.ssh/authorized_keys
        echo "#{ssh_pub_key}" >> /root/.ssh/authorized_keys
        sudo apt-get update && sudo apt-get upgrade -y && sudo apt-get dist-upgrade -y && sudo apt-get autoclean -y && sudo apt-get autoremove -y
      SHELL
    end
  end
end
