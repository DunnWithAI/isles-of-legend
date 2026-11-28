# Isles of Legend 2

The sequel to Isles of Legend: the same islands, now with a full story. Ten years after the Hollow King was defeated, he returns, takes the Temple and turns the sky black. The hero frees each island one chapter at a time, collects the six Legend Stones, rescues the brave souls and faces the Hollow King at the Hollow Fortress.

Story by Henry.

Like the first game, the whole game is one file, `index.html`. It needs no build step and has no dependencies to install.

## Run it locally

```sh
cd isles-of-legend-2
npx serve .
# or
python3 -m http.server 8000
```

## Hosting

Copy `index.html` (and `thumb.jpg` if you want the preview image) to any static host, such as its own subfolder of the Arcade site on Cloudflare Pages. At runtime it loads three.js r128 from `cdnjs.cloudflare.com` and the Pixelify Sans font from Google Fonts. Allow those origins in a strict Content Security Policy, or vendor three.js locally.

## What works outside Claude

| Feature | Inside Claude | Static hosting |
|---|---|---|
| The whole game: story, all 11 chapters, Creative and Survival, saving | ✅ | ✅ (localStorage key `isles-of-legend-2-v1`) |
| Narrator voice in the intro video | ✅ (Claude text-to-speech) | ⚠️ captions only, no voice |

The intro's narration uses `claude.use('tts')`. When that isn't available, the video still plays with on-screen captions. The file also contains leftover, inactive code from the first game's multiplayer (`claude.use('room')`, `'db'`, `'desktop'`). All of it switches itself off when those aren't available.

To add narration on the web, swap the `CINE.tts` call in `nextShot()` for the browser's `speechSynthesis` API.

## Modes

- **Survival** is the story game: the sky is black until you free each island, monsters roam, bosses count hits, and the first chapter starts after the intro video.
- **Creative** is a free sandbox, as if you had already won: a normal day/night cycle, every island open, no curses or bosses, and flying and building.

## Chapters

1. Meadow Isle: The Lost Princess (Grukk the ogre)
2. Desert Isle: The Stolen Sunstone (the Sand Beast)
3. Forest Isle: The Withered Forest (three guardians, then the Withered King)
4. Snowpeak Isle: The Melted Mountain (the Magma Golem)
5. Swamp Isle: The Witch's Apprentice (Mirelurk; Pip brings back the brave souls)
6. Blossom Isle: The Three Bells
7. Misty Isle: The Ghost of Old Ashford (the Gray Lady)
8. The Gloomlands: The Rebellion (the Gloom Beast)
9. Temple Island: The Broken Seal (Vex, the Hollow King's apprentice)
10. Volcano Isle: The Iron Warden
11. The Hollow Fortress: the final battle against the Hollow King, with the brave souls fighting beside you

## Controls

| Action | Key |
|---|---|
| Move | WASD |
| Sprint | Shift, or double-tap W |
| Jump | Space |
| Fly (Creative only) | F |
| Look around | Click the game to lock the mouse |
| Break blocks, hit enemies | Left click or Q |
| Place blocks, open doors | Right click or B |
| All blocks | E |
| Map | M |
| Story log | J |
| Outfits | O |
| Third-person view | V |
| Go home | H |
| Sound on/off | N |
| Pause | Esc |

Touch controls appear on phones and tablets.
