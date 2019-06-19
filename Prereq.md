## System

[Minikube single node cluster](https://github.com/nlpie/nlp-adapt-kube/wiki/Installation-minikube): 

* Minimum 16 GB RAM and 200 GB disk space.

[kubeadm cluster](https://github.com/nlpie/nlp-adapt-kube/wiki/Installation-kubeadm): 

* Minimum 100 GB for persistent storage; 100 GB for each node cluster for docker image mounted volume; 16 GB RAM per node; 2-4 cpu cores per node; 

* Minimum number of nodes should be number of annotator engines plus 1 for scheduler (e.g., so if you are running CLAMP, cTAKES, MetaMap and BioMediCUS, then you should have 5 nodes).

