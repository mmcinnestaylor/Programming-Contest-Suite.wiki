# Introduction
The project can be most easily developed in a Pipenv virtual environment, or from within a development Docker environment. The Docker deployment is strongly recommended.

# Clone Project Repository
	
	git clone https://github.com/FSU-ACM/Programming-Contest-Suite.git

# Project Dependencies
We use [Pipenv](https://pipenv.kennethreitz.org/en/latest/) to manage the project's dependencies.

## Update requirements
The project's Pipfile and other manifest files are located in the root directory.
### Installing a main project dependency

	pipenv install <package name> 

### Installing a dependency only used in development

	pipenv install --dev <package name>

### Updating the requirements.txt file

	pipenv requirements > requirements.txt 

### Updating the requirements-dev.txt file

	pipenv requirements --dev > requirements-dev.txt 
 
# Docker
## Deploy project
You'll need to install [Docker](https://www.docker.com/get-started/) on your development machine.

Navigate to the development deployment folder.  

	cd Programming-Contest-Suite/deploy/dev/

Run project

	sudo docker-compose up --build
## Make project migrations
After making changes to any of the project's models, a database migration must be applied.

### Access container commandline
	sudo docker exec -it <container_id> /bin/bash/


# Pipenv
You will need to download and run MariaDB, RabbitMQ, and Redis on your machine. 

Assuming you are using Pipenv for environment virtualization:

	sudo docker-compose up --build  

### Getting Pipenv
	pip install --user pipenv
	OR
	brew install pipenv
	OR
	curl https://raw.githubusercontent.com/pypa/pipenv/master/get-pipenv.py | python

### Get repository and download dependencies
	git clone https://github.com/FSU-ACM/Programming-Contest-Suite-v2.git
	cd Programming-Contest-Suite-v2/

	pipenv install
	pipenv install --dev
	
## Setup Database
	sudo mysql -u root -p

	CREATE DATABASE contestsuite CHARACTER SET utf8mb4;
	CREATE USER dev@localhost IDENTIFIED BY 'seminoles';
	GRANT ALL PRIVILEGES ON contestsuite.* TO dev@localhost;
	FLUSH PRIVILEGES;


## Run server
	cd Programming-Contest-Suite-v2/
	pipenv shell
	cd src/

	//perform initial migrations
	python3 manage.py migrate

	//collect static files
	python3 manage.py collectstatic

	//create a super user
	python3 manage.py createsuperuser

	//run testserver
	python3 manage.py runserver 127.0.0.1:8000

	//run Celery worker and beat server
	celery -A contestsuite worker -l info
	celery -A contestsuite beat -l info
