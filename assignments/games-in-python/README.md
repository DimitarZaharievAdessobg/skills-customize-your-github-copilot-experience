# 📘 Assignment: Hangman Game Challenge

## 🎯 Objective

Build a classic word-guessing game using Python strings, loops, conditionals, and user input.

## 📝 Tasks

### 🛠️ Initialize the Game

#### Description
Set up the variables and random word selection needed to start a game of Hangman.

#### Requirements
Completed program should:

- Import Python's `random` module.
- Use a predefined list of at least five words.
- Randomly select one word as the secret word.
- Track the letters guessed by the player.
- Allow at most six incorrect guesses.
- Display the secret word as underscores at the start of the game, for example: `_ _ _ _ _ _`.

### 🛠️ Run the Hangman Game

#### Description
Use a loop to accept guesses, update the game state, and end the game when the player wins or runs out of attempts.

#### Requirements
Completed program should:

- Ask the player to enter one letter at a time.
- Ignore or reject input that is not exactly one alphabetic character.
- Add valid guesses to the list of guessed letters.
- Reveal each matching letter in the secret word.
- Track and display the number of incorrect guesses remaining.
- End the game when all letters are guessed or six incorrect guesses have been made.
- Display a clear win or loss message and reveal the secret word.
