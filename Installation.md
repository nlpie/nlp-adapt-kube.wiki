* Build Docker image
`docker build -t image_name .`

* Start minikube VM
`minikube --memory 3000 --cpus 2 --disk-size 60g start`

* Get service endpoint in browser
`minikube service es`

* Start Minikube dashboard
`minikube dashboard`

* SSH to minikube
`minikube ssh`

* SSH to deployed pod
`kubectl exec -it es-75457dd555-nc5vk -- /bin/bash`

* Submit Argo workflow
`argo submit ~/development/nlp/nlpie/nlp-adapt/argo/biomedicus-elastic-nlptab-wf.yml`

* Monitor Argo workflow<br>
   * get POD ID<br>
   `Argo list`<br>
   * get POD status<br>
   `Argo get <POD ID>`<br>
   * use Argo UI<br>
   `kubectl patch svc argo-ui -n kube-system -p '{"spec": {"type": "LoadBalancer"}}'`<br>
   `minikube service -n kube-system --url argo-ui`<br>
