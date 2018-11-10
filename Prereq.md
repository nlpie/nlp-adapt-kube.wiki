## System

Minikube single node cluster: Need at least 16 GB RAM and 200 GB disk space (later is due to use of virtualization)
Kubeadm cluster: 100 GB for persistent storage; 100 GB for each node cluster; 8 GB RAM per node; 4 cpu cores per node; minimum number of nodes should be number of annotator engines plus 1 (so if you are running CLAMP, cTAKES, MetaMap and BioMediCUS, then you should have 5 nodes).

## Minikube Installation (MacOS and Ubuntu 16.04 >) (see [here](https://github.com/nlpie/nlp-adapt-kube/wiki/Installation-kubeadm) for Kubeadm cluster installation) 

**Docker CE** <br/> 

MacOS:<br/> 
`brew install docker`

Ubuntu: (not needed)

**Ansible** (used to build source for creation of Docker images) 
***Note about need to build Docker images from scratch versus use of private registry***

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
`minikube config set cpu 2`<br/>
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

docker.io account
others?