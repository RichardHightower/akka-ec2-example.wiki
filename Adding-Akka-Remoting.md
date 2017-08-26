We are going to use ***Akka Remoting***. We will make the `UserAliasActor` remote. 


Before we get too much further, let's break this project into 4 projects.

## Breaking the project up into four projects

We want the following projects:

1. userAliasService - Akka Remote Actor
1. userModel - Common data model (could also be called userAliasService model at this point)
1. userService - The project we started with that uses Akka HTTP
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

 




