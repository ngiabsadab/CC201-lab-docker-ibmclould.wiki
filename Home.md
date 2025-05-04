# Lab: Introduction to Containers, Docker, and IBM Cloud Container Registry

`cd /home/project`

`[ ! -d 'CC201' ] && git clone https://github.com/ngiabsadab/CC201-lab-docker-ibmclould.git`

docker ps -a
List the containers to see that your container ran and exited successfully.

docker container rm <container_id>
This command removes your container.

Run the following command to build the image
docker build . -t myimage:v1

After that your image is built, run it as a container with the following command
docker run -dp 8080:8080 myimage:v1

Run the curl command to ping the application as given below.
curl localhost:8080

docker stop $(docker ps -q)
The following command uses docker ps -q to pass in the list of all running containers.

