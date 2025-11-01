# Documentation


# Main Class


## Sprite
The sprite player class from workshop


## Unit
Field: 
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