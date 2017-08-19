This picks up where [Setting up Akka and Scala with Gradle](https://github.com/RichardHightower/akka-ec2-example/wiki/Import-latest-Akka-into-gradle-project) left off. 

The tell method is described well in the Akka getting started guide [here](http://doc.akka.io/docs/akka/current/scala/guide/tutorial_5.html) and [here](http://doc.akka.io/docs/akka/current/scala/guide/tutorial_3.html).

The tell method of `ActorRef` allows you to implement a request/response sort of pattern. 
The tell method "Sends the specified message to this ActorRef, i.e. fire-and-forget semantics, including the sender reference if possible." ([akka docs on tell](http://doc.akka.io/api/akka/current/akka/actor/ActorRef.html)).

Actors have a sender. 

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

The maps `userIdToResponseMap` and `userAliasMap` are placeholders for our UserTagService and the ability to create aliases. Notice that `receive` uses `sender` in the `case UserId`. The `case UserId` uses the map `userIdToResponseMap` to look up the test responses (which at this point is just one response).

 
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
