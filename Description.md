## `Objective `

The initial objective of this project is to create a working word-guessing game where the player tries to guess a five-letter word, one letter at a time. Our interpretation of this is described in the next section.

## `Features` 

Some key ideas of this game were taken from [Wordle](https://www.nytimes.com/games/wordle/index.html) and [Hangman](https://www.hangmanwords.com/how-to) guidelines. 

+ Included
    + 5 levels.
    + Seven-segment guess display.
    + Seven-segment level number display. 
    + Correct guess VGA display.
+ Not Included
    + Hangman display.
    + Wordle display.
+ Undecided 
    + Level and guess VGA display.
    + Alternative VGA display.
    + Pseudorandom words.
    + Increasing the number of levels.
    + Inputting the guesses through a key board.

## `Development Plans` 

+ What we need to learn

    * How to effectively draw and use Finite State Machines.
    * How to output to the VGA.
    * How to handle words and letters in numerical ways.

First, we need to understand how these work. Next, we draw the FSM for the gameplay and the VGA output to create our algorithm. Once complete, we can begin the debugging process using the Altera DE2-115 seven-segment displays, RTL simulation, and VGA display. 
The coding of these components needs to do as follows:
1. Accept a 5-bit binary number corresponding to a letter in the alphabet.
2. Search through the word to see if the letter is present.
3. Display the letter on the VGA if the guess is correct.
4. Display the level and guess count on the seven-segment display.
6. Change level count, guess count, or reset. 
7. End or repeat the process.


