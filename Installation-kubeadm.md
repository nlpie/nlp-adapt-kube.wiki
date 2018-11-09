## PREREQUISITES

### on each node for each user ->
* `sudo groupadd docker`
* `sudo usermod -aG docker $USER`
* `sudo chown "$USER":"$USER" /home/"$USER"/.docker -R`
* `sudo chmod g+rwx "/home/$USER/.docker" -R`
* `sudo usermod -aG docker $USER`

### each node:
* `sudo su -`
* `echo '1' > /proc/sys/net/bridge/bridge-nf-call-iptables 

### Disable swap:
* sudo swapoff -a (or for permanent solution:)
* sudo vi /etc/fstab and edit out swap drive`

## install docker and kubeadm, kubectl, kubelet as per https://kubernetes.io/docs/setup/independent/install-kubeadm/

* `sudo su -`
* `systemctl enable docker && systemctl start docker`
* `systemctl enable kubelet && systemctl start kubelet`

* `sudo iptables -I INPUT -p tcp -m tcp --dport 6443 -j ACCEPT`
* `sudo /sbin/service iptables save`
* `sudo service iptables restart`

->also add ports 443 for port forwarding
->and port 10250 
->and sudo iptables -P FORWARD ACCEPT

## CLUSTER SETUP
### Tear down:
* `kubectl get nodes`
* `kubectl drain <node name> --delete-local-data --force --ignore-daemonsets`
* `kubectl delete node <node name>`
* `kubeadm reset`

### Build cluster:
* `kubeadm init --pod-network-cidr=192.168.0.0/16`

### permissions to run kube as non-root:
* `mkdir -p $HOME/.kube`
* `sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`
* `sudo chown $(id -u):$(id -g) $HOME/.kube/config`

### add cni:
* `kubectl apply -f https://docs.projectcalico.org/v3.1/getting-started/kubernetes/installation/hosted/rbac-kdd.yaml`
* `kubectl apply -f https://docs.projectcalico.org/v3.1/getting-started/kubernetes/installation/hosted/kubernetes-datastore/calico-networking/1.7/calico.yaml`

run command with token output on all nodes to join