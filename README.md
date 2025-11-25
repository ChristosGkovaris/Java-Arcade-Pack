# JAVA ARCADE PACK

This project implements a **collection of four interactive Java console games**, designed to explore object-oriented programming, turn-based logic, deck and grid manipulation, and basic AI decision-making. It was developed as part of the **MYY205 – Programming II** course at the **University of Ioannina**.

---

## TABLE OF CONTENTS
1. [Overview](#overview)  
2. [Features](#features)  
3. [Instructions](#instructions)  
4. [Implementation Details](#implementation-details)  
5. [License](#license)  
6. [Contact](#contact)

---

## OVERVIEW

This repository contains **four standalone mini-games**, each implemented using modular Java classes and object-oriented programming principles:

- **Mine Sweeper Game** – A competitive two-player grid-based mine-detection game.  
- **Crazy Eights Game** – A card-based turn-taking game with special rules for the “8” cards.  
- **Prisoner’s 31 Game** – A strategy-based number game where players reach or avoid the target sum.  
- **The Racing Game** – A simulated racing system where cars move based on random events.

Each project was designed to:

- Demonstrate **Java OOP design**  
- Implement **game logic and rule enforcement**  
- Handle **user input and validation**  
- Support **turn-based or event-based gameplay**  

---

## FEATURES

### **Mine Sweeper Game**
- Two-player competitive gameplay  
- Random mine placement and grid generation  
- Score system based on discovered mines  
- Turn rotation and input validation  
- Game ends when all mines or safe cells are uncovered  

### **Crazy Eights Game**
- Human vs CPU match  
- 40-card deck (0–9 across 4 suits)  
- Matching rules: play by suit or number  
- Special **8 card** allowing suit change  
- Automatic reshuffling when deck empties  

### **Prisoner’s 31 Game**
- Turn-based numerical strategy  
- Players choose numbers to approach “31”  
- Computer opponent with simple rule-based logic  
- Win/lose conditions based on the final total  

### **The Racing Game**
- Multiple racers with independent attributes  
- Randomized movement per round  
- Track simulation with visual progress display  
- Winner determined by reaching the finish line first  

---

## INSTRUCTIONS

### **Mine Sweeper Game**
- **Objective:** Score more points by uncovering mines.  
- **How to Play:** Enter grid coordinates each turn.  
  Mines award points; empty cells show adjacent mine count.  
- **End Condition:** All mines found or no safe cells remain.

### **Crazy Eights Game**
- **Objective:** Discard all cards before the CPU.  
- **How to Play:**  
  - Match number or suit  
  - Play “8” to change suit  
  - Draw if no legal moves  
- **End Condition:** First to reach zero cards wins.

### **Prisoner’s 31 Game**
- **Objective:** Force the opponent into losing by making them reach 31.  
- **How to Play:**  
  - Players add small integers to a running total  
  - CPU responds using predefined strategy  
- **End Condition:** Whoever pushes the total to **31** loses.

### **The Racing Game**
- **Objective:** Finish the race before all other opponents.  
- **How to Play:**  
  - Cars advance randomly each turn  
  - Status printed every round  
- **End Condition:** First car to reach the finish line wins.

---

## IMPLEMENTATION DETAILS

### Common Structure Across All Games
- Implemented entirely in **Java**  
- Designed following **object-oriented principles**  
- Modular class architecture for clarity and extensibility  
- User interaction via **standard input/output**  

### **Mine Sweeper Game**
- Classes for Player, Cell, Grid, and Game Logic  
- Randomized mine distribution  
- Adjacent mine count calculation  
- Controlled board reveal system  

### **Crazy Eights Game**
- Classes for Card, Deck, Hand, Table, Player, Game  
- Full deck creation and shuffling  
- Rule enforcement for each turn  
- CPU decision engine for selecting playable cards  

### **Prisoner’s 31 Game**
- Simple state machine controlling player turns  
- Logic ensuring safe or risky moves  
- CPU decisions based on reaching critical totals  

### **The Racing Game**
- Car objects with position state  
- Random movement generator  
- Race manager coordinating turns  
- Console representation of track and progress  

---

## LICENSE

This project was developed as part of the  
**MYY205 – Programming II** course at the University of Ioannina.

Final implementation by the project creators.

---

## CONTACT

**Christos Gkovaris**  
University of Ioannina – Computer Science and Engineering  
GitHub: https://github.com/ChristosGkovaris
