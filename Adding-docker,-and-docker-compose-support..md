[Akka AWS EC2 Home](https://github.com/RichardHightower/akka-ec2-example/wiki)
______

In the Last tutorial, we [added ***gradle application support***](https://github.com/RichardHightower/akka-ec2-example/wiki/Adding-gradle-application-support-for-our-Akka-microservices). This time we are going to add ***docker*** and ***docker-compose***. We will need to make some changes to the way we [load config](https://github.com/typesafehub/config#optional-system-or-env-variable-overrides). 

We will do the following in this tutorial:

* Create a [Dockerfile](https://docs.docker.com/engine/reference/builder/) for `userService`
* Create a Dockerfile for `userAliaService`
* Change `userService/src/main/resources/application.conf` to use env variables we set in the Dockerfile
* Change `userAliasService/src/main/resources/user-alias-application.conf` to use env variable we set in the Dockerfile
* Modify `userService/src/main/scala/com/rick/user/RestServer.scala` to load host and port to `userAliaService` remote actor from the config file.
* Create a docker-compose.yml file to create the servers.


## Create a Dockerfile for userService
Create a [Dockerfile](https://docs.docker.com/engine/reference/builder/) for `userService`

#### userService/Dockerfile
```dockerfile
FROM openjdk:8u141-jre
ADD ./build/install/app/ /opt/app/
ENV REMOTE_HOST user-alias-service
ENTRYPOINT ["/opt/app/bin/run.sh"]

```

## Create a Dockerfile for userAliaService
Create a Dockerfile for `userAliaService`

#### userAliasService/Dockerfile
```dockerfile
FROM openjdk:8u141-jre
ADD ./build/install/app/ /opt/app/
ENV SERVICE_HOST_BIND user-alias-service
ENTRYPOINT ["/opt/app/bin/run.sh"]
```


## Change userService application.conf
Change `userService/src/main/resources/application.conf` to use env variables we set in the Dockerfile.

#### userService/src/main/resources/application.conf
```
user-alias {
  host = "127.0.0.1"
  host = ${?REMOTE_HOST}
  port = "7000"
  port = ${?REMOTE_PORT}
  url = "akka.tcp://UserAliasServer@"${user-alias.host}":"${user-alias.port}"/user/userAlias"
}

bind-rest {
  host = "localhost"
  host = ${?HOSTNAME}
  port = "8080"
  port = ${?PORT}
}

akka {
  actor {
    warn-about-java-serializer-usage=false
    provider = remote
  }
}
```


## Change userAliasService user-alias-application.conf 
Change `userAliasService/src/main/resources/user-alias-application.conf` to use env variable we set in the Dockerfile.

#### userAliasService/src/main/resources/user-alias-application.conf```conf
akka {
  actor {
    warn-about-java-serializer-usage=false
    provider = remote
  }
  remote {
    netty.tcp {
      hostname = "127.0.0.1"
      hostname = ${?SERVICE_HOST_BIND}
      port = ${?PORT}
      port = 7000
    }
  }
}
```

## Modify userService RestServer.scala to load userAliasService address from config 
Modify `userService/src/main/scala/com/rick/user/RestServer.scala` to load host and port to `userAliaService` remote actor from the config file.


#### userService/src/main/scala/com/rick/user/RestServer.scala - load host and port
```scala

object RestServer extends JsonSupport with App {

  val config = if (args.length > 0) {
    ConfigFactory.load(args(0))
  } else {
    ConfigFactory.load()
  }

  ....
  
  val bindingFuture = start(config)

  def start(config : Config): Future[ServerBinding] = {
    val bindConf = config.getConfig("bind-rest")
    val host = bindConf.getString("host") // read host
    val port = bindConf.getString("port") // read port
    println(s"Starting server at http://$host:$port/") 
    Http().bindAndHandle(route, host, port.toInt)
  }

```


## Create a docker-compose.yml file to create the servers/docker containers

#### docker-compose.yml
```yaml
version: '3'
services:
  user-alias-service:
    build: userAliasService
    ports:
     - "7000:7000"
  user-service:
    build: userService
    ports:
     - "8080:8080"
  redis:
    image: "redis:alpine"

```




## Source code 
* [PR](https://github.com/RichardHightower/akka-ec2-example/pull/5)
* [Branch](https://github.com/RichardHightower/akka-ec2-example/tree/docker-compose)


## References
* [Docker Compose](https://docs.docker.com/compose/gettingstarted/)
* [Akka config](http://doc.akka.io/docs/akka/snapshot/scala/general/configuration.html)
* [Resolve Config Variables in Scala Config](https://stackoverflow.com/questions/43086926/how-to-read-environment-variables-in-typesafe-config-in-scala)
* [Dockerfile reference](https://docs.docker.com/engine/reference/builder/)
* [Typesafe Config documentation](https://github.com/typesafehub/config#optional-system-or-env-variable-overrides)
