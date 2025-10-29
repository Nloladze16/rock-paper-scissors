# 🪨 Rock Paper Scissors (CLI Game)

A simple **Rock Paper Scissors** command-line game written in Python.  
Play against the computer and keep track of your wins, losses, and ties.  

---

## 🎮 Features

- Play Rock, Paper, Scissors against the computer  
- Keeps track of score (wins, losses, ties)  
- Validates all user inputs  
- Randomized computer choices  
- Clean and easy-to-read CLI interface  
- Fully tested using **pytest**

---

## 🧠 How It Works

1. The player chooses between `rock`, `paper`, or `scissors`.  
2. The computer randomly picks one choice.  
3. The game determines the winner:  
   - 🪨 Rock beats ✂️ Scissors  
   - ✂️ Scissors beats 📄 Paper  
   - 📄 Paper beats 🪨 Rock  
4. The program displays the result and updates the score.  

---

## 🗂 Project Structure

rock-paper-scissors/
├── game.py
└── test/
├── init.py
└── test_game.py

yaml
Copy code

---

## 🧪 Running Tests

To run automated tests for this project:

1. (Optional) Create and activate a virtual environment:

```bash
python -m venv venv
# Linux/macOS
source venv/bin/activate
# Windows
venv\Scripts\activate
Install pytest:

bash
Copy code
pip install pytest
Run all tests:

bash
Copy code
pytest
🎮 How to Play
Run the game:

bash
Copy code
python game.py
Enter rock, paper, or scissors to play.

Try uppercase inputs like ROCK or Paper — they work too.

Enter quit to exit the game.

