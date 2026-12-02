# 🎄 Terminal Advent Calendar 2026

An interactive Advent calendar that runs directly in your terminal! Open a door every day and discover an image. Made for **Void GNU/Linux** and the **Kitty terminal**.

## ✨ Features

- 🎁 24 doors — one for each day leading up to Christmas
- 🖼️ 15 personal images scattered throughout the calendar
- 🐧 Tux images behind the remaining doors
- 💬 Tux says: **GET A JOB BRO**
- 🖥️ Displays images directly in the terminal
- ⚡ Easy to launch with Python

## 📦 Requirements

- Void GNU/Linux (or another GNU/Linux distribution)
- [Kitty Terminal](https://sw.kovidgoyal.net/kitty/)
- Python 3
- `unzip`
- `chafa` (optional image display fallback)

## 🚀 Installation

First, install the required packages:

```bash
sudo xbps-install -S python3 unzip chafa
```

Download the ZIP archive and navigate to your Downloads folder:

```bash
cd ~/Downloads
```

Extract the project:

```bash
unzip Adventskalender-2026-Kitty-Void-mit-Tux.zip
```

Enter the project directory:

```bash
cd terminal_advent_calendar
```

Start the Advent calendar:

```bash
python3 advent.py
```

**Tip:** For the best image experience, run the calendar directly inside Kitty.

## 🎮 How to Use

1. Launch the program.
2. Select a door.
3. Discover the image behind it.
4. Open more doors and explore the calendar!

## 🛠️ Technologies

- **Python 3** — program logic
- **Kitty Graphics Protocol** — terminal image rendering
- **Chafa** — optional image display fallback

## 🐧 Credits

- Tux is the mascot of the GNU/Linux ecosystem.
- The Tux images are sourced from Wikimedia Commons.
- The personal calendar images were provided by the project creator.

## 📅 Merry Christmas!

Have fun with the Terminal Advent Calendar 2026! 🎄

*Made for the terminal. Made for GNU/Linux.*
