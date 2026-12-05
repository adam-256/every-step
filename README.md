# Every Step

A two-minute risograph film of an off-trail walk across the Seven Hollows sandstone glade in
Petit Jean State Park, Arkansas, adapted from the guide *Every Step: Conscientious Hiking in the
American West*. It is seen through the walker's eyes: a sole-shaped patch of light marks where
each step will land, on bare rock between the lichens, and the boot comes down inside it.

Open `films/every-step/index.html` in a browser. It is one self-contained page that draws every
frame in Canvas 2D and renders its own score; press **Sound** to hear it. Nothing loads from the
network.

- `films/every-step/FILM.md`: the design, the measurements, what was and was not reviewed, and
  the film's weakest moments.
- `films/every-step/AUDIO-SOURCES.md`: the recorded instruments and their licences.
- `tools/`: the [riso-windowseat](https://github.com/sevenevesai/riso-windowseat) harness used
  to inspect, verify and export it (`tools/README.md`).

To check and export it yourself:

```
cd tools && npm install && npm run setup
node verify.mjs ../films/every-step/index.html
node audio.mjs ../films/every-step/index.html --engine firefox --twice
node render.mjs ../films/every-step/index.html --fps 30 --size 1080 --engine firefox
```

The export lands in `out/every-step.mp4` (git-ignored).

Sound: piano from Salamander Grand Piano V3 by Alexander Holm, CC BY 3.0, adapted; strings from
VSCO 2 Community Edition by Versilian Studios, CC0.
