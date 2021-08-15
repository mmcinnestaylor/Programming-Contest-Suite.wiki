The suite's production deployment is designed to utilize [Docker Swarm](https://docs.docker.com/engine/swarm/) running in a Linux environment.
## Host Setup
### Install Docker
Use the [Docker Installation Guide](https://docs.docker.com/engine/install/) to install the Docker engine on the host machine.

### Install MariaDB development files 
The suite's default configuration uses MariaDB as the database in the `domserver` and `django` applications. Depending upon your host machine's configuration, you may need to install [libmariadb-dev](https://reposcope.com/package/libmariadbclient-dev) using your preferred package manager. The example snippet below demonstrates this utilizing the apt package mananger.

`sudo apt install libmariadb-dev`

Note: This package only needs to be installed once, not for each deployment.

## Initialize Docker Swarm
[Docker Swarm](https://docs.docker.com/engine/swarm/) is a clustering and orchestration tool which can run on one or more host machines which are referred to as **nodes**. The host which initializes the swarm is a **Manager node** which controls **Worker nodes** and can run services in the swarm as well.

`sudo docker swarm init`

## Deploy Services to Swarm
Swarm utilizes `docker-compose` files for service deployment. A **service** is a collection of one or more Docker containers which together form an application. For example, the `domserver` service is comprised of `domjudge/domserver` and `mariadb` images which together power the DOMserver application used as the contest jury frontend in the suite. 

`sudo docker stack deploy -c <path_to_compose_file> <service_name>`

Note: The the `service_name` can be any string of your choice, but you will often need to use it when executing other `docker stack` and `docker service` commands. Therefore is it good practice to select service names which are descriptive of the service being deployed, while also not being too lengthy.