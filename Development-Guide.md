# Word Guessing game on an FPGA board

## What is this project?
The purpose of this project was to run a word guessing game on an Altera DE2 board using Verilog VHDL. 
The player guesses a 5-letter word in 9 tries, inputting a letter for each guess. The player can move on to the next level if they guess the word correctly. There are a total of 5 levels. 

### Issues
- Letters occasionally mess up. (combine with other letters or random pixels pop up) 
- Occasionally the previous word doesn't clear. 
- Occasionally makes you re-input letters for the words after completing the word. 

## Background Information
### What is Worlde/Hangman?

Wordle: A game where the player inputs a valid 5-letter word. Tiles will flip displaying gray if the letter is not present in the word, yellow if the letter belongs elsewhere in the word, or green if the letter is in the correct spot. You are given six guesses to figure out the correct word. Different versions of this game have been developed. 

Hangman: A game where a player is given a certain amount of tries to guess a word using letters. Each incorrect guess adds a body part of a hanging person. If the word is not discovered by the time the full body is drawn (amount of guesses have been used), then the player loses.

For this project, we have followed similar rules to Hangman, but a display more like Wordle. 
 
### Finite State Machines
A finite state machine can be thought of as a "machine" that has a very specific set of instructions on what has to happen. When it completes one state it will go on to the next state until it reaches an end state. With this basic understanding, we can make finite-state machines do exactly what we want them to at any given time. Click [here](http://people.ece.cornell.edu/land/courses/ece5760/LABS/s2013/lab1.html) to learn more about Finite State Machines through a laboratory. 

### Combinational Logic
Combinational logic or logic gates are implemented by boolean logic. If-else statements are used often with this logic. (If-else statements tell the computer to do this action if a particular statement is true and if it is not to do another.) 

### Arithmetic Statements 
Adding, subtracting, and modulus. 

### How does the VGA controller module work and how do you use it?
For an in-depth description, [click here](https://www.youtube.com/watch?v=5exFKr-JJtg),
[or here](http://people.ece.cornell.edu/land/courses/ece5760/DE2/indexVGA.html)!

## Design
The basic idea of this game is a loop of "Guess -> Check -> Display." This loop is shown in the following state diagram, starting with `START`.

![Screen Shot 2022-12-08 at 4 11 09 PM](https://user-images.githubusercontent.com/119754771/206568352-47a8ae79-6698-4c02-b186-e0d70c05a60a.png)


The Word Guessing game is controlled by the finite state machine in the word_guesser module (diagram above). The module allows the user to enter nine guesses for each level. If the user guesses all of the letters in the word in 9 guesses or less, the user advances to the next level. The word_guesser module shows the correct guess locations and the current level on the seven-segment displays. The word_guesser module calls a display module that shows correct letters on a VGA monitor. The display module includes a state machine that initially draws 5 lines on the screen to represent the location of the letters of the word. As the user enters correct guesses, the display module draws the letters above the lines. The display module uses a vga_adapter module that refreshes the VGA monitor 60 times per second. The vga_adapter also maintains the color of each pixel on the screen.

## State Objectives
**`START`**: Start of the Finite state machine and the game. In this state, the game has either not started yet, the player made it to the next level, or the player ran out of guesses and had to start over again. Once the input is received, the next state will be `LETTER CHECK`. //Going to the `START` state also wipes the display and restarts the count of your guesses. 

**`LETTER_CHECK`**: Checks the guess and waits for the next. It will stay in this state until it is given an input. If the guess is correct it will go to the `DISPLAY_LOC` state. If it's wrong, it will go to the `INDEX_GUESS` state. 

**`INDEX_GUESSES`**: Adds to the counter of the guesses. It then sends the machine to `CHECK_FAIL`.

**`CHECK_FAIL`**: This state is used to see if the player has run out of guesses or not. If they have then it will send them back to start. If there are guesses left, then it will go on to `LETTER_CHECK` to get the next input. 

**`DISPLAY_LOC`**: This state is used to lock the correct letter into place and add a guess onto the counter. The machine moves to `CHECK_DONE`.

**`CHECK_DONE`**: Will check to see if all the letters in the word have been guessed. If they have then it will go to `INDEX_LEVEL`. If not then it will go to `LETTER_CHECK` and await the next input. 

**`INDEX_LEVEL`**: Moves on to the next level and then sends the machine to `CHECK_LEVEL`.

**`CHECK_LEVEL`**: Will check what level you are on. If your level count exceeds 6 then the machine will go to `DONE`, if not, then the machine will go to `START` so you can start the next level. 

**`DONE`**: This is the final state ending the game. When the machine gets here the game is over!

## References 

**Claire Hopfensperger**
provided the VGA modules we used and explained how to operate them. To find the VGA modules click [here](https://github.com/danaeclark/ECE-287A-Word-Guesser-Game/tree/main/Verilog/VGA). To find Claire's Github account, click [here](https://github.com/clairehopfensperger)!

**Naoki Mizuno**
provided great sources on finite state machines and the VGA. We used his sources in our 'Finite State Machines', and 'How does the VGA controller module work and how do you use it?' sections of our report. To find the sources and Naoki's Github account, click [here](https://github.com/NigoroJr/fpga_tetris)!

**Wordle**
game-play instructions are found [here](https://www.nytimes.com/games/wordle/index.html). It is referenced in the objective section of the wiki.

**Hangman**
game-play instructions are found [here](https://www.hangmanwords.com/how-to). It is referenced in the objective section of the wiki.

**VGA**
information video was created by Tech Tangents on Youtube. It can be found [here](https://www.youtube.com/watch?v=5exFKr-JJtg).