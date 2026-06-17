# 🥁 Drum Kit

An interactive browser-based drum kit — play real drum sounds by pressing keyboard keys or clicking the on-screen buttons. 

---

## ✨ Features

- 🎹 **Keyboard support** — press keys to trigger sounds instantly
- 🖱️ **Click support** — works with mouse clicks too
- 💥 **Visual feedback** — buttons animate on every hit
- 🔊 **7 real drum sounds** — toms, snare, crash, and kick bass

---

## 📁 Project Structure

```
drum-kit/
├── index.html       # Main page
├── styles.css       # Styling & button layout
├── index.js         # Sound logic & keyboard/click listeners
├── images/          # Drum button images (PNG)
└── sounds/          # Audio files (MP3)
```

---

## 🧠 How It Works

- `querySelectorAll(".drum")` collects all buttons and attaches click listeners
- A `keydown` event listener on `document` catches keyboard input
- A `switch` statement maps each key to the correct `Audio` object and plays it
- `classList.add("pressed")` + `setTimeout` creates the button press animation

---

## 📚 Built As Part Of

[The Complete Full-Stack Web Development Bootcamp](https://www.udemy.com/course/the-complete-web-development-bootcamp/) by **Dr. Angela Yu** — Advanced Javascript and DOM manipulation.
