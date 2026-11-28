# Foursome Shuffle

An 8-bit tee sheet generator for a weekly golf league. Paste in the roster, hit **SHUFFLE!**, and everyone gets dealt into random foursomes with tee times ready to book.

**[Play it live](https://patricklehmann.io/foursome-shuffle/)**

![Tee sheet after a shuffle](screenshots/tee-sheet.png)

## Features

- **Random groups**: a fair Fisher-Yates shuffle seeded from `crypto.getRandomValues`.
- **No one plays alone**: when the count doesn't divide by four, groups are balanced into threesomes instead (13 players becomes 4 / 3 / 3 / 3).
- **Tee times**: set the first tee time and the minutes between groups, and every card shows its slot.
- **Copy tee sheet**: one click puts a plain-text version on the clipboard for a text, an email, or the pro shop.
- **Remembers the roster**: the player list and settings are saved in the browser's local storage.
- **One file, no build**: plain HTML, CSS, and JavaScript. The pixel-art fairway is drawn on a canvas at load.

## Screenshots

| Start | Phone |
|---|---|
| ![Player entry screen](screenshots/start.png) | ![Tee sheet on a phone](screenshots/mobile.png) |

## Run it

Open `index.html` in any browser. That's it.

```bash
open index.html
```

## Why

My dad runs tee times for his golf league with a pen and a pencil. He still does. This is what it would look like if he didn't.
