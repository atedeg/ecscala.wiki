Welcome to the ECScala wiki!
ECScala is a Scala ECS framework. If you have no idea what ECS is, Wikipedia[Wikipedia](https://en.wikipedia.org/wiki/Entity_component_system) can be a great place to start! You can also read the excellent [ECS Back and Forth](https://skypjack.github.io/2019-02-14-ecs-baf-part-1/) blog posts by Skypjack.

### Getting started
To use ECScala in your project, you can add it to your `sbt` dependencies:
```scala
libraryDependencies += "dev.atedeg" %% "ecscala" % "0.1.0"
```

ECScala provides you the basic abstractions needed to implement the ECS architectural pattern:
* [[World and Entities]]
* [[Components]]
* [[Systems]]