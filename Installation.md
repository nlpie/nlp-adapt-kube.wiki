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