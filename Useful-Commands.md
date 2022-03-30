## Django
### Register new static files
	python3 manage.py collectstatic

### Make new migrations
	python3 manage.py makemigrations
	python3 manage.py migrate

### Interactive shell
	python3 manage.py shell

## Pipenv
### Update requirements
	pipenv lock -r > requirements.txt
	pipenv lock -r --dev > requirements-dev.txt

## SQL
## Reset DB
	DROP DATABASE contestsuite;
	