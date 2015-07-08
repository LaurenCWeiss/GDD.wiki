## Game Design
### Objective
The objective of this game is to expand the knowledge of early elementary school aged children in the areas of science, technology, engineering, and mathematics through a series of four mini games.

### Gameplay Mechanics
This game is a single player based game. The science mini game will allow the user to combine different chemicals and watch a chemical reaction occur on their screen. The technology mini game will allow the user to translate English language sentences, words, phrases, or numbers into binary through the use of a translator. The engineering mini game will challenge the user by generating a random circuit diagram and asking the user to make a light bulb light up by connecting wires to sources of energy and batteries. The math mini game will improve the knowledge of the user in math by giving him/her random flashcards that are math based.

### Level Design
There are four key components of this game, each with some sort of level within them. There is an individual section for each aspect of STEM; one section for science, one section for technology, one for engineering, and one for math. Each of these mini games will be set up differently. The science mini game will have different "levels" when it changes its set of beakers/flasks to a new set. The technology game will not have different levels. The engineering game will have different levels when it randomly generates a new circuit for the user to solve. The math game will have different levels when it creates new flashcards for the user. Note: These levels are randomly generated and have nothing to do with an increase in difficulty(for time's sake).

## Technical
### Scenes
* Main Menu - popup with characters and name of game
* STEM select - this is where the user selects which mini game they would like to play
* Gameplay - gameplay scene of science, technology, engineering, and math

### Controls/Input
* Science
  * Press and hold finger on screen to drag beakers/flasks
  * Restart button to generate a random set of beakers/flasks
* Technology
  * User presses finger and types what they would like to translate to binary
* Engineering
  * Drag finger across screen to create a wire
  * Connect wire to different batteries, power sources, amp meter, voltmeter, etc.
* Math
  * Press flashcard to see its answer
  * Swipe flashcard up to change to a new flashcard

### Classes/CCBs
* Scenes
  * Main Menu
  * STEM select menu
  * Science Gameplay
  * Technology Gameplay
  * Engineering Gameplay
  * Math Gameplay

* Nodes/Sprites
  * Entity (abstract superclass)
    * Main scientist character
    * Mini scientist characters (x4)
  * WorldObject (abstract superclass)
    * Beakers/Flasks - Science
    * Binary translator - Technology
    * Light bulb + batteries + electricity generators - Engineering
    * Flashcard - Math


## MVP Milestones
### Week 1 (7/7 - 7/12/2015)
* Science Mini Game
  * Compute chemical reactions 
  * Beaker movement
    * Tip animations
    * Fill empty beaker animations


### Week 2 (7/13 - 7/19/2015) - _finishing a playable build_
* Technology Mini Game
  * Create a English-binary translator
  * Create a popup screen of translation when it is finished

### Week 3 (7/20 - 7/26/2015)
* Engineering Mini Game
  * Create random set of placement of batteries and power sources - "levels" (just random don't increase        in difficulty)
  * Create touch function that allows user to draw a wire from battery to source to light bulb (random        order)
  * Create a "Good job!" popup when the user successfully makes the light bulb light up
 

### Week 4 (7/27 - 8/2/2015) - _finishing core gameplay_
* Math Mini Game 
  * Create a flashcards class that will randomly generate flashcards to make

### Week 5 (8/3 - 8/9/2014)
* Change all sprites to the actual characters I want
* Create foam for the beakers in the science scene 
* Create stars in other scenes for correctly finishing mini games
* Work on particle effects
* Add sounds
* Add speech bubble instructions from characters - very simple (ex: "Make the light bulb light up!")


### Week 6 (8/11 - 8/15/2014) - _finishing the polish_
* Screenshots
* Write game description for App store
* Ship to App store