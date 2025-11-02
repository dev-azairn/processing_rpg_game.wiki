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
- `sprites` PImage[]<br>
set of sprite animation frame
- `currentIndex`: int<br>
index of frame that is currently working
- `positionX`: int<br>
x-position of character  
- `positionY`: int<br>


Method:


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

Method

### Battle

# Support Class

## File Checker