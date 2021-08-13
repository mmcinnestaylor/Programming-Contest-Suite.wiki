The suite's production deployment is designed to utilize [Docker Swarm](https://docs.docker.com/engine/swarm/) running in a Linux environment.

## Install Docker
Use the [Docker Installation Guide](https://docs.docker.com/engine/install/) to install the Docker engine on the host machine.

## Install MariaDB development files 
The suite's default configuration uses MariaDB as a database in the `domserver` and `django` applications. Depending upon your host machine's configuration, you may need to install 