Create .env and .env.prod in backend folder

* add the following in both files
`SECRET_KEY=*secret key goes here*`

* add this in .env.prod
`DATABASE_URL=mongodb://database:27017/speakeasy`

* add this in .env
`DATABASE_URL=mongodb://localhost:27017/speakeasy`


### Running web server from project folder

* `pyenv install 3.12`
* `pyenv local 3.12`
* in the backend folder run: `pipenv install`
* cd into the app folder and run `python main.py`

If running this way you still need a docker container for MongoDB
Install docker desktop if not already

in the terminal run
`docker run -d --name mongo-local -p 27017:27017 -e MONGO_INITDB_DATABASE=speakeasy mongo`

docker container should now be running to use MongoDB



### Running web server through docker

in the backend folder run:
`docker compose up --build -d`

everything should be up and running at this point
you can check `localhost:8080/docs` - this is the Swagger UI that FastAPI has integrated to test routes like Postman

### Enter MongoDB via terminal
* `docker exec -it mongo-local bash`
* enter mongo database shell `mongosh`

### Other docker commands
* list of images `docker image ls`
* list of containers `docker ps -a`
* remove docker image `docker rmi image <image name>`
* stop docker container `docker stop <container name or id>`
* remove docker container `docker rm <container name>`
