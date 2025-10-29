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

1. (Optional) Create and activate a virtual environment:

```powershell
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/macOS
source venv/bin/activate
Install pytest:

powershell
Copy code
pip install pytest
Run all tests:

powershell
Copy code
pytest
🎮 How to Play
Run the game:

powershell
Copy code
python game.py
Enter one of the following when prompted: rock, paper, or scissors.

You can enter uppercase or mixed-case letters (e.g., ROCK, Paper).

Enter quit to exit the game.

The program will show the computer's choice and update your score after each round.