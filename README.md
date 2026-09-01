# ffondue – crossfade with FFmpeg

`ffondue` (FFmpeg _fondu-enchaîné_) is a linear video editing tool, using a timeline to collate video segments with crossfades.

## Usage

    $ ffondue timeline.txt

## Timeline

The timeline is a text file with alternating lines of fade durations in seconds (`0`&nbsp;=&nbsp;cut) and filenames. The first number is for the initial fade-in, the last one for the last fade to black. 

### Example

    5
    A Video.mp4
    2
    Another Video.mp4
    0
    Cut.mp4
    0
    Final Video.mp4
    5

## How it works

`ffondue` splits each file in three parts: fade-in, plain, and fade-out, processes the fades, then merges the previous fade-outs with the current fade-ins. These segments are then assembled together, in a video file named after the timeline: `timeline.txt` will give `timeline.mp4`. Audio is processed separately due to shenanigans when using different FFmpeg filters simultaneously.

### Video file specs

Video segments should share the same geometry and frame rate. An audio stream should be present, although the code can handle isolated video-only segments (not the first one).

## Variables

Configuration currently happens in the source. 

`DEBUG`: `1` displays video and audio processing commands.

`FLOG`: `/tmp/ffondue.log` by default. `/dev/null` for no logs. Very verbose and very messy, but useful in case of an error.

`OPTIONS`:  `ffmpeg` options to use. High quality by default, change to something like `-c:v libx264 -preset medium -crf 30` for faster tests. See the [FFmpeg documentation](https://trac.ffmpeg.org/wiki/Encode/H.264).

`WAVRATE`: audio bitrate. `44100` (CD) by default, but you might want `48000` for higher quality. 

## Notes

`ffondue` needs `ffmpeg`, `sox`, and `lame`.

Install with<br>
`sudo install -m 755 ffondue /usr/local/bin`

The `fade` option of `xfade` is used. Sorry, no fancy transitions _à la_ 80s music videos are available here.

Works on Linux, probably on MacOS. The code depends on FFmpeg's stability (argument handling, filters…), meaning it can break depending on your version. A lot of examples found either on Reddit or FFmpeg's own documentation don't work with mine (8.0.1).
