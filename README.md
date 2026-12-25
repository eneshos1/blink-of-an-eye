# In the Blink of an Eye

An ASCII animation written in Python. An eye opens, the camera falls into its pupil,
Michelangelo's *Creation of Adam* assembles out of atoms, the fingertips touch,
divine light shatters the painting, and the whole universe turns out to be one blink.

![preview](preview.gif)

Every frame is drawn by code at run time, and the choir soundtrack is synthesized
with NumPy (no video or audio files).

## Run

```
pip install -r requirements.txt
python eye_universe.py
```

`r` restart · `m` mute/unmute (restarts) · `Esc` quit

Requires Python 3 with Tkinter. Sound uses `winsound` on Windows, `afplay` on macOS
and `aplay` on Linux.

## Credits

- Painting: Michelangelo, *The Creation of Adam* (public domain).
- Closing titles: pre-rendered with the [Cinzel](https://fonts.google.com/specimen/Cinzel) typeface (SIL OFL).
- Built with AI assistance (Claude).
