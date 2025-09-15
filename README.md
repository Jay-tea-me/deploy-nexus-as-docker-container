# Deploy Nexus as a Docker container
This demo project shows the steps to deploy a nexus container

## Technologies
- Docker
- Nexus
- Digital Ocean
- Linux

Steps:
1. Create new droplet
2. ssh into server `ssh root@ip`
3. Install Docker
   1.  `docker`
   2.  `apt update`
   3. `snap install docker`
4. Install nexus
   1. https://hub.docker.com/r/sonatype/nexus3/
   2. Configure persistence
   3. `docker volume create --name nexus-data`
   4. `docker run -d -p 8081:8081 --name nexus -v nexus-data:/nexus-data sonatype/nexus3`
5. Create nexus system user to run nexus
   1. `docker ps`
   2. Go into docker container to see who is running it
      1. `docker exec -it <id> /bin/bash`
      2. `whoami`
   3. by default there is a nexus user setup
6. Check where docker volume exists
   1. `docker volume ls`
   2. `docker inspect nexus-data`

Note: One can check image tags + layers to see who the user is


