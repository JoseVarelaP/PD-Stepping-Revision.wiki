Locations in Stepping Revision since Sep. 3, 2018 are now automated, allowing for anyone to put their stages and instantly play them.

To add one, simply create a stage, or convert one into a MilkShape 3D ASCII format. After that's done, you need to separate the material. Doing this is simple, simply copy all the contents of the "Materials" section and put them in a new file.

![Copying the Materials section to another file](copyingmat.png)



When saving, you need to keep in mind the following question: Does the model support lighting for a day/night cycle?

If not, then you must name the material name `main_material.txt`.

But if it's true, then name the day and night materials accordingly to `day_material.txt` and `night_material.txt`.

To ensure the game knows when to load these materials, you should create a file called `ModelConfig.cfg` and create the following line:

```python
# Set to true if the location is able to change the lighting from day to night.
# if not, material must be set to "main_material.txt"
# if yes, materials must be set to "day_material.txt" and "night_material.txt"
AbleToChangeLight=false
```

And as a last step, create another file called `LocationName.nam` and type the name of the stage.

And with that, you're able to play the stage on Stepping Revision, you just need to select it from the Theme options.

### Complete list of commands for ModelConfig

```python
# Here you'll find all the settings currently available for the location.
# Any can be skipped. Can be in any order.

# Set to true if the location is able to change the lighting from day to night.
# if not, material must be set to "main_material.txt"
# if yes, materials must be set to "day_material.txt" and "night_material.txt"
AbleToChangeLight=false

# X Offset of the stage.
StageXOffset=0

# Y Offset of the stage.
StageYOffset=0

# Sets the zoom of the stage.
StageZoom=1

# Sets the ammount of cameras available for the stage. Default is 5.
# Instances where only 1 camera is needed are also acceptable.
NumCameras=5
```

