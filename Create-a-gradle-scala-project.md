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
JVM:          1.8.0_121 (Oracle Corporation 25.121-b13)
OS:           Mac OS X 10.12 x86_64

```

### Optional Updates
You could update scala and grade too
```
brew install scala
brew link --overwrite scala
brew install groovy
brew link --overwrite groovy
brew cask install java
```

