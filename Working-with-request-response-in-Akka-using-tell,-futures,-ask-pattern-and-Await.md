[Akka AWS EC2 Home](https://github.com/RichardHightower/akka-ec2-example/wiki)
______

This picks up where [Setting up Akka and Scala with Gradle](https://github.com/RichardHightower/akka-ec2-example/wiki/Import-latest-Akka-into-gradle-project) left off. 

The tell method is described well in the Akka getting started guide [here](http://doc.akka.io/docs/akka/current/scala/guide/tutorial_5.html) and [here](http://doc.akka.io/docs/akka/current/scala/guide/tutorial_3.html).

The tell method of `ActorRef` allows you to implement a request/response sort of pattern. 
The tell method "Sends the specified message to this ActorRef, i.e. fire-and-forget semantics, including the sender reference if possible." ([akka docs on tell](http://doc.akka.io/api/akka/current/akka/actor/ActorRef.html)).

Actors have a `sender`. A `sender` is a reference sender Actor of the last received message. It is who sent the message. It allows an `Actor` to respond. We will use it in `UserAliasActor` to send a `response`. 

#### Modify UserAliasActor to use sender to send message.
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

  /**  Map that holds mappings to response data from user id. */
  val userIdToResponseMap : Map[String, UserResponse] = Map(
    ("1234", UserResponse("ABC", Seq()))
  )

  /**  Map that holds mappings to userId from userAlias. */
  val userAliasMap : Map[String, String] = Map(
    ("ABC", "1234")
  )

  def receive = {
    //Grab the sender (for tell and ask), and send a response from the map.
    // sender refers to actor who sent the message.
    case UserId(userId) =>
     sender ! userIdToResponseMap(userId)

    case UserAlias(userAlias) =>
      sender ! userIdToResponseMap(userAliasMap(userAlias))
  }
}

```

The maps `userIdToResponseMap` and `userAliasMap` are placeholders for our `UserTagService` and the ability to create aliases. Notice that `receive` uses `sender` in the `case UserId`. The `case UserId` uses the map `userIdToResponseMap` to look up the test responses (which at this point is just one response).

 
To send a request message and get a response we will either use `ask` or `tell`. 
Here is an example of using `tell` from a test. 

### Updated test that uses actorRef.tell
```scala
package com.rick.user

import akka.actor.{ActorRef, ActorSystem}
import akka.testkit.{TestKit, TestProbe}
import org.scalatest.{BeforeAndAfterAll, FlatSpecLike, Matchers}

import scala.concurrent.duration._
import scala.language.postfixOps


class UserAliasActorSpec(_system: ActorSystem)
  extends TestKit(_system)
    with Matchers
    with FlatSpecLike
    with BeforeAndAfterAll {


  def this() = this(ActorSystem("UserService"))

  override def afterAll: Unit = {
    shutdown(system)
  }

  "A User Service" should """respond with an
    empty set of tags and alias 'ABC' for user id '1234'""" in {

    val testProbe = TestProbe() //mocks an actor
    val responseActor = testProbe.ref //response actor
    val userAliasActorRef: ActorRef = UserAliasActor(system)

    // Pass the UserId 1234 and expect UserResponse ("ABC", empty)
    userAliasActorRef.tell(UserId("1234"), responseActor)

    // Expects an async response in 500 millis.
    testProbe.expectMsg(500 millis, UserResponse("ABC", Seq.empty[String]))

  }


}
```

The `TestProbe` is used to create mock actor refs. 
The call to `tell` (`userAliasActorRef.tell(UserId("1234"), responseActor)`) passes the actor created by `testProbe`. You use `testProbe.expectMsg...` to expect results in a certain amount of time. 

## Using Await, Future, and the ask pattern. 

To send a message you use '!'. To send a message and get a response, you use '?'. 
This is called the ***ask pattern*** (see [ask pattern example](https://alvinalexander.com/scala/scala-akka-actors-ask-examples-future-await-timeout-result) and [Akka Futures](http://doc.akka.io/docs/akka/current/scala/futures.html) in the Akka getting started guide). 

To enable the ask pattern we will need to import some packages as follows:

### Updated UserAliasActorSpec test that uses ask pattern, Future, Await, etc.
```scala
import akka.actor.{ActorRef, ActorSystem}

//Import ask pattern
import akka.pattern.ask
import akka.testkit.{TestKit, TestProbe}
//Timeout needed for ask pattern
import akka.util.Timeout

//Import scala test see http://www.scalatest.org/user_guide/using_matchers
import org.scalatest._

import scala.concurrent.duration._

//Import Future and Await
import scala.concurrent.{Await, Future}

//Enable Scala postfix operations 
import scala.language.postfixOps
```

This actually makes our test a bit cleaner than using the `TestProbe`.

#### UserAliasActorSpec using await pattern 
```scala 

  "A User Service" should
    """respond with an
    empty set of tags and alias 'ABC' for user alias 'ABC'""" in {

    val userAliasActorRef: ActorRef = UserAliasActor(system)

    // Pass the UserAlias ABC and expect UserResponse ("ABC", empty)

    //Use ask pattern
    val future = userAliasActorRef ? UserAlias("ABC")
    //Convert Future[Any] to Future[UserResponse]
    val responseFuture: Future[UserResponse] = future.mapTo[UserResponse]

    // Expects an async response in 500 millis of UserResponse ("ABC", empty)
    val result = Await.result(responseFuture, 500 millis)
    result.tags should be('empty)
    result.userAlias should equal("ABC")

  }

```

Notice that we use the ask pattern `val future = userAliasActorRef ? UserAlias("ABC")` which begets a `Future`.
Then we use the `Future` to create a result (`UserResponse`) by using the `Await.result(future)`. Once we do that we can use the [Scala Test DSL](http://www.scalatest.org/user_guide/using_matchers) to write nice tests like `result.tags should be('empty)` and `result.userAlias should equal("ABC")`.

After you are done making the changes. Be sure to run the build. 

#### Run the build 
```sh
$ gradle build

BUILD SUCCESSFUL in 10s
4 actionable tasks: 4 executed
~/github/akka-ec2-example/userService

```

## Complete code listings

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

  /** Map that holds mappings to response data from user id. */
  val userIdToResponseMap: Map[String, UserResponse] = Map(
    ("1234", UserResponse("ABC", Seq()))
  )

  /** Map that holds mappings to userId from userAlias. */
  val userAliasMap: Map[String, String] = Map(
    ("ABC", "1234")
  )

  def receive = {
    //Grab the sender (for tell and ask), and send a response from the map.
    // sender refers to the actor who sent the message.
    case UserId(userId) =>
      sender ! userIdToResponseMap(userId)

    case UserAlias(userAlias) =>
      sender ! userIdToResponseMap(userAliasMap(userAlias))
  }
}

```

#### UserAliasActorSpec.scala
```scala
package com.rick.user

import akka.actor.{ActorRef, ActorSystem}

//Import ask pattern
import akka.pattern.ask
import akka.testkit.{TestKit, TestProbe}
//Timeout needed for ask pattern
import akka.util.Timeout

//Import scala test see http://www.scalatest.org/user_guide/using_matchers
import org.scalatest._

import scala.concurrent.duration._

//Import Future and Await
import scala.concurrent.{Await, Future}

//Enable Scala postfix operations
import scala.language.postfixOps


class UserAliasActorSpec(_system: ActorSystem)
  extends TestKit(_system)
    with Matchers
    with FlatSpecLike
    with BeforeAndAfterAll {

  implicit val timeout = Timeout(5 seconds)

  def this() = this(ActorSystem("UserService"))

  override def afterAll: Unit = {
    shutdown(system)
  }

  "A User Service" should
    """respond with an
    empty set of tags and alias 'ABC' for user id '1234'""" in {

    val testProbe = TestProbe()
    //mocks an actor
    val responseActor = testProbe.ref
    //response actor
    val userAliasActorRef: ActorRef = UserAliasActor(system)

    // Pass the UserId 1234 and expect UserResponse ("ABC", empty)
    userAliasActorRef.tell(UserId("1234"), responseActor)

    // Expects an async response in 500 millis of UserResponse ("ABC", empty)
    testProbe.expectMsg(500 millis, UserResponse("ABC", Seq.empty[String]))

  }

  "A User Service" should
    """respond with an
    empty set of tags and alias 'ABC' for user alias 'ABC'""" in {

    val userAliasActorRef: ActorRef = UserAliasActor(system)

    // Pass the UserAlias ABC and expect UserResponse ("ABC", empty)

    //Use ask pattern
    val future = userAliasActorRef ? UserAlias("ABC")
    //Convert Future[Any] to Future[UserResponse]
    val responseFuture: Future[UserResponse] = future.mapTo[UserResponse]

    // Expects an async response in 500 millis of UserResponse ("ABC", empty)
    val result = Await.result(responseFuture, 500 millis)
    result.tags should be('empty)
    result.userAlias should equal("ABC")

  }

}
```

#### Model.scala
```scala
package com.rick.user

case class UserId(userId: String)

case class UserAlias(userAlias: String)

case class Tags(tags: Seq[String])

case class UserResponse(userAlias: String, tags: Seq[String])


```

## Source Code
The source code for this step is [here](https://github.com/RichardHightower/akka-ec2-example/tree/second-step-request-response-actor-tell-testprobe-ask-future-await).

#### References 
* Previous tutorial [Setting up Akka and Scala with Gradle](https://github.com/RichardHightower/akka-ec2-example/wiki/Import-latest-Akka-into-gradle-project).
* [Tell method description in Akka Getting Started Guide](http://doc.akka.io/docs/akka/current/scala/guide/tutorial_5.html) and [here](http://doc.akka.io/docs/akka/current/scala/guide/tutorial_3.html)
* [Akka Training](http://cloudurable.com/akka-training/index.html)
* [Akka Getting Started](http://doc.akka.io/docs/akka/current/scala/guide/index.html)
* [Akka ActorRef docs on tell](http://doc.akka.io/api/akka/current/akka/actor/ActorRef.html)
* [Ask pattern example](https://alvinalexander.com/scala/scala-akka-actors-ask-examples-future-await-timeout-result)
* [Akka Futures](http://doc.akka.io/docs/akka/current/scala/futures.html) are covered the Akka getting started guide). 
* [Scala Test DSL](http://www.scalatest.org/user_guide/using_matchers)

 
 
