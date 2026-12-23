# Mastermind – Color Guessing Game 🎨

A command-line Mastermind game built using **Python** where players try to crack a randomly generated four-color secret code within a limited number of attempts.

## 🎮 About the Project

Mastermind is a code-breaking game in which the computer generates a secret sequence of four colors. Players must guess the correct sequence within 7 attempts.

After each guess, the game provides feedback about how many colors are in the correct positions and how many are correct but placed in the wrong positions.

## ✨ Features

- **Random Code Generation:** Generates a secret sequence of four colors.
- **Seven Attempts:** Players get 7 chances to crack the code.
- **Input Validation:** Checks the number and validity of entered colors.
- **Instant Feedback:** Displays correct and incorrectly positioned colors after every guess.
- **Win/Loss Detection:** Announces whether the player successfully cracks the code or runs out of attempts.
- **Duplicate Color Handling:** Correctly accounts for repeated colors in the secret code.

## 🛠️ Technologies & Modules Used

- **Python** – Core programming language.
- **Random** – Generates random color sequences.

## 🎨 Available Colors

Players can use the following seven color codes:

| Code | Color |
|---|---|
| R | Red |
| B | Blue |
| Y | Yellow |
| G | Green |
| O | Orange |
| P | Purple |
| W | White |

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/sachin-raghuwanshi99/Intermediate_Py_projects
   ```

2. Navigate to the project directory:

   ```bash
   cd Mastermind
   ```

3. Run the game:

   ```bash
   python color_game.py
   ```

## 🕹️ How to Play

1. Start the game.
2. The computer generates a secret sequence of 4 colors.
3. Enter your guess using four color codes separated by spaces.

   Example:

   ```text
   Guess: R B G Y
   ```

4. The game provides feedback:

   - **Correct Positions:** Correct colors in their exact positions.
   - **Incorrect Positions:** Correct colors in the wrong positions.

5. Use the feedback to improve your next guess.
6. Crack the secret code within 7 attempts to win!

## 📚 Learning Outcomes

Through this project, I practiced:

- Generating random sequences using Python.
- Working with lists, loops, and conditional statements.
- Implementing functions for modular code organization.
- Validating user input.
- Using dictionaries to count duplicate elements.
- Comparing sequences and implementing game logic.

---

**Built with Python 🐍**