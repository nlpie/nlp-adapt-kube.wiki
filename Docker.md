# Installing Docker 

MacOS:<br/> 
`brew install docker`

Ubuntu:<br/> 

* Build Docker image<br>
Each process within NLP-ADAPT-Kube is containerized using a Docker image. 

To build an image you first need to download the source to the appropriate directory.

Next, build the Docker image within the directory:

`docker build -t image_name .`

* List Docker images
To list all Docker images in the MiniKube cluster, issue the command `docker list`