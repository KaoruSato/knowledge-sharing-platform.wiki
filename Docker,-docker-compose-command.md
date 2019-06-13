## In local machine

Go to the directory which docker-compose.yml are in. then,

`$ docker-compose build`   Building container image based on docker-compose.yml and Dockerfile

`$ docker-compose up -d`   start up the container in the background 

`$ docker-compose run [service name]`   running the server

`$ docker-compose run [service name] bash`   enter in the service container

`$ docker-compose down`   stop & remove

`$ docker-compose down --rmi all`   stop & remove all images




