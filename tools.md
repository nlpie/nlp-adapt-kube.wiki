## Determine on which node a particular pod is running

1. `kubectl get pod -o wide`

## View Docker real time stats

1. `docker stats`

## SSH into a k8s pod

* `kubectl run -it --rm --image=<docker image name> <aliased name>` # from image
* `kubectl exec -it <running pd> -- /bin/bash` # from running pod

## Argo dashboard UI<br>
   * for minikube
   `kubectl patch svc argo-ui -n kube-system -p '{"spec": {"type": "LoadBalancer"}}'`<br>
   `minikube service -n kube-system --url argo-ui`<br>
   * for multi-node cluster

## Kubernetes dashboard UI

## kubectl top

## AMQ console
