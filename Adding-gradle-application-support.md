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

ext {
    mainClassName = "com.rick.user.RunServer"
}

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

