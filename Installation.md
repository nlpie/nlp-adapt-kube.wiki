## MiniKube is a good way to create a single node Kubernetes cluster for testing and proof of concept. 

NB: We are currently working on a single master/multi-node cluster using [KubeAdm](https://github.com/nlpie/nlp-adapt-kube/wiki/Installation-kubeadm)

* Start minikube VM<br>

`minikube --memory 3000 --cpus 2 --disk-size 60g start` (set environment with memory, cpu and disk)

* Set environment to MiniKube<br>
In order to make all Docker images available to MiniKube, we issue the command `eval $(minikube docker-env)`

* Build Docker image<br>
Each process within NLP-ADAPT-Kube is containerized using a Docker image. 

To build an image you first need to download and build the source.

The following have Ansible playbooks that do this:

- BioMedICUS
- cTakes
- MetaMap
- Amicus

First, `cd` to the Ansible playbook that you wish to run:

`cd ~/development/nlpie_dev/nlp-adapt-kube/docker/amicus/playbooks`

Then run the Ansible command:

`ansible-playbook amicus.yml`

This will set up all source code needed to build your Docker image.

Next, build the Docker image:

`cd ..`

`docker build -t image_name .`

NB: We will be making the Docker images available as tar files to those that have UMLS SnoMed licensing.

* List Docker images
To list all Docker images in the MiniKube cluster, issue the command `docker list`

* Get service endpoint in browser
`minikube service es`

* Start Minikube dashboard
`minikube dashboard`

* SSH to minikube</br>
If you need to ssh into the MiniKube cluster, issue the command `minikube ssh`

* Set Kubernetes privileges
`kubectl create rolebinding default-admin --clusterrole=admin --serviceaccount=default:default`

* Install Argo controllers
`argo install`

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

* SSH to deployed pod
`kubectl exec -it <POD ID> -- /bin/bash`

* Stop (delete) MiniKube cluster
`minikube stop` 
(`minikube delete` NB: this command destroys everything in the MiniKube environment; only use if you plan on rebuilding everything)