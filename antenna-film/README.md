# Antenna Theory - full film (1920x1080, 30 fps, AV1, 44:46)

41 playable parts, play in order (part01 ... part41). Kokoro am_michael narration, about -16.4 LUFS.
AV1 needs a recent player (VLC, current Chrome/Edge/Firefox).

## Join into one file (needs ffmpeg), Windows Command Prompt
    (for %i in (Antenna_Theory_1080p30_AV1_part*_of_41.mp4) do @echo file '%i') > list.txt
    ffmpeg -f concat -safe 0 -i list.txt -c copy Antenna_Theory_full_1080p30_AV1.mp4

## Linux / Mac
    for f in Antenna_Theory_1080p30_AV1_part*_of_41.mp4; do echo "file '$f'"; done > list.txt
    ffmpeg -f concat -safe 0 -i list.txt -c copy Antenna_Theory_full_1080p30_AV1.mp4

Status of the underlying film: NOT FULLY VERIFIED (audio not listened to by the author of the render, figures not compared with the original guide, no lecturer review).
