`GUI` - graphical user interface - contains a user-friendly way to see continuously updating information about the player and in-game progression.

![image](https://user-images.githubusercontent.com/45391480/224817299-3b762e89-60c5-4cd6-9528-68b25fcea661.png)

# Properties

* `healthBar` - A `ProgressBar` type object that contains the information about the `Player`'s health
* `currencyLabel` - A `Label` type object that contains the information about the `Player`'s currency (gold).
* `XPLabel` - A `Label` type object that contains the information about the `Player`'s experience points.
* `currentAmmoLabel` - A `Label` type object that contains the information about the `Weapon`'s current ammo.
* `maxAmmoLabel` - A `Label` type object that contains the information about the `Weapon`'s max ammo.

# Methods

### _Ready()

`_Ready()` - This method is called when the node enters the scene tree for the first time. It initializes all properties.

### Initialize(Stats stats)

`Initialize(Stats stats)` - Initializes the player `Stats`, such as `health`, `currency `and others.

### ChangeCurrentHealth(float newHealthPoints)

`ChangeCurrentHealth(float newHealthPoints)` - Changes the value of the current health shown on screen.

### ChangeMaxHealth(float newHealthPoints)

`ChangeMaxHealth(float newHealthPoints)` - Changes the value of the maximum health shown on screen.

### ChangeCurrency(int newCurrency)

`ChangeCurrency(int newCurrency)` - Changes the value of the currency shown on screen.

### ChangeXP(int newXP)

`ChangeXP(int newXP)` - Changes the value of the XP shown on screen.

### ChangeCurrentAmmo(float newAmmo)

`ChangeCurrentAmmo(float newAmmo)` - Changes the value of the current ammo shown on screen.

### ChangeMaxAmmo(float newAmmo)

`ChangeMaxAmmo(float newAmmo)` - Changes the value of the maximum ammo shown on screen.

# References

* `Player` `Stats` source code: <https://github.com/Nekompiliuoja/Champions-of-the-Realm/blob/main/Scenes/Actors/Stats.cs>
