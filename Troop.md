The troop AI can be a friendly or an enemy to the player, depending on the AI's team.

The first troop AI model is an enemy. There will be several enemy classes, but for now there is only melee class.

The Melee class model looks like a skeleton of an ancient rogue nomad. There are basic animations for the character: idle stance, movement, attacking. Idle stance animations are intended for the moment when the enemy is standing still in one place. Movement animations consist of the following animations: moving left, right, down and up. Attacking animations consist of the following animations: attacking the player towards the enemy, attacking the player from the left and right sides.

Example of the idle stance:
![Enemy_Idle_Front](https://user-images.githubusercontent.com/35394740/224849733-0a5a542c-6840-466d-aca7-86c975210f5a.gif)
![Enemy_Idle_Back](https://user-images.githubusercontent.com/35394740/224849796-43aa49e7-29b8-47c5-b3a4-e1a924eb3765.gif)
![Enemy_Idle_Left](https://user-images.githubusercontent.com/35394740/224849816-a11e05d7-77ea-4161-b1cf-4c3a62909cb9.gif)
![Enemy_Idle_Right](https://user-images.githubusercontent.com/35394740/224849840-d391991a-d563-4429-b29d-bc6d76e5113b.gif)

Example of the movement animations:
![Enemy_Front_Walk](https://user-images.githubusercontent.com/35394740/224850004-3d5883d5-0cfa-476a-9a2e-2a2cc9485a48.gif)
![Enemy_Walk_Back](https://user-images.githubusercontent.com/35394740/224850041-dc015126-b123-4bf1-a8b9-16d5777164b5.gif)
![Enemy_Walk_Left](https://user-images.githubusercontent.com/35394740/224850057-521f1649-92d7-4514-89cd-2f36b48b3fdf.gif)
![Enemy_Walk_Right](https://user-images.githubusercontent.com/35394740/224850074-7d76cece-c22f-472b-9f48-736fe1b79d3d.gif)

Example of the attacking animations:
![Enemy_Front_Attack](https://user-images.githubusercontent.com/35394740/224850144-27604551-2614-4f74-99a7-43a81455e190.gif)
![Enemy_Back_Attack](https://user-images.githubusercontent.com/35394740/224850164-5cc64b3c-a513-4d06-81dd-c6fd1bd2af1f.gif)
![Enemy_Left_Attack](https://user-images.githubusercontent.com/35394740/224850186-f8db69a7-4792-40df-800e-86c883a720ae.gif)
![Enemy_attack_Right](https://user-images.githubusercontent.com/35394740/224850667-1a30875f-4974-4b79-9447-1d57940eae86.gif)


The Heavy class model looks like a soldier with full metal plate armor and an axe. There are basic animations for the character: idle stance, movement, attacking. Idle stance animations are intended for the moment when the enemy is standing still in one place. Movement animations consist of the following animations: moving left, right, down and up. Attacking animations consist of the following animations: attacking the player towards the enemy, attacking the player from the left and right sides.

Example of the idle stance:
![HeavyIdleFront1](https://user-images.githubusercontent.com/35394740/228005605-eac16396-1e1b-4ca9-b05e-ac39332abfc0.gif)
![HeavyIdleBack1](https://user-images.githubusercontent.com/35394740/228005970-09b818f5-18f1-429d-bcf3-1e257d5f8876.gif)
![HeavyIdleLeft1](https://user-images.githubusercontent.com/35394740/228006347-a79607d2-bca3-400a-958a-bfabaa6689b7.gif)
![HeavyIdleRight1](https://user-images.githubusercontent.com/35394740/228006615-3be14145-3662-4638-8c9e-33d27c0672b4.gif)

Example of the movement animations:
![HeavyWalkFront1](https://user-images.githubusercontent.com/35394740/228007149-724986bd-a7d6-45c7-a841-f85ba28a9553.gif)
![HeavyWalkBack1](https://user-images.githubusercontent.com/35394740/228007320-9ba86d3e-572a-4f4e-8d83-1515c1d64124.gif)
![HeavyWalkLeft1](https://user-images.githubusercontent.com/35394740/228007540-87ff1b7d-8cd6-4548-9b1a-4de44f3e57d0.gif)
![HeavyWalkRight1](https://user-images.githubusercontent.com/35394740/228007862-4766616c-f64b-4ce9-bb27-9867cd6b2972.gif)

Example of the attacking animations:
![HeavyAttackFront1](https://user-images.githubusercontent.com/35394740/228008391-c15e3d89-e8bc-4bcc-bf54-aa2f5f22c3c5.gif)
![HeavyAttackBack1](https://user-images.githubusercontent.com/35394740/228008594-60bad38b-c352-412c-bfa6-bd62b7c5f959.gif)
![HeavyAttackLeft1](https://user-images.githubusercontent.com/35394740/228008844-8be65f69-b725-4c13-bbe4-12224c483ef4.gif)
![HeavyAttackRight1](https://user-images.githubusercontent.com/35394740/228009003-8175717a-f14e-4065-97d7-8a7392cb23c7.gif)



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