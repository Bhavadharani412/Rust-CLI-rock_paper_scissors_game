# 🎮 Rock-Paper-Scissors in Rust 🪨📄✂️


A simple **command-line Rock-Paper-Scissors game** built in Rust.
This project is a fun way to practice Rust fundamentals like:
- Handling user input
- Random number generation
- Control flow with `match`
- Basic project setup with Cargo


---


## ✨ Features
- Play against the computer 🤖
- Input validation (rejects invalid entries)
- Randomized computer choices
- Friendly emojis for better UX 🎉
- Quit anytime with `quit`


---


## 📦 Installation & Running


### 1. Clone the repository
```bash
git clone https://github.com/Bhavadharani412/Rust-CLI-rock_paper_scissors_game.git
cd Rust-CLI-rock_paper_scissors_game
```


### 2. Build & run
```bash
cargo run
```


---


## 🛠 Example Gameplay
```text
🎮 Welcome to Rock-Paper-Scissors!
Instructions: Enter 'rock', 'paper', or 'scissors'. Type 'quit' to exit.


🪨 📄 ✂️ Make your choice:
> rock
🤖 Computer chose: paper
😔 You lose!


🪨 📄 ✂️ Make your choice:
> scissors
🤖 Computer chose: paper
🏆 You win!
```


---


## 📂 Project Structure
```
rock_paper_scissors_game/
│── src/
│ └── main.rs # Game logic
│── Cargo.toml # Project manifest
│── Cargo.lock # Dependency lock file
│── README.md # Project documentation
│── LICENSE # MIT License
---
