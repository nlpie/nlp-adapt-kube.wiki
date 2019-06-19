### Examples

#### Run Workflows

1. `argo submit <path to nlp-adapt-kube/argo-k8s/adapt-wf.yml>`

#### Monitor Workflow

1. `argo list` (got list of pods by name)
2. `argo get <pod name>`

#### Monitor workflow log by pod name

1. `argo get <pod name>`
2. `argo logs <specific pod name for step in workflow>`

#### Determine on which node a particular pod is running

2. `kubectl get pod -o wide`

#### View Docker real time stats

1. `docker stats`

#### SSH into a k8s pod

* `kubectl run -it --rm --image=<docker image name> <aliased name>` # from image
* `kubectl exec -it <running pd> -- /bin/bash` # from running pod


-----

## Templates 

### Types:
#### Container pods
#### Service/Deployment
#### Daemon processes 

### YAML key types: 
#### Parallel/serial steps 
#### Replicas/withSequence 
#### Environment variables 
#### livenessProbe 
#### command execution

## References:
### [Argo Examples](https://github.com/argoproj/argo/blob/master/demo.md) 