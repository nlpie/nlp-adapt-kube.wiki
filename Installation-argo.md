(See [Argo getting started](https://github.com/argoproj/argo/blob/master/demo.md) for more detail)

#### Install CLI tool:

1. `curl -sSL -o /usr/local/bin/argo https://github.com/argoproj/argo/releases/download/v2.2.1/argo-linux-amd64`

MacOS:<br/>
1. `brew install argoproj/tap/argo`<br/>

Ubuntu:<br/> 
1. `sudo curl -sSL -o /usr/local/bin/argo https://github.com/argoproj/argo/releases/download/v2.1.1/argo-linux-amd64`
2. `chmod +x /usr/local/bin/argo`

#### Create container, UI and configure the service account to run workflows

1. `kubectl create ns argo`
2. `kubectl apply -n argo -f https://raw.githubusercontent.com/argoproj/argo/stable/manifests/install.yaml`
3. `kubectl create rolebinding default-admin --clusterrole=admin --serviceaccount=default:default`

[See examples with Argo worflows using Docker and Kubernetes](https://github.com/nlpie/nlp-adapt-kube/wiki/Running-Argo)

* Submit Argo workflow
`argo submit ~/development/nlp/nlpie/nlp-adapt/argo/biomedicus-elastic-nlptab-wf.yml`

* Monitor Argo workflow<br>
   1. get POD ID<br>
   `argo list`<br>
   2. get POD status<br>
   `argo get <POD ID>`<br>
   3. view POD log<br>
   `argo log <POD ID><br>