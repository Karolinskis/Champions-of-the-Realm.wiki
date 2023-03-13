There will be various types of weapons in the game.

# Melee
Melee is a class that extends the Weapon class. It is designed to handle the behavior of melee weapons, such as swords or daggers. Melee weapons are typically close-range and deal high damage, but require the player to be in close proximity to enemies.

## Properties
* `isDelivered`: A boolean flag indicating whether the weapon has already delivered damage to an object.
* `cooldownTimer`: A `Timer` object which keeps track of the cool down time for the weapon.
* `collisionShape`: An `Area2D` object which represents the hit-box for the weapon.

## Methods
* `_Ready()`: A method which is called when the node enters the scene for the first time. It initializes the `collisionShape` and `cooldownTimer` properties.
* `CanAttack()`: A method which checks if the weapon is currently off cool-down and can be used.
* `Idle()`: A virtual method which can be overridden to define behavior when the player is not attacking.
* `Attack()`: A virtual method which can be overridden to define behavior when the player initiates an attack.
* `Deliver()`: A virtual method which can be overridden to deliver damage to an object that was hit by the weapon.
* `Walking()`: A virtual method which can be overridden to define behavior when the player is moving.
* `Area2dBodyEntered()`: A method which is called when the weapon's `collisionShape` enters the collision area of another object. It checks if the object is an `Actor` with a different team than the player and delivers damage to it if appropriate.
* `StartCooldown()`: A method which starts the cool-down timer for the weapon.
* `CooldownTimerTimeout()`: A method which starts the cooldown timer for the weapon.
* `CooldownTimerTimeout()`: A method which is called when the `cooldownTimer` reaches zero. It resets the `isDelivered` flag and re-enables the wepaon's `collisionShape`.

## Usage
To use the Melee class in a Godot project, first create a new node and attach a script to it. In the script, extend the `Melee` class and override any of its methods as necessary to define the behavior of the weapon.

For example, to create a sword which deals damage when the player swings it, you could write:
```csharp
using Godot;
using System;

public class Sword : Melee
{
    // Override the Attack method to play a sound and initiate the attack animation
    public override void Attack()
    {
        GetNode<AudioStreamPlayer>("SwingSound").Play();
        GetNode<AudioStreamPlayer>("AnimationPlayer").Play("Swing");
    }

    // Override the Deliver method to create a particle effect and deal damage to the hit object
    public override void Deliver()
    {
        base.Deliver();
        GetNode<Particles2D>("HitParticles").Emmiting = true;
    }
}
```


# References
* Melee class source code: <https://github.com/Nekompiliuoja/Champions-of-the-Realm/blob/main/Scenes/Weapons/Melee/Melee.cs>