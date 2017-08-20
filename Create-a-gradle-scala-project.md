[Akka AWS EC2 Home](https://github.com/RichardHightower/akka-ec2-example/wiki)
______

We found this guide on the Gradle documentation page: [Building Scala libs in Gradle](https://guides.gradle.org/building-scala-libraries/).

Before I get started. I want to make sure I have a recent copy of Gradle so what we are doing matches the documentation. 

#### Update Gradle 
```sh
brew update && brew install gradle
brew link --overwrite gradle
``` 

I use brew but you can use [scoop](http://scoop.sh/), [sdk man](http://sdkman.io/), [brew](https://brew.sh/), apt-get, yum or [install gradle manually](https://gradle.org/install/). 

#### Verify Correct Gradle
```sh
$ gradle -version

------------------------------------------------------------
Gradle 4.1
------------------------------------------------------------

Build time:   2017-08-07 14:38:48 UTC
Revision:     941559e020f6c357ebb08d5c67acdb858a3defc2

Groovy:       2.4.11
Ant:          Apache Ant(TM) version 1.9.6 compiled on June 29 2015
JVM:          1.8.0_144 (Oracle Corporation 25.144-b01)
OS:           Mac OS X 10.12 x86_64

```

### Optional Updates
You could update java, scala and grade too. 
```sh
brew install scala
brew link --overwrite scala
brew install groovy
brew link --overwrite groovy
brew cask install java
```

## Create gradle project that uses scala plugin 
Note I changed my bash prompt to show current working dir. 

Now use let's create a new gradle project that uses the [scala plugin](https://docs.gradle.org/current/userguide/build_init_plugin.html#sec:scalalibrary_).

#### Create the working dir and or init git dir. 
```sh
~/
$ cd ~/github/akka-ec2-example/ # or mkdir -p ~/github/akka-ec2-example/ then cd
~/github/akka-ec2-example
$ pwd
/Users/rick/github/akka-ec2-example
~/github/akka-ec2-example
```

#### Create userService child project under akka-ec2-example
```sh
$ mkdir userService 
~/github/akka-ec2-example
$ cd userService/
~/github/akka-ec2-example/userService

```

#### Run gradle init to create scala lib 
```sh 
$ gradle init --type scala-library


Starting a Gradle Daemon (subsequent builds will be faster)

BUILD SUCCESSFUL in 2s

```

It generates some sample Scala files (test and class which you can delete later).  

#### Now run the gradle build 
```sh
~/github/akka-ec2-example/userService
$ ./gradlew build
Downloading https://services.gradle.org/distributions/gradle-4.1-bin.zip
................................................................
...
Download https://jcenter.bintray.com/org/scala-lang/scala-compiler/2.11.8/scala-compiler-2.11.8.pom
Download https://jcenter.bintray.com/org/scala-lang/modules/scala-xml_2.11/1.0.4/scala-xml_2.11-1.0.4.pom
Download https://jcenter.bintray.com/org/scala-lang/scala-compiler/2.11.8/scala-compiler-2.11.8.jar
Download https://jcenter.bintray.com/org/scala-lang/modules/scala-xml_2.11/1.0.4/scala-xml_2.11-1.0.4.jar
Download https://jcenter.bintray.com/com/typesafe/zinc/zinc/0.3.15/zinc-0.3.15.pom
Download https://jcenter.bintray.com/com/typesafe/sbt/compiler-interface/0.13.15/compiler-interface-0.13.15.pom
...

> Task :compileScala
Pruning sources from previous analysis, due to incompatible CompileSetup.

Download https://jcenter.bintray.com/org/scalatest/scalatest_2.11/3.0.3/scalatest_2.11-3.0.3.pom
...

> Task :compileTestScala
Pruning sources from previous analysis, due to incompatible CompileSetup.

Download https://jcenter.bintray.com/org/scala-lang/modules/scala-xml_2.11/1.0.6/scala-xml_2.11-1.0.6.pom
Download https://jcenter.bintray.com/org/scala-lang/modules/scala-xml_2.11/1.0.6/scala-xml_2.11-1.0.6.jar

BUILD SUCCESSFUL in 47s
4 actionable tasks: 4 executed
~/github/akka-ec2-example/userService

```


At this point, if you are using IDEA, you should be able to import this project into IDEA and run the `LibrarySuite` test. 



## References 
* [Scala Gradle Plugin](https://docs.gradle.org/current/userguide/scala_plugin.html)
* [Gradle Scala Init Process](https://guides.gradle.org/building-scala-libraries/)
* [Akka Training](http://cloudurable.com/akka-training/index.html)
* [Akka Getting Started](http://doc.akka.io/docs/akka/current/scala/guide/index.html)



