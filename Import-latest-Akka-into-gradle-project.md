[Akka AWS EC2 Home](https://github.com/RichardHightower/akka-ec2-example/wiki)
______

This picks up where [creating a gradle scala project](https://github.com/RichardHightower/akka-ec2-example/wiki/Create-a-gradle-scala-project) left off. 

If you are new to Akka, you should spend a few hours and go through the [Akka Getting Started Guide](http://doc.akka.io/docs/akka/current/scala/guide/index.html).

In this section, we are going to import Akka into our gradle project. We will create a simple do nothing `UserAliasActor` and a `UserAliasActorSpec` test. 

First import the correct libs. Delete the sample files created with `gradle init` from the last tutorial. 

Modify the gradle build file as follows:

#### build.gradle (~/github/akka-ec2-example/userService/build.gradle)
```groovy
apply plugin: 'scala'

repositories {
    mavenCentral()
    jcenter()
}

ext {
    scalaVersion = "2.12"
    akkaVersion = "2.5.3"
}

dependencies {

    compile "org.scala-lang:scala-library:$scalaVersion"
    compile "com.typesafe.akka:akka-actor_$scalaVersion:$akkaVersion"
    compile "com.typesafe.akka:akka-testkit_$scalaVersion:$akkaVersion"
    testCompile "org.scalatest:scalatest_$scalaVersion:3.0.3"
}

```

Note we define the `scalaVersion`. Scala libs, unlike Java libs, often depend on a particular dot release of Scala. 

Now let's define some messages via case classes, an `UserAliasActor` and a test (`UserAliasActorSpec`).

The case classes are defined in Model.scala. The other classes are defined in their packages. 

#### Directory layout of project (~/github/akka-ec2-example/userService)
```sh
$ tree
.
├── build.gradle
├── gradlew
├── settings.gradle
└── src
    ├── main
    │   └── scala
    │       └── com
    │           └── rick
    │               └── user
    │                   ├── Model.scala
    │                   └── UserAliasActor.scala
    └── test
        └── scala
            └── com
                └── rick
                    └── user
                        └── UserAliasActorSpec.scala

```

The Model.scala class defines the Scala case classes that are the messages. 

#### Model.scala

```scala
package com.rick.user

case class UserId(userId: String)

case class UserAlias(userAlias: String)

case class Tags(tags: Seq[String])

case class UserResponse(userAlias: String, tags: Seq[String])
```

The actor is defined in `UserAliasActor` as follows:


#### UserAliasActor.scala 
```scala

package com.rick.user

import akka.actor.{Actor, ActorRef, ActorSystem, Props}

object UserAliasActor {
  def apply(system: ActorSystem): ActorRef = {
    system.actorOf(props())
  }

  def props(): Props = Props[UserAliasActor]
}

class UserAliasActor extends Actor {
  def receive = {
    case UserId(userId) =>
      println(s"$userId")
    case UserAlias(userAlias) =>
      println(s"$userAlias")
  }
}

```

Notice `UserAliasActor` handles two messages (`UserId`, and `UserAlias`) in the `receive` using the default matcher. It uses pattern matching against the case classes (see [Pattern matching: Matching on case classes](http://docs.scala-lang.org/tour/pattern-matching.html)).

The test defined in `UserAliasActorSpec` does not do much yet. This was more about importing the correct libs. 

#### UserAliasActorSpec
```scala
package com.rick.user

import akka.actor.{ActorRef, ActorSystem}
import akka.testkit.TestKit
import org.scalatest.{BeforeAndAfterAll, FlatSpecLike, Matchers}


class UserAliasActorSpec(_system: ActorSystem)
  extends TestKit(_system)
    with Matchers
    with FlatSpecLike
    with BeforeAndAfterAll {


  def this() = this(ActorSystem("UserService"))

  override def afterAll: Unit = {
    shutdown(system)
  }

  "A User Service" should "be able to handle messages" in {

    val userAliasActorRef: ActorRef = UserAliasActor(system)
    userAliasActorRef ! UserAlias("12345")
    userAliasActorRef ! UserId("12345")
  }


}
```

Now we have imported Akka and set up Scala to 2.12. We should be able to run our test. 
In the next step, we will make our test more like a test. 

Try running your test from the IDE (right click, select Run). 
Try buildging the project from the command line. 

#### Build project
```sh
$ gradle build

BUILD SUCCESSFUL in 1s
4 actionable tasks: 4 up-to-date

```

#### Source code
You can find the source code for the last two steps in [this branch](https://github.com/RichardHightower/akka-ec2-example/tree/first-step-gradle-setup-akka-import). 

## References 
* For Gradle `apply plugin: 'scala'` see [Scala Gradle Plugin](https://docs.gradle.org/current/userguide/scala_plugin.html)
* To see what Scala sample files were created see [Gradle Scala Init Process](https://guides.gradle.org/building-scala-libraries/)
* [Akka Training](http://cloudurable.com/akka-training/index.html)
* For an introduction to Akka see [Akka Getting Started](http://doc.akka.io/docs/akka/current/scala/guide/index.html)



