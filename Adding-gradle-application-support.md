[Akka AWS EC2 Home](https://github.com/RichardHightower/akka-ec2-example/wiki)
______

As we prepare to use docker-compose, and terraform, we first need to be able to package our two microservices as standalone applications. We need an application distribution and some start up scripts. 

## Goals and what we have done so far
The goal of the tutorial was to set up some Akka microservices in AWS. The real emphasis is on 
Let's review what we have done so far. First, we set up a [gradle project for Scala](https://github.com/RichardHightower/akka-ec2-example/wiki/Create-a-gradle-scala-project). We made sure we had a recent version of Scala, gradle and the JDK installed. We used gradle init to create the project. We compiled it.
Second, we imported the [relevant Akka libs and created an Actor](https://github.com/RichardHightower/akka-ec2-example/wiki/Import-latest-Akka-into-gradle-project). We created a simple test to test our Akka actor.  Third, we delved into [Akka Actor tell, ***Scala Futures***, working with the ***Akka ask pattern***, i.e., Actor request/reply](https://github.com/RichardHightower/akka-ec2-example/wiki/Working-with-request-response-in-Akka-using-tell,-futures,-ask-pattern-and-Await). Fourth, we [set up Akka Http with routes and Akka Http tests](https://github.com/RichardHightower/akka-ec2-example/wiki/Adding-Akka-HTTP). And lastly, fifth, we used Akka remoting. We changed our actor that our Akka HTTP front end was calling into a remote actor. This involved using [Akka remoting, setting up a gradle parent project with child projects, and using Akka config](https://github.com/RichardHightower/akka-ec2-example/wiki/Adding-Akka-Remoting). At this point, it is time to return to our original goal of the tutorial series, namely, use docker-compose, terraform and AWS to launch an Akka application to the cloud. 

## Gradle Application plugin
Now we have arrived at setting up docker and docker-compose. But before we do that we need to turn our `userService` and our `userAliasService` into standalone applications with the [gradle application plugin](https://docs.gradle.org/current/userguide/application_plugin.html) and the [gradle distribution plugin](https://docs.gradle.org/current/userguide/distribution_plugin.html).

The ***gradle application plugin*** (with the gradle distribution plugin) creates an executable JVM application. It packages the application (TAR and/or ZIP). It also includes start up scripts for the application.

The start up script works with Unix (suitable for Linux, Mac OS X etc.) and Windows. The start script that is generated uses `JAVA_OPTS` environment variable to pass JVM specific settings (like system properties) to the application. 

The goal here is to package up the application with its start up script into a docker container. 

We will need to install the gradle application plugin with `apply plugin: 'application'` which will in turn use the distribution gradle plugin. Then, specify our main class `mainClassName = "com.rick.user.StartBoot"`. We can also pass JVM args which will get included in our script via `applicationDefaultJvmArgs = ["-Dlogging.file.location=/opt/logging/log4j.xml"]`. 

## Adding the gradle application plugin to userAliasService

Let's start with the `userAliasService` gradle build (~/github/akka-ec2-example/userAliasService/build.gradle).

Before we add the plugin, let's take a look at it. 

#### userAliasService/build.gradle - Before adding 
```java

apply plugin: 'scala'
repositories {
    mavenCentral()
    jcenter()
}

dependencies {

    compile "org.scala-lang:scala-library:$scalaVersion"
    compile "com.typesafe.akka:akka-actor_$scalaVersion:$akkaVersion"
    testCompile "org.scalatest:scalatest_$scalaVersion:3.0.3"
}
```

Recall that the `scalaVersion` and `akkaVersion` properties were defined in the parent gradle project (~/github/akka-ec2-example/build.gradle)

To `userAliasService/build.gradle` add `apply plugin: 'application'`. Then, specify our main class `mainClassName = "com.rick.user.RunServer"`. Recall that RunServer launches the remote actor. 

#### userAliasService/build.gradle - Adding application plugin
```java
apply plugin: 'scala'
apply plugin: 'application'

mainClassName = "com.rick.user.RunServer"

repositories {
    mavenCentral()
    jcenter()
}

dependencies {

    compile project(':userModel')

    //Added akka remote
    compile "com.typesafe.akka:akka-remote_$scalaVersion:$akkaVersion"

    compile "org.scala-lang:scala-library:$scalaVersion"
    compile "com.typesafe.akka:akka-actor_$scalaVersion:$akkaVersion"

    testCompile "com.typesafe.akka:akka-testkit_$scalaVersion:$akkaVersion"
    testCompile "org.scalatest:scalatest_$scalaVersion:3.0.3"
}

```

Now let's look at the new tasks that we have after installing the gradle application plugin by using `gradle tasks`.

#### Looking at new tasks (from ~/github/akka-ec2-example/userAliasService) 
```sh
$ gradle tasks

> Task :userAliasService:tasks

------------------------------------------------------------
All tasks runnable from project :userAliasService
------------------------------------------------------------

Application tasks
-----------------
run - Runs this project as a JVM application

...

Distribution tasks
------------------
assembleDist - Assembles the main distributions
distTar - Bundles the project as a distribution.
distZip - Bundles the project as a distribution.
installDist - Installs the project as a distribution as-is.

...
BUILD SUCCESSFUL in 1s
1 actionable task: 1 executed

```

We can now do the following with our project.

* run - Runs this project as a JVM application
* assembleDist - Assembles the main distributions
* distTar - Bundles the project as a distribution.
* distZip - Bundles the project as a distribution.
* installDist - Installs the project as a distribution as-is.

In short, we can create an application distribution. And, we can also run the application right from gradle. Up to this point, we have been running the two applications right from the IDE.

Let's run our application as follows:

```sh
~/github/akka-ec2-example/userAliasService

$ gradle run
Starting a Gradle Daemon (subsequent builds will be faster)

> Task :userAliasService:run
[INFO] [08/27/2017 12:31:37.793] [main] [akka.remote.Remoting] Starting remoting
[INFO] [08/27/2017 12:31:37.938] [main] [akka.remote.Remoting] Remoting started; listening on addresses :[akka.tcp://UserAliasServer@127.0.0.1:7000]
[INFO] [08/27/2017 12:31:37.940] [main] [akka.remote.Remoting] Remoting now listens on addresses: [akka.tcp://UserAliasServer@127.0.0.1:7000]
>>> Press ENTER to exit <<<
<===========--> 90% EXECUTING [23s]
> :userAliasService:run

```

Now let's add the application plugin to the `userService` application. 

#### userService/build.gradle
```
apply plugin: 'scala'

apply plugin: 'application'

mainClassName = "com.rick.user.RestServer"


repositories {
    mavenCentral()
    jcenter()
}

dependencies {


    compile project(':userModel')

    //Added akka http
    compile "com.typesafe.akka:akka-http_$scalaVersion:$akkaHttpVersion"
    compile "com.typesafe.akka:akka-stream_$scalaVersion:$akkaVersion"
    //JSON akka http support
    compile "com.typesafe.akka:akka-http-spray-json_$scalaVersion:$akkaHttpVersion"
    //Akka HTTP testing support
    testCompile "com.typesafe.akka:akka-http-testkit_$scalaVersion:$akkaHttpVersion"


    compile "org.scala-lang:scala-library:$scalaVersion"
    //Added akka remote
    compile "com.typesafe.akka:akka-remote_$scalaVersion:$akkaVersion"
    compile "com.typesafe.akka:akka-actor_$scalaVersion:$akkaVersion"
    compile "com.typesafe.akka:akka-testkit_$scalaVersion:$akkaVersion"
    testCompile "org.scalatest:scalatest_$scalaVersion:3.0.3"
}

```

Then let's run it. We will run it a bit differently.

#### Using installDir to run userService from generated script
```sh
$ cd userService/
~/github/akka-ec2-example/userService

$ gradle installDist 

BUILD SUCCESSFUL in 2s
7 actionable tasks: 2 executed, 5 up-to-date
~/github/akka-ec2-example/userService


$ find . -name "*.jar"
./build/install/userService/lib/aeron-client-1.2.5.jar
./build/install/userService/lib/aeron-driver-1.2.5.jar
./build/install/userService/lib/agrona-0.9.5.jar
...
./build/install/userService/lib/spray-json_2.12-1.3.3.jar
./build/install/userService/lib/ssl-config-core_2.12-0.2.1.jar
./build/install/userService/lib/userModel.jar
./build/install/userService/lib/userService.jar

# Run the generated script
$ build/install/userService/bin/userService

[INFO] [08/27/2017 12:44:51.369] [main] [akka.remote.Remoting] Starting remoting
[INFO] [08/27/2017 12:44:56.605] [main] [akka.remote.Remoting] Remoting started; listening on addresses :[akka.tcp://user-microservice@10.0.1.114:2552]
[INFO] [08/27/2017 12:44:56.606] [main] [akka.remote.Remoting] Remoting now listens on addresses: [akka.tcp://user-microservice@10.0.1.114:2552]
connecting to remote server akka.tcp://UserAliasServer@127.0.0.1:7000/user/userAlias
Server online at http://localhost:8080/
Press RETURN to stop...

```

Now that both `userService` and `userAliasService` are running, we can use curl to test them. 

## Testing server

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
{"userAlias":"ABC","tags":[]}`
```

## Conclusion

We are done with the goal of this one. We have used the gradle application plugin, and now we are ready to start using docker-compose and terraform. 

## A bit of clean up before we move on

Let's clean up our app a bit before dockerizing it or EC2-izing or any izing. 

### Add shutdown hook instead of "Hit enter"

Both start up methods for ***userService*** and ***userAliasService*** use the "hit enter when done". I regret this. 
Let's change those to use a SIGINT (kill -6, CTRL-C) shut down using `sys.addShutdownHook`.

#### Adding sys.addShutdownHook instead of hit enter to end app
#### ~/github/akka-ec2-example/userService/src/main/scala/com/rick/user/RestServer.scala
```scala
package com.rick.user

import akka.actor.ActorSystem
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
import akka.http.scaladsl.marshallers.sprayjson.SprayJsonSupport
import spray.json._

import scala.language.postfixOps

trait JsonSupport extends SprayJsonSupport with DefaultJsonProtocol {
  implicit val userIdFormat: RootJsonFormat[UserId] = jsonFormat1(UserId)
  implicit val userAliasFormat: RootJsonFormat[UserAlias] = jsonFormat1(UserAlias)
  implicit val userResponseFormat: RootJsonFormat[UserResponse] = jsonFormat2(UserResponse)
}

object RestServer extends JsonSupport with App {

  val config = if (args.length > 0) {
    ConfigFactory.load(args(0))
  } else {
    ConfigFactory.load()
  }


  implicit val system = ActorSystem("user-microservice", config)
  implicit val materializer = ActorMaterializer()

  //val userAliasActorRef: ActorRef = UserAliasActor(system)
  val userAliasUrl = config.getConfig("user-alias").getString("url")
  println(s"connecting to remote server $userAliasUrl")
  val userAliasActor = system.actorSelection(userAliasUrl)
  implicit val timeout = Timeout(5 seconds)


  // needed for the future flatMap/onComplete in the end
  implicit val executionContext: ExecutionContextExecutor = system.dispatcher

  val bindingFuture = start()

  println(s"Server online at http://localhost:8080/")

  sys.addShutdownHook({
    stop(bindingFuture)
  })
...
...
```

There is a little more work involved because it also shuts down the RestServer (unbinds it) cleanly. 


We do the same to `RunServer` of the `userAliasService` microservice. 

#### Adding sys.addShutdownHook to userAliasService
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


  sys.addShutdownHook({
    system.terminate()
  })

}
```

### Fix serialization warning.

We get this message/warning when running the apps. 

```
[akka.serialization.Serialization(akka://user-microservice)] Using the default Java serializer for class 
[com.rick.user.UserAlias] which is not recommended because of performance implications. 
Use another serializer or disable this warning using the setting 'akka.actor.warn-about-java-serializer-usage'
```
This looked like an easy fix. I would just pop in Kyro support and I would be off to the races. Except the Kyro support does not seem [to be compatible with this version of Akka](https://github.com/romix/akka-kryo-serialization/issues/121). The other built-in option is to use Protobuf support, but that would then require creating [Protobuf data definition files](http://doc.akka.io/japi/akka/2.4/akka/remote/serialization/ProtobufSerializer.html). I could write my own and use Jackson or Boon but that seems like a lot of work at this point and a bit of a rat hole. Let's put a pin in this one for now. 

I just disabled the warning for now. Writing a custom serializer or using Protobuf is a bit out of scope of this tutorial. 

#### Disable serialization warning. 
```
user-alias {
  url = "akka.tcp://UserAliasServer@127.0.0.1:7000/user/userAlias"
}

akka {
  actor {
    warn-about-java-serializer-usage=false
    provider = remote
  }
}
```

### Consistent directories and startup script names. 

I'd like the install dir and the script name to be consistent. 

#### Example of consistent naming
```sh
~/github/akka-ec2-example/userAliasService

$ gradle clean installDist

## Then to run it

$ ./build/install/app/bin/run.sh

## same in userService

$ cd ../userService/
$ gradle clean installDist
$ ./build/install/app/bin/run.sh
```

To do this I add the following `startScripts.applicationName` and `installDist.destinationDir` to `userService` and `userAliasService` gradle builds. 

#### build.gradle
```java
apply plugin: 'application'

mainClassName = "com.rick.user.RestServer"

startScripts {
    applicationName = 'run.sh'
}
installDist {
    destinationDir = file('build/install/app')
}
...
```

This should help with building AMIs and Docker images. 




## Source code for this tutorial

We sync up the [code with git](https://gist.github.com/RichardHightower/512e29d72bd69a7ff43289dbff0a4c2b).
The code is here in this [branch](https://github.com/RichardHightower/akka-ec2-example/tree/fourth-adding-gradle-application-plugin). You can see the [PR here](https://github.com/RichardHightower/akka-ec2-example/pull/3). 


## References
* [Shutdown hook thread](https://www.scala-lang.org/api/2.12.3/scala/sys/ShutdownHookThread.html)
* [akka onsite training](http://cloudurable.com/akka-training/index.html)
* [gradle application plugin](https://docs.gradle.org/current/userguide/application_plugin.html) 
* [gradle distribution plugin](https://docs.gradle.org/current/userguide/distribution_plugin.html)
* [Akka remote serialization](http://doc.akka.io/docs/akka/current/scala/serialization.html)
* [Kyro Akka Serialization problems](https://github.com/RichardHightower/akka-ec2-example/issues/2)
* [Kyro Akka Serialization problems](https://github.com/romix/akka-kryo-serialization/issues/121)
* [Kyro Akka Remoting Serialization](https://github.com/romix/akka-kryo-serialization)
* [Protobuf Akka Serializer](http://doc.akka.io/japi/akka/2.4/akka/remote/serialization/ProtobufSerializer.html)
* [Changing output dir and script name of gradle application](https://stackoverflow.com/questions/23734101/customize-gradle-script-for-custom-output-folder-and-exe-name)


