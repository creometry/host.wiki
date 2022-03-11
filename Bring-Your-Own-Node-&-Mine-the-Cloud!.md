Welcome to the host guide to Mining the cloud! 

Here are the steps to join an edge node to the cluster:
1. Start a Ubuntu VM or [container](https://hub.docker.com/_/ubuntu?tab=tags) or boot from a [live USB](https://ubuntu.com/tutorials/try-ubuntu-before-you-install#3-boot-from-usb-flash-drive)
then access it and make sure you can access the internet from within
From inside the VM/container, download and unpack KubeEdge keadm with the following commands (replace amd64 with your CPU arch for arm or other unlikely folks here :nerd_face:)
wget https://github.com/kubeedge/kubeedge/releases/download/v1.10.0/keadm-v1.10.0-linux-amd64.tar.gz 
tar -xvf  keadm-v1.10.0-linux-amd64.tar.gz
cd keadm-v1.10.0-linux-amd64.tar.gz/keadm
chmod +x  keadm
sudo mv keadm /usr/local/bin
Check if you have docker and it's Cgroup Driver
 docker info | grep "Cgroup Driver" 
output similar to:
Cgroup Driver: systemd
If docker is not installed then install it:
sudo apt install -y docker.io
sudo usermod -aG docker $(whoami)
exit
Now, get inside or open a new shell session
Run this keadm command (sudo required) with custom node name and labels, and the value Cgroup Driver you've got from Docker info
sudo keadm beta join --cloudcore-ipport=34.159.127.112:10000 --edgenode-name=<GIVE_THAT_PET_A_NAME> --cgroupdriver=systemd --labels os=<YOUR_OS>,arch=<AMD64_OR_ARM64>,location=<Your_CITY>,owner=<YOUR_NAME> --token=b09aa12ef61eca171f6a5f499805499f9acc58f35799eacff138ec9cd985a26d.eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE2NDcxMDMzOTd9.pJFtvzNPq-JTq2hY3TmyL67j7q3xRp-RXkpUiI-8QcY --with-mqtt=false
