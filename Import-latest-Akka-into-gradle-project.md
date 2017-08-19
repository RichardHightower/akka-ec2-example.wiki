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

