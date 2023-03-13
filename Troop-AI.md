The troop AI can be a friendly or an enemy to the player, depending on the AI's team.

# States
The AI is split in two three distinct States
```csharp
public enum State
{
	Idle = 0,	// Waits for next event
	Engage = 1,	// Engages the enemy
	Attack = 2	// Attacks the enemy
}
```
* __Idle__ state represents the default state of the character, where it is waiting for an event to trigger a state change.
* __Engage__ state represents the state where the character is moving towards the target enemy and trying to engage in combat.
* __Attack__ state represents the state where the character is executing an attack on the player.

# Detection Areas
![AI detection areas](https://i.imgur.com/Xqt5yFh.png)
The enemy AI is split in to two distinct areas called: `DetectionArea` and `AttackArea`.
These areas represent the detection and attack areas of the character, respectively.
* The outer circle is the detection zone where the character can detect nearby enemies.
* The inner circle is the attack zone where the character can execute attacks on enemies that are within range.

## Methods
### _Ready()
The `_Ready()` method is called when the node enters the scene tree for the first time. It initializes the parent and `detectionZone` and `attackZone` member variables.

### _PhysicsProcess()
The `_PhysicsProcess(double delta)` method is called every frame. It implements the logic of the AI character. It first checks the current state of the character using a switch statement. If the state is `Idle`, the method does nothing. If the state is `Engage`, the method moves the character towards the target enemy using the `RotateToward()` and `VelocityToward()` methods. If the state is `Attack`, the method calls the `Attack()` method of the parent actor.

### ChangeState()
The `ChangeState()` method changes the state of the character. It first checks if the new state is different from the current state. If it is not, the method does nothing. If it is, the method changes the current state and performs some actions depending on the new state. If the new state is `Idle`, the method sets the velocity of the parent actor to zero nd refreshes the dection zone. If the new state is `Attack`, the method sets the velocity of the parent actor to zero.

### RefreshDetectionZone()
The `RefreshDetectionZone()` method refreshes the detection zone of the character. It first disables monitoring of the detection zone and then enables it again.

### DetectionAreaBodyEntered()
The `DetectionAreaBodyEntered()` method is called when another actor enters the detection zone of the character. It checks if the entered actor is in the same team as the character and if the character is currently attacking or engaging an enemy. If both conditions are true, the method does nothing. If not, the method sets the entered actor as the target and changes the state to `Engage`.

### DetectionAreaBodyExited()
The `DetectionAreaBodyExited()` method is called when another actor exits the detection zone of the character. If the exited actor is the current target and the target is not null and the character is not queued for deletion, the method sets the target to null and changes the state to `Idle`.

### AttackAreaBodyEntered()
The `AttackAreaBodyEntered()` method is called when another actor enters the attack zone of the character. If the entered actor is not in the same team as the character and the character is not in the `Attack` state, the method sets the entered actor as the target and changes the state to `Attack`.

# References
* Melee AI source code: <https://github.com/Nekompiliuoja/Champions-of-the-Realm/blob/main/Scenes/Actors/Troops/MeleeAI.cs>