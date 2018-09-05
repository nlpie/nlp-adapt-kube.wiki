Tear down:
* `kubectl get nodes`
* `kubectl drain <node name> --delete-local-data --force --ignore-daemonsets`
* `kubectl delete node <node name>`
* `kubeadm reset`

Build cluster:
* `kubeadm init --pod-network-cidr=192.168.0.0/16`

permissions to run kube as non-root:
* `mkdir -p $HOME/.kube`
* `sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config`
* `sudo chown $(id -u):$(id -g) $HOME/.kube/config`

add cni:
* `kubectl apply -f https://docs.projectcalico.org/v3.1/getting-started/kubernetes/installation/hosted/rbac-kdd.yaml`
* `kubectl apply -f https://docs.projectcalico.org/v3.1/getting-started/kubernetes/installation/hosted/kubernetes-datastore/calico-networking/1.7/calico.yaml`

run command with token output on all nodes to join


