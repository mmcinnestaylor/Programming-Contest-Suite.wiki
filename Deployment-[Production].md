The suite's production deployment is designed to utilize [Docker Swarm](https://docs.docker.com/engine/swarm/) running in a Linux environment.

## Install Docker
Use the [Docker Installation Guide](https://docs.docker.com/engine/install/) to install the Docker engine on the host machine.

## Install MariaDB development files 
The suite's default configuration uses MariaDB as the database in the `domserver` and `django` applications. Depending upon your host machine's configuration, you may need to install [libmariadb-dev](https://reposcope.com/package/libmariadbclient-dev) using your preferred package manager. The example snippet below demonstrates this utilizing the apt package mananger.

`sudo apt install libmariadb-dev`

## Initialize Docker Swarm
[Docker Swarm](https://docs.docker.com/engine/swarm/) is a clustering and orchestration tool which can run on one or more host machines which are referred to as **nodes**. The host which initializes the swarm is a **Manager node** which controls **Worker nodes** and can run services in the swarm as well.

`sudo docker swarm init`

## Deploy Services to Swarm
Swarm utilizes `docker-compose` files for service deployment. A **service** is a collection of one or more Docker containers which are used to run an application. For example, the `domserver` service  

`sudo docker stack deploy -c <path_to_compose_file> <service_name>`