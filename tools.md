* Argo dashboard UI<br>
   * for minikube
   `kubectl patch svc argo-ui -n kube-system -p '{"spec": {"type": "LoadBalancer"}}'`<br>
   `minikube service -n kube-system --url argo-ui`<br>
   * for multi-node cluster

* Kubernetes dashboard UI

* kubectl top

* AMQ console

