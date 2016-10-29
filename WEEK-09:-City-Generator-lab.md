### lab summary

### example: https://radiatoryang.itch.io/city-generator-demo?secret=ETjkgbxWFk0qpGpBwGjvByIKnU

You will build a "city generator".

* A "City" will be made of "Streets"
* Each "Street" is made of 2 rows of buildings flanking it on left and right sides, made by a StreetMaker
* A StreetMaker will have a random __% chance of making buildings, or a random __% chance of making more StreetMakers
* Every StreetMaker will self-destruct after X steps

### SAVE OFTEN! IT IS POSSIBLE FOR YOUR COMPUTER TO CRASH FROM TOO MANY OBJECTS

***

# make a "skyscraper" building model placeholder in Maya

* in Maya, make a Cube that is 5 x 5 x 5
* move the cube's pivot point to the CENTER OF ITS BOTTOM FACE (double-click on Move Tool button, click "Edit Pivot" in left sidebar)
* save in your project assets folder, bring into Unity

***

# prototype the StreetMaker

create a Sphere
* rename the Sphere to "StreetMaker"
* make it into a Prefab (drag it from Hierarchy tab into the Project tab)

translate the following pseudocode into C#, and put it on the sphere:

HINTS:
* [current position] = "transform.position"
* [current forward] = "transform.forward"
* [current right direction] = "transform.right"
* [current left direction] = ??? (HINT: something to do with current right direction...)
* [current rotation] = "transform.rotation"

<pre>
Streetmaker.cs:

declare a private var, of type int, called stepCount, starting at 0
declare a public var, of type Transform, called streetMakerPrefab (+ assign Prefab in inspector)
declare a public var, of type Transform, called buildingPrefab (+ assign Prefab in inspector)

UPDATE:
// MOVEMENT: always move forward, relative to the direction I am facing
set [current position] equal to: [current position] + [current forward direction] * 5f

// BUILDING GENERATION: usually instantiate buildings, but sometimes instantiate StreetMakers +/- 90 degrees
declare a float called "randomNumber", set it equal to a random float between 0f and 100f

if "randomNumber" is less than 90f, then:
	declare a Transform variable called "leftBuilding", and set equal to instantiated clone of buildingPrefab at [current position + current left direction * 5f] with rotation of [current rotation]
	set "leftBuilding"s localScale to a new vector3 (1f, [random number between 1f and 5f], 1f)
	declare a Transform variable called "rightBuilding", and set equal to instantiated clone of buildingPrefab at [current position + current right direction * 5f] with rotation of [current rotation]
	set "rightBuilding"s localScale to new vector3 (1f, [random number between 1f and 5f], 1f)
else:
	declare a float called "anotherRandom", set it equal to a random float between 0f and 100f
	if "anotherRandom" is less than 50f:
		... then instantiate a clone of streetMakerPrefab at [currentPosition] with an euler rotation (0, current Y euler angle - 90 degrees, 0)
	else:
		... then instantiate a clone of streetMakerPrefab at [currentPosition] with an euler rotation (0, current Y euler angle + 90 degrees, 0)

// SELF-DESTRUCTION: self-destruct this StreetMaker if it has made enough buildings OR there is a building in front of it
add 1 to "stepCount"
if ["stepCount" is greater than or equal to 15]
	... then destroy [this gameObject]
</pre>

* IMPORTANT: assign your prefab references!
* TEST TEST TEST! make sure it works!

***

# tune the prototype
* randomize the maximum amount of steps allowed (replace the "greater than 15" at end of pseudocode with: a variable you declare at the top, and then randomize that variable in in Start)
* tune the probability of creating more StreetMakers... what is too low, what is too high?
* randomize at least one aspect or variable?
* OPTIONAL: add a random chance to make 45 degree diagonal intersections instead of 90 degree intersections... how would you do that?

***

# art pass
* CAMERA ANGLE: move the camera view into the sky, and point it downwards, so we can look down on your whole city
* BUILDINGS: model 2 buildings in Maya; add random chance to Instantiate buildingA or buildingB (remember to move Pivot Point to the bottom of the building model)
* COLORS / TEXTURE: change all the default Unity colors, do NOT use default skybox and default Unity gray!

***

# usability pass
* add a Text UI element to name your randomized city: for example, "New Robert City"
* add a Text UI element that tells us we can press [R] to generate a new city
* add code to let us press [R] to regenerate a new city...

<pre>
SimpleRestart.cs

UPDATE
// IMPORTANT: in Unity editor, make sure you go to Window > Lighting, and uncheck the "Auto" checkbox at the bottom, or else your world will suddenly become dark each time you restart
// IMPORTANT: when you uncheck the "Auto" checkbox, that tells Unity not to automatically rebake lighting; you must manually click "Build Lighting" button yourself now
if user presses R on keyboard
	then load current scene again (hint: use Application.LoadLevel() and Application.loadedLevel !!!)
</pre>