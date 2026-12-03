# Cross-Game Music 0.1.36 (beta)

Play the music of one Pokémon game while you play another. Pick a complete soundtrack (for example, play Red with the Emerald soundtrack), shuffle between all your games, or choose individual tracks per category, per song or per place. New in 0.1.36: add your own music with **custom soundtrack packs** (OGG, MP3 or WAV).

**Incompatible with Bicycle Plus. Disable Bicycle Plus while using this mod.**

## Features

- **Soundtrack:** replace all music with the soundtrack of any imported Gen 1–3 game. In Kanto, each place plays the chosen game's music for that same place (Pewter City with Gold plays Gold's Pewter music; Route 3 with Red plays Red's Route 3 music). Everywhere else songs are matched by role, so towns get town music, routes get route music, wild battles get wild battle music, and so on. With a Gold/Silver/Crystal soundtrack, battles in the Kanto games (Red/Blue/Yellow, FireRed/LeafGreen) use GSC's Kanto battle themes, and other games use the Johto ones. The song when a trainer spots you follows the trainer: with a Gold/Silver/Crystal soundtrack a Lass gets the Lass song, a Super Nerd the Pokémaniac song, a Rocket the Rocket song, and so on.
- **Shuffle mix:** every new song comes from a random imported game, still matched by role. Every time you enter a building or walk onto another route, a new song is rolled, even where the game would keep the same song. Turn it on or off from the home screen; turning it off returns to the soundtrack you had before.
- **Random mix:** everything random. Every song becomes any track from any imported game, whatever it replaces: a battle can get a Pokémon Center theme, a town can get the Champion battle. Jingles count too: Level Up, healing, capture and other short melodies can all come up. Only sound effects, silent entries and broken songs are left out. It rolls at the same moments as Shuffle mix and overrides your own category, tune and place choices while it is on; they come back when you turn it off.
- **Skip song:** in Shuffle mix or Random mix, play another song right now (menu row, or the Skip button in the WoobOS Music app). The song playing is never restarted.
- **Random scope:** choose what Random mix changes: everything, only battles, or only the field. What it does not cover plays your soundtrack and your own choices as usual.
- **Favorites and blocked songs:** in any track list, press **START** to mark a track as a favorite (♥) or block it (✕). In Shuffle and Random mix, favorites come up about three times as often and blocked songs never play. **This song** on the home screen marks the song playing now, and **Marked songs** lists every mark. Your own soundtrack, category, tune and place choices are never affected by marks.
- **Share setup:** export your music choices as a small setup pack (a mod ZIP) to share, import other players' packs in the launcher, preview a setup before applying it, and restore your own setup afterwards. Favorites, blocked songs and volumes always stay yours.
- **Song popup:** when a new track starts, a small popup shows the track and its game for about 3 seconds, in the style of the game you are playing. On a tall phone screen it sits in the space above the game; otherwise it slides in at the top, after the game's location name (Gen 3) has gone. It never pauses or blocks anything, does not show again when the same track starts over, and can be turned off in the menu.
- **Game volume:** make one game's music louder or quieter (50% to 140%), to even out Game Boy and GBA soundtracks. **A** louder, **START** quieter.
- **By category:** set a track for one role (Intro, Wild battle, Gym Leader battle, Cycling, Surfing, Pokémon Center, …) from any imported game. A category can also follow one game's whole soundtrack (**Game soundtrack**): for example battles from Emerald and towns from Gold.
- **This tune:** change just the song that is playing right now.
- **This place:** give the current map its own track. Battles fought there still use the battle music.
- **Jukebox:** listen to any imported track. The preview ends when you leave the music menu.
- **Gen 2 radio:** the Pokégear and house radios play each program (Pokémon March, Lullaby, Oak's Pokémon Talk, the Poké Flute, …) in the chosen soundtrack's version when it has one, and the original program otherwise.
- **Custom soundtrack packs:** add your own music (OGG, MP3 or WAV) as a separate pack mod. A pack is one more soundtrack: pick it as your soundtrack, for a category, a tune or a place, play it in the Jukebox, and mark its tracks. Tracks can have an intro that plays once and a loop that repeats without a gap. Anything a pack doesn't cover plays the original music, and a pack that is turned off keeps your choices until it's back. See **Custom soundtrack packs** below.
- Cycling, Surfing, battle and field music follow the game's own transitions.
- Music you have not mapped keeps the original song.

## Custom soundtrack packs

A soundtrack pack is a small mod with your own music (OGG, MP3 or WAV) that Cross-Game Music plays like one more game. Only use music you have the right to use.

To make one, start from the **soundtrack pack template** (`CGM-Soundtrack-Pack-Template.zip`, a ready-to-import example pack with two original tunes):

1. Change the pack's `id` and `name` in `manifest.json`.
2. Put your music in the `music` folder.
3. In `soundtrack.lua`, list your tracks (with optional intro and loop points) and say where they play:
   - **categories**: a kind of music, in every game (Small town, Route, Wild battle, …),
   - **places**: one map (Pallet Town, Route 1, …); **This place → Name for packs** shows a map's name,
   - **songs**: one exact song; **This tune → Name for packs** shows a song's name.
4. Zip the folder, import it in the launcher, turn it on and restart the game.

Anything a pack doesn't cover plays the original music. **Pack coverage** (on the home screen and in the WoobOS app) shows what each pack covers in the game you're playing, what's still missing and any mistakes. If a pack is turned off, your choices are kept until it's back.

The full step-by-step guide, with Android tips, is in [docs/SOUNDTRACK_PACKS.md](docs/SOUNDTRACK_PACKS.md).

## WoobOS Music app (optional)

With [WoobOS](https://github.com/poooooby/woob_os) installed (Gen 3), its PC desktop gets a **Music** app with everything inside it, in WoobOS's look: what's playing (progress bar, mark, Stop for a jukebox song), Soundtrack, Shuffle mix, Random mix, Random scope, Skip song, the Jukebox, Song popup, Game volume, Marked songs, By category, This tune, This place, Share setup and Reset, plus Pack coverage when you have a soundtrack pack. It shares every setting with the music menu, never restarts a song while you browse, and leaves the music playing when you close it. A jukebox song started there plays on until you press Stop. WoobOS is not required.

## A menu for each generation

The music menu is drawn in the style of the game you are playing:

- **Gen 1 (Red / Blue / Yellow):** classic boxes in the game's font. Each setting shows its value on the line below, like the game's OPTION screen, and the text box at the bottom shows what is playing.
- **Gen 2 (Gold / Silver / Crystal):** a radio. **LEFT / RIGHT** tunes the station: the game's own music, Shuffle mix, Random mix, then every imported game. **A** opens the options. The soundtrack list doubles as the station list.
- **Gen 3 (FireRed / LeafGreen / Ruby / Sapphire / Emerald):** the blue help bar and the game's own window frames (the frame style picked in Options) and font, a now-playing card, and a description of the highlighted option.

### Picking a track

The track picker is one screen in every generation:

- **LEFT / RIGHT** switches between games. It opens on the game that is playing.
- **SELECT** plays the highlighted track; **A** sets it. **B** backs out and brings back the music you had.
- **START** marks the track: favorite, blocked, or unmarked.
- The lists include jingles too, so every track the mixes can play can be marked.
- In the Jukebox, **A** plays the track.

## Opening the menu

- **START → MUSIC** in Gen 1, Gen 2 and Gen 3.
- **OPTIONS → CROSS-GAME MUSIC** in the game's options screen.
- **OPTIONS** on this mod in the launcher's mod manager.

## Installation

1. Import every game whose music you want to use in the Gen1Recomp launcher first. A game that has not been imported shows as **MISSING**. Once imported, it appears the next time you open the music menu.
2. Zip this single `cross_game_music` folder and import the ZIP through the Gen1Recomp launcher.
3. Disable Bicycle Plus if it is installed.
4. Optional: import soundtrack packs (see **Custom soundtrack packs**). A pack needs Cross-Game Music; without it, the launcher says so.

## Notes

- Music only changes on game events: a new song from the game (such as a battle starting) or a map change (route, building, town, cave, warp). A short track that does not loop (a jingle or fanfare) simply plays again from the start until the next game event. A song ending or looping never counts as an event.
- Music playback is kept separate from the game: a track ending never touches battles, messages, scripts or map transitions. The now-playing bar and track-length measuring are display-only.
- Settings are saved immediately in the mod's cache.
- The now-playing bar (Gen 1 text box, Gen 2 radio, Gen 3 card) shows how far into the track you are. Each track's length is measured the first time it plays; after the first play-through a looping song continues from its loop point, so the bar jumps back to there.

## Known limitations

- **Incompatible with Bicycle Plus.** Disable Bicycle Plus while using this mod.
- This is a beta: custom soundtrack packs are new. Please report problems with the pack, the game and the platform (PC or Android).
- Soundtrack packs play OGG, MP3 and WAV only (not FLAC, M4A or others), and changes to a pack need a restart of the game.
- A pack's places are exact maps: a town's name doesn't cover its buildings (the town's category does).
- Pack coverage for FireRed, LeafGreen, Ruby, Sapphire and Emerald is an estimate, because their music lists also contain songs from other games.
- Loop tags inside audio files (such as `LOOPSTART`) are not read: write the loop points in `soundtrack.lua`.
- Very large packs: the launcher reads the whole ZIP while importing; keep each pack under about 100 MB.

See [CHANGELOG.md](CHANGELOG.md) for the version history, and [CREDITS.md](CREDITS.md) and [LICENSE.MD](LICENSE.MD) for attribution and licensing.
