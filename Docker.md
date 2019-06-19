# Installing Docker 

MacOS:<br/> 
* `brew install docker`

RHEL:<br/>

* `sudo yum install docker`

On each node for each user:
1. `sudo groupadd docker`
2. `sudo usermod -aG docker $USER`
3. `sudo chown "$USER":"$USER" /home/"$USER"/.docker -R`
4. `sudo chmod g+rwx "/home/$USER/.docker" -R`
5. `sudo usermod -aG docker $USER` 

## Build Docker image<br>
_Each process within NLP-ADAPT-Kube is containerized using a Docker image._ 

To build an image you first need to download the source to the appropriate directory.

Next, build the Docker image within the directory:

`docker build -t image_name .`

## List Docker images
To list all Docker images in the MiniKube cluster, issue the command `docker list`