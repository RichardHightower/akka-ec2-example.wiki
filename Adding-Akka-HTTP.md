[Akka AWS EC2 Home](https://github.com/RichardHightower/akka-ec2-example/wiki)
______

This tutorial picks up where the last one left off on [Akka request/response](https://github.com/RichardHightower/akka-ec2-example/wiki/Working-with-request-response-in-Akka-using-tell,-futures,-ask-pattern-and-Await).

The first step is to import the right libs into our gradle project as follows:

#### build.gradle 
```java
apply plugin: 'scala'

repositories {
    mavenCentral()
    jcenter()
}

ext {
    scalaVersion = "2.12"
    akkaVersion = "2.5.3"
    akkaHttpVersion = "10.0.9"
}

dependencies {

    //Added akka http
    compile "com.typesafe.akka:akka-http_$scalaVersion:$akkaHttpVersion"
    compile "com.typesafe.akka:akka-stream_$scalaVersion:$akkaVersion"
    //JSON akka http support
    compile "com.typesafe.akka:akka-http-spray-json_$scalaVersion:$akkaHttpVersion"
    //Akka HTTP testing support
    testCompile "com.typesafe.akka:akka-http-testkit_$scalaVersion:$akkaHttpVersion"


    compile "org.scala-lang:scala-library:$scalaVersion"
    compile "com.typesafe.akka:akka-actor_$scalaVersion:$akkaVersion"
    compile "com.typesafe.akka:akka-testkit_$scalaVersion:$akkaVersion"
    testCompile "org.scalatest:scalatest_$scalaVersion:3.0.3"
}
```

We defined a `akkaHttpVersion` property and then added these libs : `akka-http`, `akka-stream`, `akka-http-spray-json`, `akka-http-testkit` as follows:
 
#### build.gradle 
```java
//Added akka http
compile "com.typesafe.akka:akka-http_$scalaVersion:$akkaHttpVersion"
compile "com.typesafe.akka:akka-stream_$scalaVersion:$akkaVersion"
//JSON akka http support
compile "com.typesafe.akka:akka-http-spray-json_$scalaVersion:$akkaHttpVersion"
//Akka HTTP testing support
testCompile "com.typesafe.akka:akka-http-testkit_$scalaVersion:$akkaHttpVersion"
```

Use [Spray JSON](http://doc.akka.io/docs/akka-http/current/scala/http/common/json-support.html#akka-http-spray-json) to add JSON encoding and decoding as follows:

#### Model.scala 
```scala
import akka.http.scaladsl.marshallers.sprayjson.SprayJsonSupport
import spray.json._

trait JsonSupport extends SprayJsonSupport with DefaultJsonProtocol {
  implicit val userIdFormat = jsonFormat1(UserId)
  implicit val userAliasFormat = jsonFormat1(UserAlias)
  implicit val userResponseFormat = jsonFormat2(UserResponse)
}
```

Then you use the [Akka HTTP DSL](http://doc.akka.io/docs/akka-http/current/scala/http/routing-dsl/) to define routes to call the actor `UserAliasActor` we defined earlier. 

#### RestServer.scala - define a route 
```
  val userAliasActorRef: ActorRef = UserAliasActor(system)

  val route = path("tags") {
    post {
      entity(as[UserId]) { userId =>
        val future = (userAliasActorRef ? userId).mapTo[UserResponse]
        onSuccess(future) { response: UserResponse =>
          complete(response)
        }
      }
    }
  } ~ path("atags") {
    post {
      entity(as[UserAlias]) { userAlias =>
        val future = (userAliasActorRef ? userAlias).mapTo[UserResponse]
        onSuccess(future) { response: UserResponse =>
          complete(response)
        }
      }
    }
  }
```
We use the ***ask*** pattern to async call the `userAliasActor` and then send the `UserResponse`. 


## References 
* [Spray JSON support](http://doc.akka.io/docs/akka-http/current/scala/http/common/json-support.html#akka-http-spray-json)
* [Akka HTTP DSL](http://doc.akka.io/docs/akka-http/current/scala/http/routing-dsl/)
