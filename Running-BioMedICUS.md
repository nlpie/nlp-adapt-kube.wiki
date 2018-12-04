Here we document examples on how to run in `kubeadm` cluster.

### Commands of interest
* `kubectl get pods -o wide --sort-by="{.spec.nodeName}"` -> lists pods by node
