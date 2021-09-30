A `World` is an Entities container. To create a `World` you can simply write:
```scala
object Main extends App with ECScalaDSL {
  val world = World()
}
```

Once you have a `World` you can add an `Entity` to it by:
```scala
object Main extends App with ECScalaDSL {
  val world = World()
  val addedEntity = world hasAn entity
  // or val addedEntity = world.createEntity()
}
```

Entities can also be removed from the `World` they belong to:
```scala
object Main extends App with ECScalaDSL {
  val world = World()
  val addedEntity = world hasAn entity
  remove addedEntity from world
  // or world removeEntity addedEntity
  // or world -= addedEntity
}
```

