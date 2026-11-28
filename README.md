
# Number Quest

A console-based number guessing game written in C for the FOCP-I mini project.

**Author:** Yashika Sharma (26ecstu025)

## Description
Number Quest is a console-based number guessing game written in C. The
computer picks a random secret number and the player has to guess it within a
limited number of attempts. The player chooses Easy, Medium or Hard, and after
every guess the game says whether the guess is too high or too low. The round
ends with a win or loss message and a score, and the player can play again.

## Features
- Menu-driven program (Play, Instructions, Exit)
- Three difficulty levels: Easy (1-50, 10 attempts), Medium (1-100, 7 attempts), Hard (1-200, 6 attempts)
- Random secret number for every round
- Too high / too low hints, plus a "very close" hint
- Input validation: invalid or out-of-range guesses do not use up an attempt
- Score based on attempts left and difficulty, with a best score for the session
- Play again option

## How to Compile and Run
    gcc -Wall main.c -o number_quest
    ./number_quest

On Windows, run `number_quest.exe` instead.

## Screenshots
See the `screenshots/` folder (menu, gameplay, result).

## C Concepts Used
Functions, loops, conditional statements, switch, pointers, random numbers and input validation.
