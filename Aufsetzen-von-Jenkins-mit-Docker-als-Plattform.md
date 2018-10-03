admin

https://zaiste.net/removing_docker_containers/

http://support.divio.com/local-development/docker/how-to-use-a-directory-outside-cusers-with-docker-toolbox-on-windowsdocker-for-windows

```
docker volume jenkins-home
# -p <port-docker-machine>:<port-docker-container>
docker run --name jenkins-lts -d -p 8888:8080 -p 50000:50000 -v jenkins-home:/var/jenkins_home jenkins/jenkins:lts
```

```
docker logs jenkins-lts
docker exec -it -u root jenkins /bin/bash
```

Passwort: e8645b5eb9c0493e86f160a5add35b5c

Installieren von nodejs und npm:
```
curl -sL https://deb.nodesource.com/setup_10.x -o nodesource_setup.sh
chmod u+x  nodesource_setup.sh
./nodesource_setup.sh
apt-get install nodejs
```
