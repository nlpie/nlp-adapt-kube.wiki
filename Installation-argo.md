(See [Argo getting started](https://github.com/argoproj/argo/blob/master/demo.md) for more detail)

#### Download (for linux only)
* `curl -sSL -o /usr/local/bin/argo https://github.com/argoproj/argo/releases/download/v2.2.1/argo-linux-amd64`
* `chmod +x /usr/local/bin/argo`

#### Create container, UI and configure the service account to run workflows

* `kubectl create ns argo`
* `kubectl apply -n argo -f https://raw.githubusercontent.com/argoproj/argo/v2.2.1/manifests/install.yaml`
* `kubectl create rolebinding default-admin --clusterrole=admin --serviceaccount=default:default`

[See examples with Argo worflows using Docker and Kubernetes](https://github.com/nlpie/nlp-adapt-kube/wiki/Running-Argo)