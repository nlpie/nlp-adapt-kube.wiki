## [Argo Workflow Manager for use in kubeadm Cluster](https://github.com/argoproj/argo/blob/master/demo.md) 

(See [Argo getting started](https://github.com/argoproj/argo/blob/master/demo.md) for more detail)

### One time only:

#### Download (for linux only)
* `curl -sSL -o /usr/local/bin/argo https://github.com/argoproj/argo/releases/download/v2.2.1/argo-linux-amd64
chmod +x /usr/local/bin/argo`

#### Create container, UI and configure the service account to run workflows

* `kubectl create ns argo`
* `kubectl apply -n argo -f https://raw.githubusercontent.com/argoproj/argo/v2.2.1/manifests/install.yaml`
* `kubectl create rolebinding default-admin --clusterrole=admin --serviceaccount=default:default`


### Examples

#### Run Workflows

* `argo submit <path to nlp-adapt-kube/argo-k8s/adapt-wf.yml>`

#### Monitor Workflow

* `argo list` (got list of pods by name)
* `argo get <pod name>`

#### Monitor workflow log by pod name

* `argo get <pod name>`
* `argo logs <specific pod name for step in workflow>`

#### Determine on which node a pod is running

* `kubectl get pod -o wide`

#### SSH into a pod

* `kubectl exec -it <pod name> -- /bin/bash`