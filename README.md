# 🎄 Linux Advent Calendar 2026

A fun interactive Advent calendar that runs directly in your terminal! Open 24 doors and discover images, Tux surprises and a little bit of GNU/Linux humor. 🐧

## ✨ Features

- 🎁 24 interactive doors
- 🖼️ 15 personal images distributed across the calendar
- 🐧 Tux images behind the remaining doors
- 💬 Special `GET A JOB BRO` messages
- 🖥️ Terminal image rendering
- 🐍 Python version
- 🦀 Rust version

## 📦 Requirements

- GNU/Linux
- Kitty Terminal (recommended)
- Chafa (optional image fallback)

---

## 🐍 Python Installation

### 1. Install dependencies

For Void GNU/Linux:

```bash
sudo xbps-install -S python3 unzip chafa
```

### 2. Download and extract

Download the Python version from this repository and extract the ZIP archive.

```bash
unzip Adventskalender-2026-Kitty-Void-mit-Tux.zip
```

### 3. Enter the directory

```bash
cd terminal_advent_calendar
```

### 4. Start the calendar

```bash
python3 advent.py
```

---

## 🦀 Rust Installation

### 1. Install Rust and dependencies

For Void GNU/Linux:

```bash
sudo xbps-install -S rust cargo chafa
```

### 2. Download the Rust version

Download or clone the Rust project from this repository.

### 3. Enter the Rust project directory

```bash
cd rust_advent_calendar
```

### 4. Run the calendar

```bash
cargo run --release
```

---

## 🛠️ Technologies

| Technology | Purpose |
|---|---|
| Python 3 | Python version |
| Rust | Rust version |
| Cargo | Rust build system |
| Kitty Graphics Protocol | Terminal image rendering |
| Chafa | Optional image fallback |

## 🐧 Credits

- Tux is the mascot of the GNU/Linux ecosystem.
- Tux images are sourced from Wikimedia Commons.
- Personal images were provided by the project creator.

## 🎅 Merry Christmas!

**Made for the terminal. Made for GNU/Linux.**
