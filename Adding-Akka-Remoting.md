[Akka AWS EC2 Home](https://github.com/RichardHightower/akka-ec2-example/wiki)
______

This tutorial picks up where the last one left off. In the last step we added [Akka HTTP to our project](https://github.com/RichardHightower/akka-ec2-example/wiki/Adding-Akka-HTTP). 

Now, we are going to use ***Akka Remoting***. We will make the `UserAliasActor` a remote actor.
This will mean splitting the project up into three projects and having a parent gradle project. 
This also means importing the subprojects where needed and importing the Akka Remoting lib into our projects where needed.  


Before we get too much further, let's break this project into 4 projects.

## Breaking the project up into four projects

We want the following projects:

1. ***userAliasService*** - Akka Remote Actor
1. ***userModel*** - Common data model (could also be called userAliasService model at this point)
1. ***userService*** - The project we started with that uses Akka HTTP
1. A gradle parent project 


In the project root `~/github/akka-ec2-example` add the following directories, projects.
#### Breaking the project up 
```sh
$ mkdir userAliasService
$ cp userService/build.gradle userAliasService/
$ mkdir userModel 
$ cp userService/build.gradle userModel/
$ touch build.gradle 
$ touch settings.gradle
```

Edit `~/github/akka-ec2-example/settings.gradle`
#### settings.gradle -- Edit the file and add this
```sh
include 'userAliasService'
include 'userModel'
include 'userService'
```

At this point, you should be able to use gradle from the parent project. 

#### test gradle project
```sh
$ gradle clean 

BUILD SUCCESSFUL in 1s
3 actionable tasks: 1 executed, 2 up-to-date
```

Notice that three tasks ran on three projects. Your parent project should be importable to your IDE (I use IDEA). 

In the `userService` project move the `JsonSupport` trait out of `com/rick/user/Model.scala` and put it into `com/rick/user/RestServer.scala`.

Now move the model into the `userModel` project. 

#### Move Model.scala to userModel project
```sh
$ mkdir -p userModel/src/main/scala/com/rick/user/
$ mv userService/src/main/scala/com/rick/user/Model.scala \
> userModel/src/main/scala/com/rick/user/Model.scala
```

Edit `userService/build.gradle` and add the following dependency to the userModel project.

#### userService/build.gradle - Update userService gradle build to depend on userModel
```java
dependencies {

    compile project(':userModel')
    ...
}
```

At this point, you should be able to right click `RestServer.scala` and run it from the IDE (IDEA).
Be sure to hit the refresh all gradle projects button in IDEA. 


We can run this test from the IDE or we can start the server and run this. 

#### Send userId
```sh
curl -v -H "Content-Type: application/json" -X POST -d '{"userId":"1234"}' \
http://localhost:8080/tags
```
#### Send userAlias
```sh
curl -v -H "Content-Type: application/json" -X POST -d '{"userAlias":"ABC"}' \
http://localhost:8080/atags
```
#### Output
```javascript
{"userAlias":"ABC","tags":[]}
```

Next up let's move the Actor to the `userAliasServer` project. 

#### Move UserAliasActor.scala to userService project
```sh
$ mkdir -p userAliasService/src/main/scala/com/rick/user/
$ mv userService/src/main/scala/com/rick/user/UserAliasActor.scala \
 userAliasService/src/main/scala/com/rick/user/UserAliasActor.scala
```

Now update the projects to point model and user service. 

#### userService/build.gradle - Update userService gradle build to depend on userAliasService
```java
dependencies {

    compile project(':userModel')
    compile project(':userAliasService')
    ...
}
```

#### userAliasService/build.gradle - Update userAliasService gradle build to depend on userModel
```java
dependencies {

    compile project(':userModel')
    ...
}
```


At this point, you should be able to right click `RestServer.scala` and run it from the IDE (IDEA).
Be sure to hit the refresh all gradle projects button in IDEA. Notice that `userService` depends on `userModel` and `userAliasService`. Also, notice that `userAliasService` depends on `userModel`. 


We can run this test from the IDE or we can start the server and run this. 

#### Send userId
```sh
curl -v -H "Content-Type: application/json" -X POST -d '{"userId":"1234"}' \
http://localhost:8080/tags
```
#### Send userAlias
```sh
curl -v -H "Content-Type: application/json" -X POST -d '{"userAlias":"ABC"}' \
http://localhost:8080/atags
```
#### Output
```javascript
{"userAlias":"ABC","tags":[]}
```

## Using Akka remoting

At this point, we have four projects. We have a parent project and three children: `userModel`, `userAliasService` and `userService`. The `userAliasService` is being used as a lib. We want `userAliasService` to be a standalone project that runs in another process that we can attach to remotely.


### Config files
To enable Akka remoting, we need to create some akka config files. 

From ~/github/akka-ec2-example do the following to create config files. 
```
$ mkdir -p userService/src/main/resources 
$ mkdir -p userAliasService/src/main/resources 
$ touch  userAliasService/src/main/resources/user-alias-application.conf 
$ touch  userService/src/main/resources/application.conf 
```

Edit `userAliasService/src/main/resources/user-alias-application.conf`  as follows:

#### userAliasService/src/main/resources/user-alias-application.conf - Edit
```conf
akka {
  actor {
    provider = remote
  }
  remote {
    netty.tcp {
      hostname = "127.0.0.1"
      port = 7000
    }
  }
}
```

This enables remoting and binds the server to your localhost at port 7000. 


### Gradle builds need akka remote lib

Edit `userService/src/main/resources/application.conf`  as follows:

#### userService/src/main/resources/application.conf - Edit
```conf
user-alias {
  url="akka.tcp://UserAliasServer@127.0.0.1:7000/user/userAlias"
}

akka {
  actor {
    provider = remote
  }
}
```

We have to enable remoting and then we add a config setting to know where the userAlias actor is located. 

Note that `user-alias.url="akka.tcp://UserAliasServer@127.0.0.1:7000/user/userAlias"` is the URL and path to the remote actor. 

Akka remoting is in a lib so we need to modify the userService and userAliasService gradle build files as follows:

#### build.gradle (userService and userAliasService subprojects)
```
dependencies {
    //Added akka remote
    compile "com.typesafe.akka:akka-remote_$scalaVersion:$akkaVersion"

```

### Akka Remote Server for userAlias

Now we need to create an App object to startup the userAliasService as follows:

#### ~/github/akka-ec2-example/userAliasService/src/main/scala/com/rick/user/RunServer.scala
```scala 
package com.rick.user

import akka.actor.{ActorRef, ActorSystem}
import akka.stream.ActorMaterializer
import com.typesafe.config.ConfigFactory

import scala.concurrent.ExecutionContextExecutor
import scala.io.StdIn


object RunServer extends App {


  val config = if (args.length > 0) {
    ConfigFactory.load(args(0))
  } else {
    ConfigFactory.load("user-alias-application.conf")
  }

  implicit val system = ActorSystem("UserAliasServer", config)
  implicit val materializer = ActorMaterializer()


  // needed for the future flatMap/onComplete in the end
  implicit val executionContext: ExecutionContextExecutor = system.dispatcher

  val userAliasActorRef: ActorRef = UserAliasActor(system)


  println(">>> Press ENTER to exit <<<")
  StdIn.readLine()

}
```

The app will bind to port 7000 and host the userAlias actor out of this URL
`akka.tcp://UserAliasServer@127.0.0.1:7000/user/userAlias`.

### Using system.actorSelection to find the remote service 

Next we need to change `RestServer` to lookup an `ActorSelection` instead of creating an `ActorRef` to `UserAliasActor`. An `ActorSelection` is a view of a selection of an ActorSystem's tree of Actors. An `ActorSelection` can be more than one actor (or more than one actor ref), but in our case, we are only looking up one. Note that you an remove the gradle lib dependency on the `userAliasService` since now you will only need what is in `userModel`.

Here is the new `RestServer` that looks up the remote `userAliasService` using `system.actorSelection`.

```scala
package com.rick.user

import akka.actor.{Actor, ActorRef, ActorSelection, ActorSystem}
import akka.http.scaladsl.Http
import akka.http.scaladsl.Http.ServerBinding
import akka.http.scaladsl.server.Directives._
import akka.http.scaladsl.server.Route
import akka.stream.ActorMaterializer
import akka.util.Timeout
import com.typesafe.config.ConfigFactory

import scala.concurrent.{ExecutionContextExecutor, Future}
//Import ask pattern
import akka.pattern.ask

import scala.concurrent.duration._
import scala.io.StdIn

//Enable Scala postfix operations
import scala.language.postfixOps


import akka.http.scaladsl.marshallers.sprayjson.SprayJsonSupport
import spray.json._

trait JsonSupport extends SprayJsonSupport with DefaultJsonProtocol {
  implicit val userIdFormat: RootJsonFormat[UserId] = jsonFormat1(UserId)
  implicit val userAliasFormat: RootJsonFormat[UserAlias] = jsonFormat1(UserAlias)
  implicit val userResponseFormat: RootJsonFormat[UserResponse] = jsonFormat2(UserResponse)
}

object RestServer extends JsonSupport  with App {
  
  val config = if (args.length > 0) {
    ConfigFactory.load(args(0))
  } else {
    ConfigFactory.load()
  }


  implicit val system = ActorSystem("user-microservice", config)
  implicit val materializer = ActorMaterializer()

  //val userAliasActorRef: ActorRef = UserAliasActor(system) // BEFORE 

  val userAliasUrl = config.getConfig("user-alias").getString("url")
  println(s"connecting to remote server $userAliasUrl")
  //Looking up the remote service
  val userAliasActor = system.actorSelection(userAliasUrl)
  implicit val timeout = Timeout(5 seconds)


  // needed for the future flatMap/onComplete in the end
  implicit val executionContext: ExecutionContextExecutor = system.dispatcher

  val bindingFuture = start()

  println(s"Server online at http://localhost:8080/\nPress RETURN to stop...")
  StdIn.readLine() // let it run until user presses return

  stop(bindingFuture)



  def start(): Future[ServerBinding] = {
    Http().bindAndHandle(route, "localhost", 8080)
  }

  def stop(bindingFuture: Future[ServerBinding]): Unit = {
    bindingFuture
      .flatMap(_.unbind()) // trigger unbinding from the port
      .onComplete(_ => system.terminate()) // and shutdown when done
  }

  def route: Route = path("tags") {
    post {
      entity(as[UserId]) { userId =>
        val future = (userAliasActor ? userId).mapTo[UserResponse]
        onSuccess(future) { response: UserResponse =>
          complete(response)
        }
      }
    }
  } ~ path("atags") {
    post {
      entity(as[UserAlias]) { userAlias =>
        val future = (userAliasActor ? userAlias).mapTo[UserResponse]
        onSuccess(future) { response: UserResponse =>
          complete(response)
        }
      }
    }
  }

}

```

Other than using `system.actorSelection` the code is virtually unchanged. 


### Testing it all

To test it you will need to run `RunServer.scala` (akka-ec2-example/userAliasService/src/main/scala/com/rick/user/RunServer.scala) from the `userAliasService` project from the IDE and you will need to run `RestServer.scala` from the  `userService` 
(akka-ec2-example/userService/src/main/scala/com/rick/user/RestServer.scala). Then make some curl calls as follows:


#### Send userId
```sh
curl -v -H "Content-Type: application/json" -X POST -d '{"userId":"1234"}' \
http://localhost:8080/tags
```
#### Send userAlias
```sh
curl -v -H "Content-Type: application/json" -X POST -d '{"userAlias":"ABC"}' \
http://localhost:8080/atags
```
#### Output
```javascript
{"userAlias":"ABC","tags":[]}
```


## Source code. 
You can find the source code for adding Akka remoting here: [Github branch that has the changes](https://github.com/RichardHightower/akka-ec2-example/tree/third-step-adding-akka-remote). You can see the [PR here](https://github.com/RichardHightower/akka-ec2-example/pull/1).

 
## References 
* [Akka Training](http://cloudurable.com/akka-training/index.html)
* [Akka Remoting](http://doc.akka.io/docs/akka/snapshot/scala/remoting.html)
* [Gradle multi-project builds](https://docs.gradle.org/current/dsl/org.gradle.api.Project.html)



