`Menu` - user interface which allows the user to start a new game, load an existing one or change settings.

![image](https://user-images.githubusercontent.com/55763781/224837197-f73e3216-b20e-42ea-9f72-55a65c22fd70.png)

# Properties

* `settingsScene` - A `PackedScene` type object that contains the `Settings` scene.

# Methods

### _Ready()

`_Ready()` - This method is called when the node enters the scene tree for the first time. It initializes all properties.

### ButtonStartNewPressed()

`ButtonStartNewPressed()` - used for starting a new game when user presses `Start new game` button.

### ButtonLoadPressed()

`ButtonLoadPressed()` - loads an existing game when user presses `Load game` button.

### ButtonSettingsPressed()

`ButtonSettingsPressed()` - loads scene `Settings` upon pressing `Settings` button.

### ButtonQuitPressed()

`ButtonQuitPressed()` - exits the game upon pressing `Quit` button.

# Inheritance

The `MainMenu` class is a derived class of the `Control` class from Godot game engine.


# References

* Settings source code: <https://github.com/Nekompiliuoja/Champions-of-the-Realm/blob/main/Scenes/UI/Menus/Settings/Settings.cs>




