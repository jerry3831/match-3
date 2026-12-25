# Match-3

Match-3 is a small C and raylib experiment inspired by classic tile-matching games. It is being built as a playful way to sharpen C programming syntax and memory, learn raylib fundamentals, and turn a familiar game genre into something new and creative.

The project also marks the beginning of the journey toward building a chess engine for fun. Working through a complete, interactive game is a way to practice the C concepts, data structures, debugging skills, and iterative design that will be useful in that larger project.

## Why This Project Exists

This project started with a freeCodeCamp raylib tutorial and a simple goal: turn basic match-3 concepts into a working game while learning by doing. It will not stop at a direct tutorial copy. Ideas for new tile behaviors, visual themes, scoring systems, animations, and game modes are welcome.

The project is intended to be a collaborative learning space. Contributions, code reviews, suggestions, and experiments are encouraged, whether they improve the implementation or take the game in an unexpected direction.

## Current Features

- Renders an 8 by 8 board with 42 pixel tiles
- Generates five types of randomly selected tiles
- Centers the board in an 800 by 450 raylib window
- Runs at a target of 60 frames per second

The board is currently a visual prototype. Matching, swapping, scoring, tile removal, and board refilling are planned additions.

## Planned Experiments

Ideas for the next stages include:

- Tile swapping and legal-move validation
- Horizontal and vertical match detection
- Match removal and animated tile refilling
- Score, combo, and move-count systems
- Unique tiles, power-ups, and special effects
- Sound and visual feedback
- Alternative board sizes and game modes
- Creative themes inspired by other kinds of puzzle and strategy games

The final direction is open to contributors. Small improvements and unusual ideas are equally welcome.

## Built With

- C
- raylib
- GCC

## Project Structure

```text
match-3/
├── src/
│   └── main.c
├── build/
└── README.md
```

## Getting Started

### Requirements

- A C compiler, such as GCC
- raylib installed on your system
- A terminal or IDE with C build support

### Build and Run

From the repository root, compile the source and run the executable:

```sh
gcc -std=c11 src/main.c -o build/match-3 -lraylib -lm -ldl -lpthread -lX11
./build/match-3
```

The required raylib linker libraries can vary by operating system and installation method. Check your raylib installation notes if the command above differs from the libraries available in your environment.

## Development Goals

This repository is an opportunity to practice:

- C syntax and memory management
- Arrays, loops, enums, structs, pointers, and algorithms
- Stateful game loops and input handling
- Rendering and window management with raylib
- Refactoring and reviewing code across changes
- Incremental development of a complete interactive project

## Contributing

Contributions are welcome. Good starting points include:

- Reviewing the existing C code
- Improving board generation or match logic
- Suggesting a more cohesive visual or game design
- Adding tests or useful debugging tools
- Proposing new mechanics or experimental modes
- Fixing build instructions or documentation

Before contributing, open an issue to discuss a larger feature or behavior change. For smaller fixes, create a branch and submit a pull request with a clear explanation of what changed and why.

## License

No license has been added yet. Please open an issue before reusing or redistributing substantial parts of this project.
