# Birthday Banner Maker

A single-file birthday page you can customise and play. Set everything up on the first screen, press **PLAY**, and you get a glowing banner, looping music, your photos and a falling binary background in your chosen colour.

No installs, no server, no build step. It's one HTML file: `birthday-site.html`.

## How to use

1. Open `birthday-site.html` in any modern browser (Chrome, Edge, Firefox, Safari).
2. Fill in the options on the setup page (see below).
3. Press **▶ PLAY**.
4. Use the buttons in the top-left corner to go back to the settings, pause or resume the music, or go fullscreen.

## Setup options

| Option | What it does |
| --- | --- |
| **Banner text** | The greeting (default "Happy Birthday") and the name. The banner shows as `HAPPY BIRTHDAY [name]`. Both can be changed. |
| **Binary background number** | Type a number (like an age). It is converted to binary, e.g. `22 = 10110`, and shown as faint giant text behind the falling 0s and 1s. |
| **Theme colour** | 8 preset colours or a custom colour picker. The banner, glow, buttons and binary rain all follow it. |
| **Music** | Paste a Spotify link, upload an audio file, or choose no music. Music plays on a loop. |
| **Photos** | Add up to 20 photos. Remove single photos with the ✕, or use **Clear all photos**. |
| **Photo display** | **Slideshow** (fading photos, with arrows) or **Collage** (tilted masonry grid; click a photo to enlarge). |
| **Time per slide** | Slider from 1 second up to 1 minute (slideshow only). |

## Music

**Spotify**

1. In Spotify, pick a song, album or playlist.
2. Choose **Share → Copy link**.
3. Paste the link into the Spotify box.

Notes:

- Browsers sometimes block autoplay. If the song doesn't start by itself, press play once on the Spotify player in the bottom-right corner. After that, the page restarts the track when it ends.
- People who aren't logged in to Spotify in their browser only get 30-second previews (which also loop).
- The Spotify player has to stay visible on screen for music to play.

**Uploaded audio file**

- Starts automatically when you press Play and loops reliably.
- Use this if you want guaranteed autoplay and looping.

## What is and isn't saved

- **Saved in your browser:** greeting, name, number, theme colour, Spotify link, photo display mode and slide time. They are filled in again the next time you open the page in the same browser.
- **Not saved:** photos and uploaded audio files. Add them again after refreshing or reopening the page.

## Keyboard shortcuts

- **← / →** — previous / next slide (slideshow mode)
- **Esc** — close an enlarged photo

## Troubleshooting

- **No sound with Spotify:** press play on the Spotify player in the corner, and check you're logged in to Spotify in that browser.
- **Spotify player doesn't appear:** check the link was copied from Spotify's Share menu, and that you're online (the player loads from Spotify).
- **Photos missing after refresh:** photos aren't stored, so add them again.
- **Too many photos:** the maximum is 20. Extra photos are ignored.

## Sharing it

Send the `birthday-site.html` file to someone and they can open it and make their own. Because photos and audio aren't stored in the file, the page won't contain yours.
