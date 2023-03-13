_Currently there's only the Melee class, but later in development there will be Mage and Archer classes as well._

The `Player` class implements the functionality of a player character in the game. It extends the Actor class, and provides additional features specific to player characters such as input handling, movement and weapon management.

# Functionality
The `Player` class implements the following functionality:
* Movement control
* Weapon management
* Damage management
* Gold management

# Properties
* `swingDuration: float` - The duration of the attack swing animation.
* `reloadDuration: float` - The duration of the weapon reload animation.

# Signals
* `PlayerHealthChangedEventHandler(new Health: float)`- Signal emitted when the player's health changes. The new health value is passed as an argument.
* `PlayerGoldChangedEventHandler(newGold: int, oldGold: int)`- Signal emitted when the player's gold amount changes. The new and old gold amounts are passed as arguments.
* `DiedEventHandler()`- Signal emitted when the player dies.

# Fields
* `animationPlayer`- The `AnimationPlayer` node for playing player animations.
* `cameraTransform: RemoteTransform2D`- The `RemoteTransform2D` node for moving the camera with the player.
* `coinsSound: AudioStreamPlayer`- The `AudioStreamPlayer` node for playing a sound when the player collects coins.
* `movementDirection: Vector2`- The direction of the player's movement.
* `attackDirection: Vector2`- The direction of the player's attack.
* `globals: Globals`- The `Globals` node for global game settings.
* `WeaponsManager: WeaponsManager`- The `WeaponsManager` node for managing the player's weapons.

# Methods
* `_Ready()`- Initializes the `animationPlayer`, `WeaponsManager`, `cameraTransform`, `Stats` and `team` nodes.
* `_PhysicsProcess(delta: double)`- Handles player input, movement and attacking.
* `Die()`- Emits the `Died` signal and frees the player node.
* `GetGold(newGold: int)`- Adds given amount of gold to the player's current gold amount and emits the `PlayerGoldChanged` signal with the old and new gold amnounts as arguments.
* `SetGold(gold: int)`- Sets the player's gold amount to a given value and emits the `PlayerGoldChanged` signal with the old and new gold amounts as arguments.
* `RemoveGold(removeAmount: int)`- Removes a given amount of gold from the player's current gold amount and emits the `PlayerGoldChanged` signal with the old and new gold amounts as arguments.
* `CancelAttack()`- Cancels the player's current attack.
* `ChangeWeapon()`- Changes the player's current weapon.
* `PlayIdle()`- Plays the player's idle animation.
* `PlayWalking()`- Plays the player's walking animation.
* `PlayAttack()`- Plays the player's attack animation.

# References
* Player source code: <https://github.com/Nekompiliuoja/Champions-of-the-Realm/blob/main/Scenes/Actors/Player/Player.cs>
* Actor source code: <https://github.com/Nekompiliuoja/Champions-of-the-Realm/blob/main/Scenes/Actors/Actor.cs>
* WeaponManager source code: <https://github.com/Nekompiliuoja/Champions-of-the-Realm/blob/main/Scenes/Actors/Player/WeaponsManager.cs>
