## [Docker/k8s/Argo Examples](https://github.com/argoproj/argo/blob/master/demo.md) 

(See [Argo getting started](https://github.com/argoproj/argo/blob/master/demo.md) for more detail)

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

#### View Docker real time stats

* `docker stats`

#### SSH into a k8s pod

* `kubectl exec -it <pod name> -- /bin/bash`