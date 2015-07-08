## Game Design
### Objective
The goal of this game is to expand the knowledge of a young child (early elementary school aged child) in the areas of science, technology, engineering, and mathematics through a series of four mini games.

### Gameplay Mechanics
The science mini game will allow the user to combine different chemicals and watch a chemical reaction form on their screen. The technology mini game will allow the user to translate simply sentences into binary, teaching the user the basics of code. The engineering mini game will challenge the user by generating a random circuit diagram and asking the user to make a light bulb light up by connecting wires to sources of energy and batteries. The math mini game will improve the knowledge of the user in math by giving him/her random flashcards that are math based.

### Level Design
There are four key components of this game. One for science, one for technology, one for engineering, and one for math. 


## Technical
### Scenes
* Main Menu - popup with characters and name of game
* STEM select - this is where the user selects which mini game they would like to play
* Gameplay - gameplay of science, technology, engineering, or math

### Controls/Input
* Science
  * Press and hold finger on screen to drag beakers/flasks
  * Restart button to generate a random set of beakers/flasks
* Technology
  * 
  * 
* Engineering
  * Drag finger across screen to create a wire
  * Connect wire to different batteries, power sources, amp meter, voltmeter, etc.
* Math
  * Press flashcard to see its answer
  * Swipe flashcard up to change to a new flashcard


### Classes/CCBs
* Scenes
  * Main Menu
  * STEM select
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
  * Allow chemical reactions 
  * Entity movement
    * Jump
    * Climbing
    * Resolve player/enemy death
* Control scheme for player

### Week 2 (7/13 - 7/19/2015) - _finishing a playable build_
* Implement keys and gates
* Rewind implementation -- get started on this ASAP!!
  * Start implementing objects immune to rewind

### Week 3 (7/20 - 7/26/2015)
* Finish and polish rewind implementation
* Level design -- playtest often!!
* Save user data -- how many bacon collected in each level

### Week 4 (7/27 - 8/2/2015) - _finishing core gameplay_
* Refine levels -- playtest even more often!!
* Refine control scheme

### Week 5 (8/3 - 8/9/2014)
* Level select scene
* Determine what other polish is needed

### Week 6 (8/11 - 8/15/2014) - _finishing the polish_
* Work on rewinding particle effects
* Integrate analytics
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible