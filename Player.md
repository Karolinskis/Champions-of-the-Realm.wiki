_Currently there's only the Melee class, but later in development there will be Mage and Archer classes as well._

The Melee class model looks like a medieval soldier. There are basic animations for the character: idle stance, movement, attacking. Idle stance animations are intended for the moment when the player is standing still in one place. Movement animations consist of the following animations: moving left, right, down and up. Attacking animations consist of the following animations: attacking the enemy towards the player, attacking the enemy from the left and right sides. 

Example of the idle stance animations:   
![Player_Idle_Front](https://user-images.githubusercontent.com/35394740/224848102-afb9e1e3-7fe3-4245-9bf2-2459d38c68ec.gif)
![Player_Idle_Back](https://user-images.githubusercontent.com/35394740/224848133-dbc07963-6e81-4c1b-8679-123f751e1bfa.gif)
![Player_Idle_Side_Left](https://user-images.githubusercontent.com/35394740/224848150-fa9c8f35-9213-4097-96ad-ffa240b64225.gif)
![Player_Idle_Side_Right](https://user-images.githubusercontent.com/35394740/224848177-fa22d84f-0529-4169-bfe5-cbf2ebb3348d.gif)

Example of the movement animations:  
![Main_Front_Walk](https://user-images.githubusercontent.com/35394740/224848320-54c518ff-94c9-402b-9bb7-a28117bd2a18.gif)
![Player_Back_Walk](https://user-images.githubusercontent.com/35394740/224848341-60f74e09-61ce-49e7-9dba-c69ab9f0a951.gif)
![Main_Left_Walk](https://user-images.githubusercontent.com/35394740/224848374-dc4215c8-d1ac-4127-bb2f-0b31e9f6c7ab.gif)
![Main_Right_Walk](https://user-images.githubusercontent.com/35394740/224848391-e6d8f0ea-5c16-4288-98d3-62b103ca33f7.gif)

Example of the attack animations:  
![Main_Attack_Front](https://user-images.githubusercontent.com/35394740/224848593-da3f69e3-4ba4-4fb1-87f1-07bc15f5d140.gif)
![Main_Back_Attack](https://user-images.githubusercontent.com/35394740/224848605-8aedbd30-49e2-47db-8913-bbd724f92536.gif)
![Main_Left_Attack](https://user-images.githubusercontent.com/35394740/224848631-fde8320c-effd-4caf-9920-600edc1c25d9.gif)
![Main_Attack_Right](https://user-images.githubusercontent.com/35394740/224848659-77e1b9da-5167-4754-ab49-0dc878036fce.gif)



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
