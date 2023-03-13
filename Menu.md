`Menu` - user interface which allows the user to start a new game, load an existing one or change settings.

# Properties

* `settingsScene` - A `PackedScene` type object that contains the `Settings` scene which allows the user to change games settings.

# Methods

### _Ready()

`_Ready()` - This method is called when the node enters the scene tree for the first time. It initializes all properties.

### ButtonStartNewPressed()

`ButtonStartNewPressed()` - used for starting a new game when user presses `Start new game` button.

### ButtonLoadPressed()

`ButtonLoadPressed()` - loads an existing game when user presses `Load game` button.

### ButtonSettingsPressed()

`ButtonSettingsPressed()` - loads scene `settingsScene` that allows the user to change games settings such as audio or resolution when user presses `Settings` button.

### ButtonQuitPressed()

`ButtonQuitPressed()` - exits the game when button `Quit` is pressed.

# References

* Settings source code: <https://github.com/Nekompiliuoja/Champions-of-the-Realm/blob/main/Scenes/UI/Menus/Settings/Settings.cs>




