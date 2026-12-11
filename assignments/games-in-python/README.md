
# 📘 Assignment: Hangman Game

## 🎯 Objective

Build a classic Hangman word-guessing game using Python strings, loops, conditionals, random selection, and user input.

## 📝 Tasks

### 🛠️ Set Up the Game

#### Description
Create the initial game state by choosing a hidden word and preparing the information the player can see.

#### Requirements
Completed program should:

- Store at least 10 words in a predefined list.
- Randomly select one word for each game.
- Track a limited number of incorrect guesses.
- Display the hidden word as underscores, with one underscore for each letter.

### 🛠️ Process Player Guesses

#### Description
Use a loop to repeatedly accept letter guesses and update the game state after each guess.

#### Requirements
Completed program should:

- Prompt the player to enter one letter per turn.
- Reveal each matching letter in the hidden word, such as `_ a _ _ m a _`.
- Count each incorrect guess only once.
- Do not reduce the remaining attempts when a player repeats an earlier guess.
- Display the number of incorrect guesses remaining after each turn.
- Reject guesses that are not a single alphabetic letter.

### 🛠️ Finish the Game

#### Description
End the game when the player wins or runs out of attempts, and provide a clear result to the player.

#### Requirements
Completed program should:

- Stop when every letter in the hidden word has been guessed.
- Stop when the player runs out of incorrect guesses.
- Display a win message and the hidden word when the player wins.
- Display a lose message and reveal the hidden word when the player loses.
