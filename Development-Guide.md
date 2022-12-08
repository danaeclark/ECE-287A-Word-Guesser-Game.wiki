# Word Guessing game on an FPGA board

## What is this project?
The purpose of this project was to run a word guessing game on an Altera DE2 board using Verilog VHDL. 
The player guesses a 5-letter word in 9 tries, inputting a letter for each guess. The player can move on to the next level if they guess the word correctly. There are a total of 5 levels. 

### Issues
--- figure out once complete

## Background Information
### What is Worlde/Hangman?

Wordle: A game where the player inputs a valid 5-letter word. Tiles will flip displaying gray if the letter is not present in the word, yellow if the letter belongs elsewhere in the word, or green if the letter is in the correct spot. You are given six guesses to figure out the correct word. Different versions of this game have been developed. 

Hangman: A game where a player is given a certain amount of tries to guess a word using letters. Each incorrect guess adds a body part of a hanging person. If the word is not discovered by the time the full body is drawn (amount of guesses have been used), then the player loses.

For this project, we have followed similar rules to Hangman, but a display more like Wordle. 
 
### Finite State Machines
A finite state machine can be thought of as a "machine" that has a very specific set of instructions on what it is to do. When it completes one task it will go on to the next task or state until it gets to a stop state or we tell it to stop. With this basic understanding, we can make finite-state machines do exactly what we want them to do at any given time. 

### Combinational Logic
Combinational logic or logic gates help the computer decide what it needs to do next. This would things like if-else statements. If else statements tell the computer to do this action if a particular statement is true and if it is not to do another. 

### Arithmetic Statements 
These are things such as adding, subtracting, and modulus. 

### How does the VGA controller module work and how do you use it?
For an in-depth description, click 

## Design
The basic idea of this game is a loop of "Guess -> Check -> Display." This loop is shown in the following state diagram, starting with `START`.

[insert state diagram]

The word guessing game is controlled from the finite state machine in the word_guesser module (diagram above). The module allows the user to enter nine guesses for each level. If the user guesses all of the letters in the word in 9 guesses or less, the user advances to the next level. The word_guesser module shows the correct guess locations and the current level on the seven segment displays. The word_guesser module calls a display module that shows correct letters on a VGA monitor. The display module includes a state machine that initially draws 5 lines on the screen to represent the location of the letters of the word. As the user enters correct guesses, the display module draws the letters above the lines. The display module uses a vga_adapter module that refreshes the VGA monitor 60 times per second. The vga_adapter also maintains the color of each pixel on the screen.

## State Objectives
**START**: This is the start of the Finite state machine and the game. If the FSM is in this state then either the game hasn't started, you made it to the next level, or you ran out of guesses and had to start over again. The FSM will stay in this state until you press the input button to input your first letter guess. Going to the **START** state also wipes the display and restarts the count of your guesses. 

**LETTER_CHECK**: This is the state that both checks your guess and waits for your next. The FSM will stay in this state until you give it an input and press the input button. After this, if your guess is correct it will go to the **DISPLAY_LOC** state, if you're wrong, the FSM will go to the **INDEX_GUESS** state. 

**INDEX_GUESSES**: This state adds 1 to the counter of your guesses. It then sends the machine to **CHECK_FAIL**.

**CHECK_FAIL**: This state is used to see if you have run out of guesses or not. If you have then it will send you back to start so you can start over. If you haven't then it will go to **LETTER_CHECK** to get your next input. 

**DISPLAY_LOC**: This state is used to lock the letter you got right into place and add a guess onto your counter. It then sends the machine to **CHECK_DONE**.

**CHECK_DONE**: This state checks to see if you have guessed all the letters in the word or not. If you have then it'll go to **INDEX_LEVEL**. If not then it will go to **LETTER_CHECK** and await your next input. 

**INDEX_LEVEL**: This state takes you to the next level and then sends the machine to **CHECK_LEVEL**.

**CHECK_LEVEL**: This state checks what level you are on. If your level count exceeds 6 then the machine will go to **DONE**, if not, then the machine will go to **START** so you can start the next level. 

**DONE**:This is the final state. When the machine gets here the game is over!
