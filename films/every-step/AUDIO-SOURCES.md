# Every Step audio sources

The notes, voicings and the score's timing are original to this film, and the score reads its
times from the picture's own events (`FEET`, `STOPS`, `LOOK`, `REPLAY`, the armadillo's path).
Two recorded instrument banks are embedded unchanged from films in the
[riso-windowseat](https://github.com/sevenevesai/riso-windowseat) kit, commit
`765630967e495c3fce8a5e3ce2175bb8069c79da`. The JSON payloads are byte-identical to theirs
(piano SHA-256 prefix `4479750d2fbed1d7`, strings `25f775fabf0977b2`).

## Piano

**Salamander Grand Piano V3**, recorded by **Alexander Holm**, under
[Creative Commons Attribution 3.0 Unported](https://creativecommons.org/licenses/by/3.0/).
Source: [sfzinstruments/SalamanderGrandPiano](https://github.com/sfzinstruments/SalamanderGrandPiano),
commit `3382bf9496bba2486f5ab0de55a264d1dfc38404` (a Yamaha C5, 48 kHz / 24 bit). The license
applies to the recordings and implies no endorsement of this film.

Changes, made by the kit's `films/window-seat/build-piano-bank.py`: 34 stereo recordings (MIDI
roots 33–81 in minor thirds, velocity layers 4 and 8), leading silence trimmed to 2 ms before the
attack, 5.5–7 s tails with a 120 ms fade, DC removed, stereo side reduced to 55%, body RMS
matched, encoded as 48 kHz Ogg Vorbis q6. This film adds no further sample edits; it plays the
bank through a low-pass, a damper envelope and the shared synthesised room.

## Strings

**VSCO 2 Community Edition** by Versilian Studios, under
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Recordings: Sam Gossner and
Simon Dalzell; sample cutting: Elan Hickler / Soundemote. Source: `sgossner/VSCO-2-CE`, commit
`440300901dfe9275fd84e0b7763af1f8443ae62e`. Its license is retained in `VSCO-LICENSE.txt`.
The bank is the one prepared by the kit's `films/roost/build-string-bank.py`: 21 recordings
(cello section ×8, solo contrabass ×5, solo violin ×8), 7.2 s each, tuned and levelled there.
Here the cello holds the low pedal through the well and the section; the violin sings the
wordless line from the out-breath to the closed eyes. Continuation bows enter 1.0–1.3 s into
the recording, past its own slow onset, so bow changes overlap without a dip.

## Procedural voices

Footfalls (`contact`), leaf rustles and crackles, the heartbeat (`sub`), breath, water drops,
wind, pine-needle hiss, coyote howls and yips, glints and the organ pedal are synthesised by the
project's seeded sound kit and this film's score functions. No field recordings are used.

Credits are visible below the player, embedded in exported WAV `LIST/INFO/ICMT` metadata and in
the delivered MP4. CC0 requires no attribution; it is kept for provenance. CC BY 3.0 does:
keep the piano credit when redistributing the film, its exports or the piano bank.
