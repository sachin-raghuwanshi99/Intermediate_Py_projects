# Aim Trainer 🎯

A simple Aim Trainer game built using **Python and Pygame** to practice and improve mouse accuracy, reaction time, and clicking speed.

## 🎮 About the Project

Aim Trainer is a target-shooting game where players must click on randomly appearing targets before they disappear. Targets continuously grow and shrink, making it challenging to hit them within the available time.

The game tracks your performance and displays statistics when the game ends.

## ✨ Features

- **Dynamic Targets:** Targets randomly appear on the screen and continuously grow and shrink.
- **Mouse Interaction:** Click on targets to score hits.
- **Lives System:** Players start with 3 lives. Missing targets reduces the remaining lives.
- **Real-Time Statistics:** Displays elapsed time, clicking speed, total hits, and remaining lives.
- **Performance Tracking:** Shows final accuracy and targets hit per second.
- **Game Over Screen:** Displays performance statistics when all lives are lost.

## 🛠️ Technologies & Modules Used

- **Python** – Core programming language.
- **Pygame** – Game window, graphics, events, mouse interaction, and rendering.
- **Math** – Calculates distance between the mouse cursor and targets for collision detection.
- **Random** – Generates random target positions.
- **Time** – Tracks elapsed gameplay time.

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/sachin-raghuwanshi99/Intermediate_Py_projects
   ```

2. Navigate to the project directory:

   ```bash
   cd Aim-Trainer
   ```

3. Install Pygame:

   ```bash
   pip install pygame
   ```

4. Run the game:

   ```bash
   python aim_trainer.py
   ```

## 🕹️ How to Play

1. Run the Python script to launch the game.
2. Targets will randomly appear on the screen.
3. Click on the targets before they disappear.
4. Each missed target costs one life.
5. Try to achieve the highest possible hit count and accuracy.
6. The game ends when all 3 lives are lost.

## 📊 Performance Metrics

The game tracks:

- **Time:** Total gameplay duration.
- **Speed:** Number of targets hit per second.
- **Hits:** Total successfully clicked targets.
- **Accuracy:** Percentage of successful clicks out of total clicks.

## 📚 Learning Outcomes

Through this project, I practiced:

- Working with Pygame and its event loop.
- Object-oriented programming using Python classes.
- Handling mouse events and collision detection.
- Managing game states and target animations.
- Tracking time and calculating performance metrics.

---

**Built with Python 🐍 and Pygame 🎮**
