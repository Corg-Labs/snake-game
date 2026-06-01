# Snake

Classic Snake game in the terminal, in C.

A small, self-contained demo written in **pure C** — no external libraries,
just the standard library and POSIX. Part of the [Corg-Labs](https://github.com/Corg-Labs)
collection of single-file C programs.

---

## How It Works

1. Terminal is put into non-blocking raw mode with termios
2. The snake body is stored as an array of segments
3. Eating food grows the snake and bumps the score
4. Hitting a wall or yourself ends the game

---

## Build

```
gcc snake.c -o snake
```

## Run

```
./snake
```

## Controls

**WASD** or **arrow keys** to move, **q** to quit.
