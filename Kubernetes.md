# Raspberry Pi
Steps done with [HypriotOS v1.5.0](https://blog.hypriot.com/downloads/)

All steps done on both master and nodes unless noted otherwise.

```
$ sudo apt-get autoremove --purge docker-engine 
$ sudo apt-get update && sudo apt-get ugprade
```

Change hostname in **/boot/device-init.yaml**
```
$ reboot
$ sudo apt-get install docker-engine=1.12.6-0~raspbian-jessie
```

Edit **/lib/systemd/system/docker.service** and change storage driver

```ExecStart=/usr/bin/dockerd --storage-driver overlay -H fd://```

```
$ sudo systemctl daemon-reload
$ sudo systemctl restart docker
```

Run ```$ docker info``` to verify storage driver and see other possibly interesting info.


Install Kubernetes repo

```
$ sudo su -
$ curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
$ echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt/sources.list.d/kubernetes.list
```

Install kubeadm
```
$ apt-get update && apt-get install -y kubeadm
```

Initialize master _**(on master only)**_
```
$ kubeadm init --pod-network-cidr 10.244.0.0/16
```

Note the command to have nodes join the master at the end.  It contains the necessary token.

```
kubeadm join --token 398144.e8256b7a3bfbc4e9 10.10.10.120:6443
```

Perform the following as non root user if you want quick access to kubectl _**on master**_ as a non-root user.
```
$ sudo cp /etc/kubernetes/admin.conf $HOME/
$ sudo chown $(id -u):$(id -g) $HOME/admin.conf
$ export KUBECONFIG=$HOME/admin.conf
```

Issue the following iptables changes on both _**master and nodes**_.
```
$ sudo iptables -A FORWARD -i cni0 -j ACCEPT
$ sudo iptables -A FORWARD -o cni0 -j ACCEPT
```

Install Flannel on _**master**_.
```
$ curl -sSL https://rawgit.com/coreos/flannel/v0.7.1/Documentation/kube-flannel-rbac.yml | kubectl create -f -
$ curl -sSL https://rawgit.com/coreos/flannel/v0.7.1/Documentation/kube-flannel.yml | sed "s/amd64/arm/g" | kubectl $ create -f -
```

Join nodes **_on nodes_**
```
$ kubeadm join --token 398144.e8256b7a3bfbc4e9 10.10.10.120:6443
```

Verify on master.  Note it might take a couple of minutes for nodes to be ready.
```
$ kubectl get nodes
```


***

**Optional** install dashboard _**on master**_.

```
$ curl -sSL https://rawgit.com/kubernetes/dashboard/master/src/deploy/kubernetes-dashboard.yaml | sed "s/amd64/arm/g" | kubectl create -f -
```

Install [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) _**on your desktop**_.

Copy /etc/kubernetes/admin.conf from master _**to your desktop**_.

Create a local proxy to the dashboard.
```
$ kubectl --kubeconfig ./admin.conf proxy
```

Go to ```http://localhost:8001/api/v1/proxy/namespaces/kube-system/services/kubernetes-dashboard/#``` on desktop browser. 



***
Documentation adapted from these pages:
* https://blog.hypriot.com/post/setup-kubernetes-raspberry-pi-cluster/
* https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/