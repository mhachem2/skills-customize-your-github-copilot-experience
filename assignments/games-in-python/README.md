# 📘 Assignment: Hangman Game Challenge

## 🎯 Objective

Build the classic word-guessing game using Python strings, loops, and conditionals. You'll create an interactive game where players guess letters to reveal a hidden word before running out of attempts.

## 📝 Tasks

### 🛠️ Create the Game Setup

#### Description
Initialize your Hangman game by setting up the word list, selecting a random word, and preparing the game state variables.

#### Requirements
Completed program should:

- Import the `random` module to select words
- Define a predefined list of at least 5 words to choose from
- Randomly select one word at the start of the game
- Initialize variables to track guessed letters and remaining attempts


### 🛠️ Implement Guessing and Progress Display

#### Description
Build the core game loop that accepts letter guesses, displays game progress, and validates player input.

#### Requirements
Completed program should:

- Display the current word progress using underscores (e.g., `_ _ _ _`)
- Accept player letter guesses via input
- Show which letters have been guessed
- Update the display after each guess
- Validate that guesses are single letters


### 🛠️ Add Win/Lose Conditions

#### Description
Implement the game logic to determine when the player wins or loses, and handle game endings appropriately.

#### Requirements
Completed program should:

- Track incorrect guesses and remaining attempts
- Display the complete word when guessed correctly
- Show a win message when the word is completed
- Show a lose message when attempts are exhausted
- Display the correct word if the player loses
