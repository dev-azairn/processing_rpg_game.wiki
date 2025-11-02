# Documentation


# Main Class


## Sprite
The sprite player class from workshop
Attribute:
- `characterFolder`: StringDefine<br>
Define character data folder
- `characterAction`: Idle<br>
Define character's action
- `imageFileName`: String<br>
Define character's image name
- `fileExtension`: String
- `totalSize`: int<br>
number of frames of sprite action
- `sprites`: PImage[]<br>
set of sprite animation frame
- `isStop`: boolean<br>
- `isFlip`: boolean
- `isLoop`: boolean
- `currentIndex`: int<br>
index of frame that is currently working
- `posX`: int<br>
x-position of character  
- `posY`: int<br>
y-position of character

Method:
- `Sprite(String configFileName)`: constructor<br>
create a sprite from the [configFile]()
- `Sprite(String characterFolder, String characterAction, String fileExtension, int total)`: constructor<br>
create a sprite from file information
- `loadImageData()`: void<br>
load image to the `sprites` <br>
**Note!**: can be used on setup() only, for including the loadImage()
- `loadConfig(String configFileName)`: void<br>
parse the config information to the sprite folder and file's name information
- `render()`: void<br>
render the sprite animation frame on screen, displaying by calculating from center of sprite.
- `renderNext()`: void<br>
render the next frame
- `play()`: void<br>



## Unit
Attribute: 
- `name` : String
- `health`: float
- `atk`: float
- `defense`: float
- `xpos` : float
- `ypos` : float
- `width`: float
- `height` : float
- `idle`: Sprite
- `attack` : Sprite
- `skill` : Sprite
- `exSkill` : Sprite
- `death` : Sprite

Method:
- `Unit(String name, float health, float atk, float defense, float xpos, float ypos, float width, float height)`:
- `setXpos()`:
- `setYpos()`:
- `attach()`
- `speak()` if including DLC only

## Scene
abstract class to be redefine for each scene

abstract `renderGUI()`
### MainMenu
Start page when get accessed the game

### CharacterBrowser
Character choosing Page

Method:

### Battle
Battle simulation page

Method:

# Support Class

## FileManager
- manage the file by reading or folders in sketch and verify that the file is still appear for `Content` folder (optional for DLC folder).
- If the .pde file is found in the DLC folder, create a symbolic link to the project directory.