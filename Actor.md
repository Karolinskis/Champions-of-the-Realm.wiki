`Actor` is a class for implementing basic actor functionality. This class inherits from `CharacterBody2D` and provides methods for handling received damage, knock-back, and death. `Actor` also has methods for getting and setting the actor`s team, as well as getting the actor`s velocity towards a certain location and rotating the actor towards a certain location.



## Properties
* `Stats` - A property of type `Stats` that gets and sets the actor's stats.
* `team` - A protected property of type `Team` that gets and sets the actor's team.
* `collisionShape` - A protected property of type `CollisionShape2D` that represents the actor's collision shape.
* `direction` - A private property of type `Vector2` that represents the actor's direction of movement.
* `knockBack` - A private property of type `vector2` that represents the actor's knock-back vector.

Every actor has these inherited properties
* `Health(float)`: The current health of the actor.
* `MaxHealth(float, default: 100.0f)`: The maximum health of the actor.
* `DamageMultiplier(float, default: 1.0f)`: A multiplier for the actor's damage output.
* `Armour(float, default:0.0f)`: The armor value of the actor, which reduces incoming damage.
* `Speed(float, default:300.0f)`: The speed of the actor.
* `Gold(int, default:0)`: The amount of gold the actor has.

## Mehods

### _Ready()
`_Ready()` - This method is called when the node is ready. It initializes the actor's `Stats`, `team`, and `collisionShape` properties.

### _Physicsprocess(delta)
`_PhysicsProcess(delta)` - This method is called every physics frame. It sets the actor's velocity based on its Stats and direction, and applies knock-back. It then calls `MoveAndSlide()` to move the actor.

### HandleHit(baseDamage, impactPosition)
`HandleHit(baseDamage, impactPosition)` - This method is called when the actor receives damage. It should be implemented in a derived class. It takes the amount of damage received and the position of the impact as arguments.

### Die()
`Die()` - This method is called when the actor dies. It should be implemented in a derived class.
`HandleKnockback(amount, impactPosition)` - This method is called when the actor receives knock-back. It sets the actor's `knockBack` vector based on the amount of knock-back received and the position of the impact.

### GetTeam()
`GetTeam()` - This method returns the actor's `team` property.

### VelocityToward(location)
`VelocityToward(location)` - This method returns the actor's velocity vector towards a certain location.

### RotateToward(location)
`RotateToward(location)` - This method for handling actor rotation towards a certain location.

### RotateTowardLerp(Vector2 location)
`RotateTowardLerp(Vector2 location)` - an old implementation for handling actor rotation towards a certain location.

## Inheritance
The `Actor` class is a derived class of the `CharacterBody2D` class in the Godot game engine.

## Usage
The `Stats` class is automaticaly inherited to the `Actor` class. You can access the stats of the actor using `GetNode<Stats>("Stats")` and set them accordingly.

For example, to set the actor's speed to `400.0f`, you could do the following:
```csharp
var stats = GetNode<Stats>("Stats");
stats.Speed = 400.0f;
```

It's also possible to expose the properties of the `Stats` class to the editor using the `Export` attribute. In the provided code, the `Health`, `MaxHealth`, `DamageMultiplier`, `Armour`, `Speed` and `Gold` properties re all exported, which allows you to modify their values directly in the editor.

# References
* Actor source code: <https://github.com/Nekompiliuoja/Champions-of-the-Realm/blob/main/Scenes/Actors/Actor.cs>
* Stats source code: <https://github.com/Nekompiliuoja/Champions-of-the-Realm/blob/main/Scenes/Actors/Stats.cs>