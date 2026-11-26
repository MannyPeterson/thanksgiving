# Happy Thanksgiving

A small, deliberately unreadable C program. What does it do? Compile it and find out.

## What you need

- Any C99 compiler (Clang, GCC or MSVC)
- A terminal that shows 256-color ANSI output. Most modern terminals do.

## macOS

Install Apple's command line tools once (skip this if `cc --version` already works):

```bash
xcode-select --install
```

Then build and run:

```bash
cc -o thanksgiving thanksgiving.c && ./thanksgiving
```

## Linux

Install a compiler with your package manager:

| Distribution  | Command                            |
| ------------- | ---------------------------------- |
| Debian/Ubuntu | `sudo apt install build-essential` |
| Fedora        | `sudo dnf install gcc`             |
| Arch          | `sudo pacman -S gcc`               |

Then build and run:

```bash
cc -o thanksgiving thanksgiving.c && ./thanksgiving
```

## Windows

Run it in **Windows Terminal**. The old console window may print raw color codes instead of colors.

**With Visual Studio (MSVC):** open a *Developer Command Prompt for VS*, then run:

```bat
cl /nologo thanksgiving.c
thanksgiving.exe
```

**With MSYS2 (GCC):** in the MSYS2 UCRT64 shell, run:

```bash
pacman -S mingw-w64-ucrt-x86_64-gcc
gcc -o thanksgiving thanksgiving.c && ./thanksgiving
```

**With WSL:** follow the Linux steps inside your WSL distribution.

## Troubleshooting

- **You see text like `[38;5;196m`:** your terminal doesn't understand ANSI colors. Use Windows Terminal, macOS Terminal, iTerm2 or any modern Linux terminal.
- **The colors look wrong or flat:** your terminal may support only 16 colors. Use one with 256-color support.
