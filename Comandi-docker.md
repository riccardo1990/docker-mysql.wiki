COMANDI DOCKER

	- docker image ls --> lista immagini docker
        - docker images --> Lista immagini docker
	- docker container ls (docker ps) --> lista container in stato run
	- docker docker ps -a --> lista container in tutti gli stati
	- docker container stop [CONTAINER ID] --> stoppa container
	- docker restart [NOME CONTAINER] --> restart container
	- docker run -p 3306:3306 --name gest-mysql -e MYSQL_ROOT_PASSWORD=admin -e MYSQL_DATABASE=gestionale -d docker-mysql