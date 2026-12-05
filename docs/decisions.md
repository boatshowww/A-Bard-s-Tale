# Decisions log

Newest first.

## 2026-12-05: Stealth
- Sneak is a mode you toggle with a button (Elder Scrolls style).
- Detection depends on base stealth skill, line of sight, obscuring terrain, darkness, and noise (from movement speed and gear).
- Detection is shown by an eye over each NPC's head: gray, brightening as awareness grows, flashing red on detection.
- Breaking line of sight makes awareness fade on a timer, and a higher stealth stat makes it fade faster.
- No bow in the starting gear. You start with only a dagger.
- Food comes mainly from preparation and trade. Trapping and foraging are optional skills you can learn.

## 2026-12-05: Music minigame
- Songs = a short classical tune snippet (free for commercial use) + short stanzas of lyrics.
- Lyrics are built from pre-written options in a tonality the player chooses, or written freely by the player.
- The player chooses a starting instrument and collects more over time.
- Optional nightly practice raises performance skill.
- Audio: transpose the original public-domain sheet music for each in-game instrument. No external recordings.
- The game displays the sheet music so players see written music.

## 2026-12-05: Initial design direction
- Working title *A Bard's Tale* (expected to change).
- Genre: GBA-style top-down action RPG, Zelda-like, built around spells and stealth instead of swordplay.
- Setting: Dark Age Wales and southern England, Arthurian legend, with Arthur as the Romano-British Artorius.
- Core loop: wilderness → town (inn, performing, quests) → end-of-day skill tasks.
- Survival elements: day/night, hunger, sleep.
- Morality (protect vs. subjugate) is a core system.

## 2026-12-04: Tech and tooling
- Engine: Unity 6 LTS (Personal), C#, Universal 2D template.
- GBA look: Point filter, no compression, 16 PPU, Pixel Perfect Camera (~240×160 reference, or 400×240 for phones).
- Input System with Move/Confirm/Cancel/Menu actions. Keyboard, gamepad and touch.
- Source control: private GitHub repo, Unity .gitignore, Git LFS for art and audio.
- Targets: iOS and Android. Testing with Device Simulator, WebGL for iPhone Safari, and TestFlight later.
