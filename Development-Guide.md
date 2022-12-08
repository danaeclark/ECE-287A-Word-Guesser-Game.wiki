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

### How does the VGA controller module work and how do you use it?
For an in-depth description, click 

## Design
The basic idea of this game is a loop of "Guess -> Check -> Display." This loop is shown in the following state diagram, starting with `START`.

[insert state diagram]

The word guessing game is controlled from the finite state machine in the word_guesser module (diagram above). The module allows the user to enter nine guesses for each level. If the user guesses all of the letters in the word in 9 guesses or less, the user advances to the next level. The word_guesser module shows the correct guess locations and the current level on the seven segment displays. The word_guesser module calls a display module that shows correct letters on a VGA monitor. The display module includes a state machine that initially draws 5 lines on the screen to represent the location of the letters of the word. As the user enters correct guesses, the display module draws the letters above the lines. The display module uses a vga_adapter module that refreshes the VGA monitor 60 times per second. The vga_adapter also maintains the color of each pixel on the screen.

## State Objective
START:

