# Build Docker images
*Welcome to the Docker wiki!*

***

**Install Docker on your server**

	sudo su -
	sudo apt-get update -y
	sudo apt install openjdk-11-jre -y 
	java -version
	sudo apt install docker.io -y 
	usermod -aG docker ubuntu
	systemctl status docker
	systemctl start docker
	systemctl enable docker
***

Here I'm using [my python cli calculator script](https://github.com/DamithGit92/Python-Project/tree/main/Calculator/Cli-Calculator)

***

Write your Dockerfile as a

**01. Simple Dockerfile**
> https://github.com/DamithGit92/Docker/tree/main/01.Simple-Dockerfiles

**02. Multi-stage Dockerfile**
> https://github.com/DamithGit92/Docker/tree/main/02.Multi-stage-Dockerfiles

**03. Distroless Dockerfile**
> https://github.com/DamithGit92/Docker/tree/main/03.Distrolized-Dockerfiles

**To build your docker image**

	docker build -t <image-tag> .

**To list docker images**

	docker images
	docker image ls

**To remove docker images**

	docker rmi <image-id/ids>

**To remove docker containers**

	docker rm <contaier-id>

**To remove unused data**

	docker system prune -a


Enjoy !!!