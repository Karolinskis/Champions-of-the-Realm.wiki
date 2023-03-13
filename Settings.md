`Settings` - interface which allows the user to change settings such as music and sound effect volume aswell as resolution settings.

![image](https://user-images.githubusercontent.com/55763781/224837470-58015976-626e-47b0-9da6-d084ffb22395.png)

# Properties

* `musicBus` - A `int` type variable that contains the index of the audio bus `Music`.
* `sfxBus` - A `int` type variable that contains the index of the audio bus `SFX`.
* `resolutionMenu` - A `OptionButton` type object that works as a dropdown menu which allows the selection of resolution.
* `Resolutions` - A `Dictionary<string,Vector2I>` type object that contains all the selectable resolutions.

# Methods

### _Ready()

`_Ready()` - This method is called when the node enters the scene tree for the first time. It initializes all properties.

### MusicToggled(bool buttonPressed)

`MusicToggled(bool buttonPressed)` - Method that allows the user mute/unmute audio bus `Music`.

### SfxToggled(bool buttonPressed)

`SfxToggled(bool buttonPressed)` - Method that allows the user mute/unmute audio bus `SFX`.

### MusicSliderVolumeChanged(double value)

`MusicSliderVolumeChanged(double value)` - Method that allows the user adjust the volume of audio bus `Music`.

### SfxSliderVolumeChanged(double value)

`SfxSliderVolumeChanged(double value)` - Method that allows the user adjust the volume of audio bus `SFX`.

### AddItems()

`AddItems()` - Method that adds resolution entries to `resolutionMenu` from `Dictionary` `Resolutions`.

### setStartResolution()

`setStartResolution()` - Selects the starting resolution from the `resolutionMenu`.

### ResolutionDropDownItemSelected(long index)

`ResolutionDropDownItemSelected(long index)` - Changes the window size to the selected resolution from `resolutionMenu`.

### ButtonBackPressed()

`ButtonBackPressed` - returns to the previous scene.

# Inheritance

The `Settings` class is a derived class of the `Control` class from Godot game engine.