# 🎄 Linux Advent Calendar 2026

A fun interactive Advent calendar that runs directly in your terminal! Open 24 doors and discover images, Tux surprises and a little bit of GNU/Linux humor. 🐧

Made for **Void GNU/Linux** and the **Kitty terminal**.

## ✨ Features

- 🎁 **24 doors** — one for each day of December
- 🖼️ **15 personal images** randomly distributed across the calendar
- 🐧 Tux images behind the remaining doors
- 💬 A special message: `GET A JOB BRO`
- 🖥️ Displays images directly inside your terminal
- ⚡ Written in Python 3
- 🐧 Designed for GNU/Linux

## 📸 Preview

Images are displayed directly in your terminal using the Kitty Graphics Protocol, with Chafa as a fallback.

## 📦 Requirements

- GNU/Linux (tested with Void GNU/Linux)
- [Kitty Terminal](https://sw.kovidgoyal.net/kitty/)
- Python 3
- `unzip`
- `chafa` (optional fallback for image display)

## 🚀 Installation

### 1. Install the dependencies

For Void GNU/Linux:

```bash
sudo xbps-install -S python3 unzip chafa
```

### 2. Download the project

Download the ZIP archive from this repository:

[Download the Advent Calendar](./Adventskalender-2026-Kitty-Void-mit-Tux.zip)

### 3. Extract the archive

```bash
cd ~/Downloads
unzip Adventskalender-2026-Kitty-Void-mit-Tux.zip
```

### 4. Enter the project directory

```bash
cd terminal_advent_calendar
```

### 5. Start the calendar

```bash
python3 advent.py
```

**Tip:** Run it inside Kitty for the best image experience!

## 🎮 How to Use

1. Start the program.
2. Select one of the 24 doors.
3. Discover the image behind it.
4. Continue opening doors and enjoy the surprises!

## 🛠️ Technologies

| Technology | Purpose |
|---|---|
| Python 3 | Program logic |
| Kitty Graphics Protocol | Terminal image rendering |
| Chafa | Optional image display fallback |

## 🐧 Credits

- Tux is the mascot of the GNU/Linux ecosystem.
- Tux images are sourced from Wikimedia Commons.
- Personal images were provided by the project creator.

## 📅 Merry Christmas!

Have fun with the Linux Advent Calendar 2026!

**Made for the terminal. Made for GNU/Linux.** 🎄
