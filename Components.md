A `Component` describes an `Entity`'s property.
A `Component` is simply a `case class` extending the `Component` trait:

```scala
case class Position(x: Double, y: Double) extends Component
```

Once you have a `Component` you can add it to an `Entity` by writing:
```scala
import dev.atedeg.ecscala.given
case class Position(x: Double, y: Double) extends Component

object Main extends App with ECScalaDSL {
  val world = World()
  val addedEntity = world hasAn entity withComponent Position(1, 1)
  // or addedEntity addComponent Position(1, 1)
  // or addedEntity += Position(1, 1)
}
```

To add more components at once you can write:
```scala
case class Position(x: Double, y: Double) extends Component
case class Velocity(vx: Double, vy: Double) extends Component

object Main extends App with ECScalaDSL {
  val world = World()
  val addedEntity = world hasAn entity withComponents (Position(1, 1) &: Velocity(1, 1))
}
```

The `&:` is used to build a `CList` (_i.e._ a list of `Component`s). To learn more about `CList`s, read [here](CList).

