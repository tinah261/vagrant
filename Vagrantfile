Vagrant.configure("2") do |config|

  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "devops-vm"
  config.vm.network "private_network", ip: "192.168.56.10"
  config.vm.network "forwarded_port", guest: 80, host: 8080

  config.vm.synced_folder "./app", "/var/www/html"

  config.vm.provider "virtualbox" do |vb|
    vb.name   = "devops-vm"
    vb.memory = "1024"
    vb.cpus   = 2
  end

  # PROVISIONING AUTOMATIQUE
  config.vm.provision "shell", inline: <<-SHELL
    echo "--- Mise a jour du systeme ---"
    apt-get update -y

    echo "--- Installation de nginx ---"
    apt-get install -y nginx

    echo "--- Installation de git ---"
    apt-get install -y git

    echo "--- Demarrage de nginx ---"
    systemctl enable nginx
    systemctl start nginx

    echo "--- Deployment termine ! ---"
  SHELL

end
