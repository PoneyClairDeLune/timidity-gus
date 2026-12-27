# TiMidity GUS
🎵 GM1 MIDI playback via TiMidity++ with the actual Gravis UltraSound patch set. Config files are licensed under the CC BY-SA 4.0 licence, the included `.PAT` files however are not covered.

Launch TiMidity++ with the following command in the folder of the extracted artefact (or `build`) to open ALSA MIDI ports for GUS MIDI playback.

```sh
timidity -s 48kHz -iA -Os -c TMGUS_hi.cfg # Higher-quality official Gravis patches.
timidity -s 48kHz -iA -Os -c TMGUS_lo.cfg # Lower-quality official Gravis patches.
```