# Wordle CLI

A terminal-based recreation of Wordle<sup>®</sup> written in C++, playable in both English and Italian.

Unlike the original game, this version uses different types of brackets, alongside colors, to indicate the accuracy of each guess.

## Screenshots

![Language Selection screenshot](screenshots/language_selection.png)

![Gameplay screenshot](screenshots/gameplay.png)

## Features

- Fully bilingual interface (English and Italian).
- Built-in dictionary of 2,315 English words. (from github.com/Kinkelin/WordleCompetition)
- Built-in dictionary of 1,524 Italian words. (from github.com/pietroppeter/wordle-it)
- Random word selection at the beginning of each game.
- Six attempts to guess the secret word.
- Interactive terminal-based game board.
- Word length and dictionary validation.
- Replay functionality without restarting the program.
- No external libraries or dictionary files required.

## How to play

At startup, select your preferred language:

- `0` — English
- `1` — Italian

Enter a valid five-letter word in lowercase. You have six attempts to guess the secret word.

After each guess, the brackets surrounding each letter indicate its accuracy:

| Symbol | Meaning |
|---|---|
| `[x]` | No unmatched occurrence of the letter remains in the secret word |
| `(x)` | Correct letter in the wrong position |
| `{x}` | Correct letter in the correct position |

Invalid guesses do not count towards the six available attempts.

If you fail to guess the word, the solution is revealed at the end of the game.

## Requirements

- A C++11 or newer compatible compiler.
- A terminal supporting ANSI escape sequences for cursor movement and screen clearing.

## Compilation

Compile the source code using g++:

```bash
g++ -std=c++17 wordle.cpp -o wordle
```

## Running the game

On Linux and macOS:

```bash
./wordle
```

On Windows (PowerShell):

```powershell
.\wordle.exe
```

## Dictionary Sources

The word lists used in this project were obtained from the following repositories:

- English dictionary (2,315 words): "WordleCompetition" (github.com/Kinkelin/WordleCompetition)
- Italian dictionary (1,524 words): "wordle-it" (github.com/pietroppeter/wordle-it)

Both dictionaries are embedded directly in the source code.

Credit for the original word lists goes to their respective authors and contributors.

## Implementation

The project makes use of:

- Arrays and character strings
- Read-only dictionary access through pointers
- Functions
- Standard C++ strings
- Pseudorandom number generation using `std::mt19937`
- ANSI escape sequences for terminal manipulation

## Development Objectives

The following improvements are planned to make the program more robust, portable and maintainable while preserving its terminal-based interface and bilingual gameplay.

### Input handling and robustness

- [ ] Handle end-of-file and input stream failures gracefully during language selection, guessing and replay selection.
- [ ] Accept uppercase and mixed-case guesses by normalizing input to lowercase before validation.
- [ ] Improve input validation to reject malformed input without affecting subsequent prompts.

### Terminal compatibility

- [ ] Replace non-standard `\e` escape sequences with standard C++ escape sequences such as `\033`.
- [ ] Restore default terminal formatting using ANSI reset sequences rather than forcing a specific text color.
- [ ] Reduce reliance on hard-coded cursor offsets and handle narrow terminals and line wrapping more reliably.
- [ ] Test the interface across different terminal emulators on Linux, macOS and Windows.

### Code structure and readability

- [ ] Separate game logic from terminal rendering by extracting guess evaluation, alphabet updates and game flow into dedicated functions.
- [ ] Replace `goto` statements with structured loops and function calls.
- [ ] Reduce mutable global state and pass relevant game data explicitly to functions.
- [ ] Adopt consistent naming conventions and eliminate shadowed variables.
- [ ] Remove obsolete commented-out code and explicitly include all required standard library headers.
- [ ] Use named constants for word length, maximum attempts and alphabet size.

### Algorithm and dictionary improvements

- [ ] Simplify alphabet updates by using direct character-to-index mapping for validated lowercase ASCII letters.
- [ ] Introduce separate dictionaries for possible secret words and valid guesses to accept a broader range of legitimate words.
- [ ] Preserve the existing two-pass letter-matching algorithm and ensure repeated letters are evaluated correctly.

### Testing

- [ ] Add automated tests for exact matches, misplaced letters, absent letters and repeated-letter edge cases.
- [ ] Test dictionary validation, invalid input, victory and defeat conditions, and replay behavior in both languages.
- [ ] Compile with strict warning flags (`-Wall -Wextra -Wpedantic -Wshadow -Wconversion`) and resolve compiler warnings.

## Disclaimer

This is an unofficial recreation of Wordle<sup>®</sup> made as a personal programming project. It is not affiliated with the original game or The New York Times.
