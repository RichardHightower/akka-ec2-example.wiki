The goal of the tutorial was to set up some Akka microservices in AWS. The real emphasis is on 
Let's review what we have done so far. First, we set up a [gradle project for Scala](https://github.com/RichardHightower/akka-ec2-example/wiki/Create-a-gradle-scala-project). We made sure we had a recent version of Scala, gradle and the JDK installed. We used gradle init to create the project. We compiled it.
Second, we imported the [relevant Akka libs and created an Actor](https://github.com/RichardHightower/akka-ec2-example/wiki/Import-latest-Akka-into-gradle-project). We created a simple test to test our Akka actor.  Third, we delved into [Akka Actor tell, ***Scala Futures***, working with the ***Akka ask pattern***, i.e., Actor request/reply](https://github.com/RichardHightower/akka-ec2-example/wiki/Working-with-request-response-in-Akka-using-tell,-futures,-ask-pattern-and-Await). Fourth, we [set up Akka Http with routes and Akka Http tests](https://github.com/RichardHightower/akka-ec2-example/wiki/Adding-Akka-HTTP). And lastly, fifth, we used Akka remoting. We changed our actor that our Akka HTTP front end was calling into a remote actor. This involved using [Akka remoting, setting up a gradle parent project with child projects, and using Akka config](https://github.com/RichardHightower/akka-ec2-example/wiki/Adding-Akka-Remoting). At this point, it is time to return to our original goal of the tutorial series, namely, use docker-compose, terraform and AWS to launch an Akka application to the cloud. 

Now we have arrived at setting up docker and docker-compose. But before we do that we need to turn our `userService` and our `userAliasService` into standalone applications with the [gradle application plugin](https://docs.gradle.org/current/userguide/application_plugin.html) and the [gradle distribution plugin](https://docs.gradle.org/current/userguide/distribution_plugin.html).

The ***gradle application plugin*** (with the gradle distribution plugin) creates an executable JVM application. It packages the application (TAR and/or ZIP). It also includes start up scripts for the application.

The start up script works with Unix (suitable for Linux, Mac OS X etc.) and Windows. The start script that is generated uses `JAVA_OPTS` environment variable to pass JVM specific settings (like system properties) to the application. 

The goal here is to package up the application with its start up script into a docker container. 

We will need to install the gradle application plugin with `apply plugin: 'application'`. Then, specify our main class `mainClassName = "com.rick.user.StartBoot"`. We can also pass JVM args which will get included in our script via `applicationDefaultJvmArgs = ["-Dlogging.file.location=/opt/logging/log4j.xml"]`. 

