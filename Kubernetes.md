# Raspberry Pi
Steps done with [HypriotOS v1.5.0](https://blog.hypriot.com/downloads/)

1. sudo apt-get autoremove --purge docker-engine
2. sudo apt-get update && sudo apt-get ugprade
3. Change hostname in /boot/device-init.yaml
4. reboot
5. sudo apt-get install docker-engine=1.12.6-0~raspbian-jessie
6. Edit **/lib/systemd/system/docker.service** change storage driver

`ExecStart=/usr/bin/dockerd --storage-driver overlay -H fd://`

7. sudo systemctl daemon-reload
8. sudo systemctl restart docker
9. Run `docker info` to verify storage driver and see other possibly interesting info.
10. Install Kubernetes repo
`
sudo su -
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt/sources.list.d/kubernetes.list
`

11. `kubeadm init --pod-network-cidr 10.244.0.0/16`
12. Perform the following as non root user if you want quick access via kubectl.
`
sudo cp /etc/kubernetes/admin.conf $HOME/
sudo chown $(id -u):$(id -g) $HOME/admin.conf
export KUBECONFIG=$HOME/admin.conf
`

13.   