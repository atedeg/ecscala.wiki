Welcome to the ECScala wiki!

ECScala is an ECS framework written in Scala, if you have no idea what ECS is, Skypjack's [ECS Back and Forth](https://skypjack.github.io/2019-02-14-ecs-baf-part-1/) blog posts are a great place to start!

### Getting started
To use ECScala in your project, you can add it to your `sbt` dependencies:
```scala
libraryDependencies += "dev.atedeg" %% "ecscala" % "0.1.0"
```

ECScala provides you the basic abstractions needed to implement the ECS architectural pattern:
* [[World and Entities]]
* [[Components]]
* [[Systems]]