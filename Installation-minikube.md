## MiniKube is a good way to create a single node Kubernetes cluster for testing and proof of concept. 

NB: We are currently working on a single master/multi-node cluster using [KubeAdm](https://github.com/nlpie/nlp-adapt-kube/wiki/Installation-kubeadm)

## Minikube Installation (MacOS and Ubuntu 16.04 >) (see [here](https://github.com/nlpie/nlp-adapt-kube/wiki/Installation-kubeadm) for Kubeadm cluster installation) 

**Docker CE** <br/> 

MacOS:<br/> 
`brew install docker`

Ubuntu: (not needed)

**Ansible** (used to build source for creation of Docker images) 

MacOS:<br/> 
`brew install ansible`

Ubuntu 16.04:<br/>
`sudo apt-get update`<br/>
`sudo apt-get install software-properties-common`<br/>
`sudo apt-add-repository ppa:ansible/ansible`<br/>
`sudo apt-get update`<br/>
`sudo apt-get install ansible`<br/>
 
**VirtualBox** (@ least version 5.2.8)**<br/> 

MacOS: `brew install caskroom/cask/virtualbox`

Ubuntu:<br/>
`sudo apt-get install virtualbox`

**MiniKube VM (used for local kubernetes cluster development)**<br/> 

MacOS:<br/> 
`brew cask install minikube`

Ubuntu:<br/>
`curl -Lo minikube https://storage.googleapis.com/minikube/releases/v0.28.2/minikube-linux-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/`

***Configure MiniKube (only need to do once)***
`minikube config set memory 8000`<br/>
`minikube config set cpus 2`<br/>
`minikube set disk-size 100000MB`<br/>

**kubectl** (Kubernetes command line utility): <br/> 

MacOS:<br/> 
`brew install kubernetes-cli`

Ubuntu:<br/>
`sudo apt-get update && sudo apt-get install -y apt-transport-https`<br/>
`curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -`<br/>
`sudo touch /etc/apt/sources.list.d/kubernetes.list`<br/>
`echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee -a /etc/apt/sources.list.d/kubernetes.list`<br/>
`sudo apt-get update`<br/>
`sudo apt-get install -y kubectl`<br/>

??? bash-completion (brew install bash-completion)

**Argo** (used to control steps in a workflow of Docker containers) :<br/>
MacOS:<br/>
`brew install argoproj/tap/argo`<br/>

Ubuntu:<br/> 
`sudo curl -sSL -o /usr/local/bin/argo https://github.com/argoproj/argo/releases/download/v2.1.1/argo-linux-amd64`

## Minikube usage

* Start minikube VM<br>

`minikube --memory 3000 --cpus 2 --disk-size 60g start` (set environment with memory, cpu and disk: only needs to be done first time you run minikube; otherwise `minikube start` is what to do)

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