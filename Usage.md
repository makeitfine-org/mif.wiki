# Usage project and useful description

### Install and run project

--------------------------

##### Docker

* To start project in docker with cleaning previous docker containers  
(sometime it's necessary to run command several times 
or exit from output and enter to `j8m` container and run `tail -f /data/log.txt`):  
```
    $:>./running/scripts/docker_clean_start.sh    
```
open application on [http://localhost:8085](http://localhost:8085)

* To clean previous docker containers:  
```
    $:>./running/scripts/docker_clean.sh    
```

##### Localhost

    1.  Install MySQL db and create db with credentials:  
    
```shell
    db name: makeitfinemysql
    db user: makeitfinemysql
    db.pass: makeitfine121
```
    2.  After execute in terminal:
    
```shell
    $:>mvn clean    
    $:>mvn process-resources flyway:clean flyway:migrate -pl mainside
    $:>cd mainside    
    $:>mvn spring-boot:run    
```
open application on [http://localhost:8080](http://localhost:8080)

##### Kubernetes

    1.  Install Kubernetes (kubectl) 
    2.  Install Minikube VM and config it:
        
        Attention: It's possible to create configured Minikube VM by executing script:
```shell
    $:> ./running/scripts/minikube/cluster_creation.sh
```        
        OR create Minikuber VM by yourself with following steps:
        2.1. Its configs:
```   
         - cpus: 2
         - dashboard: true
         - disk-size: 20g
         - memory: 6144
```
            2.1.2 Redirect port from Minikube VM to localhost picture is in `Trello card *`
            
        2.2. Copy `.bashrc` file in `Trello card *` to minikube VM>/home/docker
        2.3. Create .profile in minikube VM>/home/docker
        2.4. Add `source ~/.bashrc` line to .profile (`read articles`** ***)
            2.4.1 Copy files from localhot to minikube VM:
```shell
              $> scp -i $(minikube ssh-key) /home/joe/Downloads/bashrc  docker@$(minikube ip):/home/docker            
```
[`Trello card *`](https://trello.com/c/tNnF8F9W/35-kubernetes-intro)  
[`read article 1 **`](https://stackoverflow.com/questions/46086303/how-to-transfer-files-between-local-machine-and-minikube)
[`read article 2 ***`](https://www.ostechnix.com/fix-ecdsa-host-key-warning-error-arch-linux/)

    3.  Execute one of the scripts (create services and deployments): 
```shell
    - Create Kubernetes installation with two services (mysql and appside) 
      and pod for each container
    $:> ./running/scripts/kuber_deploys.sh
    
    OR    

    - Create Kubernetes installation with single service for all application 
      and sigle pod for two containers (mysql and appside)
    $:> ./running/scripts/kuber_single_pod_deploys.sh
```

### Config

--------------------------

* To change docker for starting in `debug` mode change in docker-compose.yml file
`docker_env: "true" to false`:
```
docker_env: "false"
```
* To start application locally in `debug` mode change last command in `1.2)` chapter to:
```shell
    $:>mvn spring-boot:run -Pdebug
```
 connection port in debug mode for docker/localhost is `5005`
 
* To change docker mysql db params change such params in files `docker-compose.yml`:
```yaml
    environment:
      MYSQL_ROOT_PASSWORD: rootpassdocker
      MYSQL_DATABASE: makeitfinemysqldocker
      MYSQL_USER: makeitfineuser
      MYSQL_PASSWORD: makeitfinepass
```
and mainside/pom.xml docker profile
```xml
      <properties>
        <docker.ip>172.16.238.2</docker.ip>
        <db.url>jdbc:mysql://${docker.ip}/makeitfinemysqldocker</db.url><!-- default port is 3306 -->
        <db.username>makeitfineuser</db.username>
        <db.password>makeitfinepass</db.password>
      </properties>
```
* Application profiles keep by path: `mainside\src\main\resources\profiles`

### Continious Integration

--------------------------

* Now it's using [`CircleCI`](https://circleci.com/) service. Account used for manage CI is `x7warrior@gmail.com`.   
For sign-in to CircleCI first login to bitbucket with `x7warrior` account in any browser 
and in CirlceCi switch to `x7warrior` organization in page left-top.  
* Maven `profile` used for config CI is `circleCI` in `mainside/pom.xml`  
* To active `CircleCI` build add repo to `git`:
```shell
    $:> git remote add x7warrior git@bitbucket.org:x7warrior/makeitfinecircleci.git
```
and push code of branch for example `develop`:
```shell
    $:> git push x7warrior develop
```

### Different abilities

--------------------------

* Swagger UI (localhost link example):  
http://localhost:8080/swagger-ui.html#/