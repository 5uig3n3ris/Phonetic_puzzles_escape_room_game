# Phonetic_puzzles_escape_room_game
````markdown
# 🧩 Say It Again – Escape Room Phonetic Puzzle Game

A quirky, immersive **escape room-style web game** that helps learners improve **English pronunciation, phonetic awareness, and listening skills** – all while solving fun sound-based riddles.

> 🎧 "Weight. Hook. Hoe."  
> Can you hear the hidden message? (Hint: say it faster...)

---

## 🎮 Features

- 🔐 **Escape room theme** with animated **doors** that open when you solve the puzzle
- 🧠 **Phonetic puzzles** based on real English pronunciation quirks
- 🧍‍♂️ **Animated avatar** moves as you progress
- 🗝️ **Key collection system** to track progress
- 💡 Doors **glow** as your guess gets closer
- 🔊 Supports **sound effects** (door creaks, success chimes)
- 📱 Fully **responsive** and playable on desktop or mobile
- 🎨 Includes **fade-in/out animations** for dramatic effect
- ⚙️ Easily extendable – just add more puzzles!

---

## 🛠 Tech Stack

- HTML5
- CSS3 (with transitions, keyframes)
- Vanilla JavaScript (no frameworks)
- Audio via `<audio>` tag

No dependencies. No build tools. Just open in the browser and play!

---

## 🚀 Getting Started

### 1. Clone or Download the Project

```bash
git clone https://github.com/your-username/say-it-again-game.git
cd say-it-again-game
````

Or simply download the `.zip` and extract it.

### 2. Run the Game

Open the `index.html` file in any modern browser.

> 💡 Works offline!

---

## 🎧 Adding Sound Effects

Replace or add your own audio files:

* `door-open.mp3` → Door creaking sound
* `success.mp3` → Success chime
* `key-collect.mp3` → Key collection sound

Place these files in the same folder as `index.html`, or update the `<audio>` `src` paths accordingly.

---

## ➕ Adding New Puzzles

Open `index.html` and locate this JavaScript block:

```js
const puzzles = [
  {
    lines: ["Weight", "Hook", "Hoe"],
    answer: "way to go"
  },
  ...
];
```

Add your new puzzle by adding another object to the array:

```js
{
  lines: ["Yule", "Law
```

