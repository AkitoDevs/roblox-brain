---
title: Mixing and ducking tips (unverified)
topic: scripting/audio-mixing-tips
scope: generic
source: community-lesson
tags: mixing duck ducking loudness normalise mono phone speaker licence voice routing
---
# Audio mixing and sound-key tips

Lines labelled **Unverified tip:** are marked that way because they come from outside reading and have not been tested by us (and nothing was listened to).

- **Unverified tip:** make ducking a named request with an expiry. A system asks "lower music by this much for this long" and the mixer restores the level when the request ends, so a cancelled scene can't leave the music quiet.
- **Unverified tip:** normalise loudness across your sound effects so a new sound isn't louder than the rest, and check the mix in mono on a phone speaker, since many players listen that way.
- **Unverified tip:** give each sound key (a name in a lookup table) one job. A key reused for several purposes makes later swaps risky.
- **Unverified tip:** for voice or sung content, keep a note of where it came from and its licence before using it in a game.
- **Unverified tip:** route a group of sounds by setting each Sound's SoundGroup property; parenting a Sound under a SoundGroup instance is not reported to do the routing.
- **Unverified tip:** audition ambient loops (water, fire, wind) before choosing them, since many fade in or out, jump in level at the loop seam, or are short enough to repeat audibly. Play each candidate through an AudioPlayer wired to an AudioAnalyzer (works in Edit with no output) and sample `RmsLevel` and `PeakLevel`. Compare the start level with the end level for the seam, look for a fade in the first second, and weigh steadiness and crackle. Trim fades with the Sound's `LoopRegion`.

Check Roblox's audio asset rules (what you may upload and use) in the official documentation before shipping any audio.
- **Unverified tip:** a freshly created Sound can start a few hundred milliseconds late if no other Sound with that SoundId exists on the client, even when the asset played earlier. Keep one silent, never-played holder Sound per short sound id alive on each client (for example in a folder under SoundService), including ids that appear at runtime. Skip holders for long assets such as music.
- **From the Roblox docs (not tested by us):** several short effects can share one upload. Leave silent gaps between them, turn on `PlaybackRegionsEnabled` on a cloned Sound, and set `PlaybackRegion` to that effect's start and end in seconds. It stops exactly at the end. Equal start and end values switch the region off.
