<div align="center">

# Battle Hangpies

**Java word-guessing battle game and marketplace system**

[Repository](https://github.com/ImNatHarvey/Battle-Hangpies)

</div>

## Overview

Battle Hangpies is a Java mini-capstone combining a console-based marketplace and management system with an AWT graphical word-guessing battle game. It demonstrates object-oriented programming, foundational data structures and flat-file persistence through a fictional companion-pet economy.

## 👥 Collaborators

<div align="center">

<table>
  <tr>
    <td align="center"><a href="https://github.com/ImNatHarvey"><img src="https://github.com/ImNatHarvey.png" width="76" alt="@ImNatHarvey"/><br/><sub><b>@ImNatHarvey</b></sub></a></td>
    <td align="center"><a href="https://github.com/xtyannn"><img src="https://github.com/xtyannn.png" width="76" alt="@xtyannn"/><br/><sub><b>@xtyannn</b></sub></a></td>
    <td align="center"><a href="https://github.com/rewisPage"><img src="https://github.com/rewisPage.png" width="76" alt="@rewisPage"/><br/><sub><b>@rewisPage</b></sub></a></td>
    <td align="center"><a href="https://github.com/n4viii"><img src="https://github.com/n4viii.png" width="76" alt="@n4viii"/><br/><sub><b>@n4viii</b></sub></a></td>
  </tr>
</table>

</div>

## Project preview

![Game or console preview 1](https://github.com/user-attachments/assets/e4a8cca7-2d4f-4eba-8d5e-406f6d98fb82)
![Game or console preview 2](https://github.com/user-attachments/assets/28db2a6b-330e-445c-a056-a025b87c07dc)
![Game or console preview 3](https://github.com/user-attachments/assets/ed2f25e2-d747-4514-882d-2d22e05396b5)
![Game or console preview 4](https://github.com/user-attachments/assets/bba96871-05f0-41fc-8fbe-d91295f72e33)

</details>

## Features

| Module | Capabilities |
| --- | --- |
| Battle game | Hangman-style letter guessing, health-based combat and mob/boss opponents |
| Progression | Gold rewards, pet levels and world progression |
| Marketplace | Purchase pets, view inventory, rename or sell companions |
| Wallet | Simulated gold voucher redemption and purchase history |
| User console | Profile, activity log and gameplay navigation |
| Admin console | User, product and voucher management; basic metrics |

Gold is a fictional in-game currency, not a real payment system. Players need a companion before entering a battle.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Language | Java |
| Interface | Console / CLI, Java AWT |
| Programming concepts | Inheritance, abstraction, encapsulation, polymorphism |
| Data structures | ArrayList, HashMap |
| Persistence | Pipe-delimited text files, Java I/O |
| Development | Eclipse IDE |

## Architecture

```mermaid
flowchart LR
    A[Console menus] --> B[Models and managers]
    C[AWT battle interface] --> B
    B --> D[Local text files]
```

The abstract `Character` model provides shared combat state for subclasses. Managers load user and marketplace records, and Java collections store runtime state. HashMap lookups provide expected constant-time access under normal hashing conditions; the application is not a production authentication system.

## Getting started

**Requirements:** A compatible JDK (the original README specifies JDK 8+), Eclipse or another Java IDE, and a desktop environment capable of displaying AWT windows.

```bash
git clone https://github.com/ImNatHarvey/Battle-Hangpies.git
cd Battle-Hangpies
```

1. In Eclipse, choose **File → Import → General → Existing Projects into Workspace** and select the cloned folder.
2. Ensure `users.txt`, `products.txt` and `codes.txt` are at the project root, alongside `src/`. The user manager can initialize a missing user file according to the original documentation.
3. Locate the primary driver in `com.battlehangpies.main` and run it as a Java Application.
4. Use the Eclipse console to navigate menus and launch AWT gameplay. Register a test user through Sign Up.

## Project structure

```text
src/com/battlehangpies/
├── main/      # Entry point and console navigation
├── models/    # User, character and companion entities
├── managers/  # Data loading, lookup and persistence
└── gui/       # AWT game windows and logic
users.txt
products.txt
codes.txt
```

## Documentation and limitations

This is an educational project using local files and a simulated marketplace. Existing demo credentials, local account files and personal profile information must not be reused in a public deployment. Use synthetic data and review local storage before sharing.

- [Repository](https://github.com/ImNatHarvey/Battle-Hangpies)
