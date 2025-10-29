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

## 🧪 Running Tests

1. Install pytest:

```powershell
pip install pytest
```

2. Run all tests:

```powershell
pytest