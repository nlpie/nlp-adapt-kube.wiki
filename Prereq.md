Install (MacOS and Ubuntu 16.04 >; no RHEL):

* Docker CE (brew install docker)

* Ansible (brew install ansible) *** Note about need to build Docker images from scratch versus use of private registry

- sudo apt-get update
- sudo apt-get install software-properties-common
- sudo apt-add-repository ppa:ansible/ansible
- sudo apt-get update
- sudo apt-get install ansible
 
* VirtualBox (brew install caskroom/cask/virtualbox @ least version 5.2.8)

- sudo apt-get install virtualbox

* minikube (brew cask install minikube)

- echo "Installing minikube.........................."
- curl -Lo minikube https://storage.googleapis.com/minikube/releases/v0.28.2/minikube-linux-amd64 && chmod +x minikube && sudo mv minikube /usr/local/bin/

* kubectl (brew install kubernetes-cli):

- sudo apt-get update && sudo apt-get install -y apt-transport-https
- curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
- sudo touch /etc/apt/sources.list.d/kubernetes.list 
- echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee -a /etc/apt/sources.list.d/kubernetes.list
- sudo apt-get update
- sudo apt-get install -y kubectl

??? bash-completion (brew install bash-completion)

* argo (brew install argoproj/tap/argo)

- sudo curl -sSL -o /usr/local/bin/argo https://github.com/argoproj/argo/releases/download/v2.1.1/argo-linux-a
md64

* docker.io account
others?