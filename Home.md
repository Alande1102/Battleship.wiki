# **Battleship game SWE20001**

_Alex Anderson, James Young, Madhav Shenoy, Oscar Grimes_

## Overview of the gameplay:
Battleship is a strategy game for two players based on a gridded map. Players place their ships on their own grid without the other players knowledge. Turns alternate, in which each player guesses a square on the grid to ‘shoot’ at the other players ships. If the square a player guesses is the same as one of the other players ships the shot ‘hits’. Once each square the ship is on is ‘hit’ the ship is destroyed. The game ends when one player has destroyed the other players entire fleet of ships.

This game is primarily aimed at younger audiences but can be played by anyone and as specified primarily ages 7 and up. The games story is about two fleets and which one can defeat the other one first. The primary platform for this game was a in person board game but has been adapted digitally to be played on other digital platforms. For this project we will be focusing on a computer version of the game. The visual style involves a battle and war theme and the audio also reflects such atmosphere.


## Game screens and flow:

[Intro Screen](https://cdna.artstation.com/p/assets/images/images/015/507/696/large/charlie-managhan-splashscreen.jpg?1548620013)  
![Intro Splash](https://cdna.artstation.com/p/assets/images/images/015/507/696/large/charlie-managhan-splashscreen.jpg?1548620013)
This is the first screen the user will see when opening the game. To navigate past this screen the user can click anywhere on the screen.

**The Menu**
![BattleShip Menu](https://camo.githubusercontent.com/4d9db5073020b0c98ae2b61f6be87b63f5aeaeda/68747470733a2f2f64726976652e676f6f676c652e636f6d2f75633f69643d3169737973317936496c64356b6c463149376a5273733548446b70356d506b7855)
The Menu for the game will resemble this. The user will have the option of playing a new game, checking the current highscores, or accessing the options for the game.

**Game Options**
![Game Options](https://img.itch.zone/aW1hZ2UvMjQ2NzY2LzExNzg5ODkucG5n/original/gcx6AG.png)
If the user accesses the options screen, this will be displayed. The user can change different volume levels and also change certain graphical options too. The 'Apply Changes' button will apply the changes and the 'Close Options Menu' button will return them to the Game Menu screen.

**In Game** <br>
![InGame](https://thetripclip.files.wordpress.com/2016/03/battleship-8.png?w=196&h=300)
When the user navigates to the game itself, they will see a screen resembling this. There will be an extra piece in our game however, called 'Destroyer', which occupies 2 spaces.

**High Scores**
![High Scores](https://www.mobygames.com/images/shots/l/755356-battleship-dos-screenshot-high-score-table.png)
<br>The High Scores page will be presented to the user after the game is finished. It will display different statistics from the game and rank them accordingly. The user can navigate back to the main menu by clicking the mouse or pressing any button.

## User Interface:
## User Interface:
**Menu**

The menu will be displayed when the game is first opened. It gives the user three options to either: Play, which will start a new game, High Score, which will display previous high scores and options, which allows the user to customise the game play. 

**Game Screen**

Once the game has begun the board will be displayed. The board is a grid that is 10x10 with numbers 1-10 vertically and the letter A-J horizontally. On this board the user is able to place 5 different ships, these ships must be placed vertically or horizontally, not diagonally. The 5 different boats are: a carrier which takes 5 spaces, a battleship which takes 4 spaces, a cruiser which takes 3 spaces, a submarine which takes 3 spaces and a destroyer which takes 2 spaces. After a player takes their turn a peg is placed on the board indicating whether they have hit or missed a ship. When a player hits a ship a red peg is placed and when a player misses a white peg is placed. The score is also displayed on this screen.

**High Scores**

This screen will display a simple table showing the name of the player, shots fired, hits, misses, percentage, shots left, date and time to give an overall ranking.

**Options**

This screen will allow the user to customise the game play. The options the user will be able to customise are: the music volume, the sfx volume, the user interface volume, the resolution and full screen. It has buttons at the bottom to allow the user to apply the changes and return to the menu.

## Gameplay:
This game requires two people, to play the game. The main objective of the game is to sink the all the ships of the opponent. Each player will have 5 ships somewhere on their board. When you start the game, each player places ships on the bottom grid.

The ships can only be placed vertically or horizontally. Diagonal placement of the ship is not allowed. Once the guesses begin, the players are not allowed to move their ships. The 5 ships are; 
	- Carrier (occupies 5 spaces)
	- Battleship (occupies 4 spaces)
	- Cruiser (occupies 3 spaces)
	- Submarine (occupies 3 spaces)
	- Destroyer (occupies 2 spaces)

Each player takes turns firing shots by calling out the grid coordinates, then the other player will have to say “hit” or “miss”. Red pegs will be places on the hit coordinates and white on the missed ones. Players must tell the opponent when a ship sinks. For example, if you call out D3 and your opponent does not have any ships located at D3, then the opponent will say “Miss” and you record the miss by placing a white flag at D3 on your board. 

When all of the squares of the ship have been hit, the player will yell “Hit and Sunk”, and place the red peg on top of the board to indicate a sunk ship. 

## Assets:
### **Sounds**
- Shoot
- Hit
- Miss
- Background music
- Button noise
- Score Sound

### **Graphical**
- Cruiser
- Battleship
- Aircraft Carrier
- Submarine
- Destroyer
- White Pin
- Red Pin
- Board
- Menu 
- Splash Screen
- Buttons
- Score

