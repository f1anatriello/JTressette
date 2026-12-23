# JTressette

A desktop version of **Tressette**, the traditional Italian trick-taking card game, written in Java with Swing.
Play against the computer in 1 vs 1 or 2 vs 2 mode, with player profiles, statistics and a leaderboard.

Project for the **Metodologie di Programmazione** (Programming Methodologies) exam, BSc in Computer Science,
Sapienza University of Rome.

<p align="center"><img src="images/logos/intro_logo.png" alt="JTressette logo" width="480"></p>

## Features

- **Game modes:** 1 vs 1 against one AI player, or 2 vs 2 with an AI teammate against two AI opponents
- **AI players** with a simple rule-based strategy: they follow suit when they can, otherwise play any card, and wait a few seconds before playing like a human would
- **Player profiles:** login by nickname, custom avatar, games played / won / lost, saved between sessions
- **Leaderboard** of all local players
- Neapolitan card deck, table graphics and sound effects

## The game in short

Tressette is played with a 40-card Neapolitan deck (suits: coppe, denari, bastoni, spade). Players must follow the
suit led whenever they can, and the highest card of that suit takes the trick. Card strength, from highest to
lowest, is 3, 2, Ace, King, Knight, Jack, 7, 6, 5, 4. In this implementation one game is a single hand: the Ace is
worth 1 point, the 3, 2 and face cards are worth ⅓ of a point each, and the lower cards are worth nothing. The
player or team with more points wins.

## Built with

- **Java SE only, no external libraries**
- **Swing / AWT** for the interface, `javax.imageio` for card and avatar images
- **`javax.sound.sampled`** for sound effects
- **Java Platform Module System** (`module Tressette`, `requires java.desktop`)
- Collections and the **Stream API** for game state and scoring
- Plain-text file I/O for saving player profiles

## Design

The code follows an **MVC** structure (about 4,500 lines across 29 classes):

| Package | Role |
|---|---|
| `model` | Game rules and state: `Carta`, `Mazzo`, `Seme` / `Valore` enums, `Partita` (abstract) with `Partita1v1` and `Partita2v2`, `Giocatore` with `GiocatoreUmano` and `GiocatoreAI`, `Squadra` |
| `view` | Swing screens: intro, login, main menu, 1v1 and 2v2 tables, profile, leaderboard, end-of-game dialog |
| `controller` | `GameEngine`: handles UI actions, starts games and runs the game loop |
| `data` | `UserRepository` and `UtentePojo`: player profiles persisted to a plain-text file |
| `ui` | Shared assets, constants, styles and the `AudioManager` |
| `launcher` | Entry point |

Patterns used: **Singleton** (engine, repository, asset and audio managers), **Observer** (players notify the end
of a game), an abstract `Partita` specialised by the 1v1 and 2v2 rules, enums with behaviour for suits and card values, and the Stream API for scoring.

## Run it

Requires **JDK 17 or newer**. Run the commands from the repository root, because images and sounds are loaded
with relative paths.

```bash
javac -d bin $(find src -name "*.java")
java -p bin -m Tressette/launcher.JTressette
```

On Windows (PowerShell):

```powershell
javac -d bin (Get-ChildItem -Recurse src -Filter *.java).FullName
java -p bin -m Tressette/launcher.JTressette
```

Alternatively, import the folder into Eclipse or IntelliJ IDEA as a Java project with `src` as the source folder
and run `launcher.JTressette`.

Player profiles are saved in `utenti.txt`, created in the working directory at first launch.
