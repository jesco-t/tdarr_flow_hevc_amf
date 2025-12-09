# GPU Enabled TDARR Transcoding Flow

![](https://img.shields.io/badge/tdarr-v2-orange) ![](https://img.shields.io/badge/verified-AMD%209060XT-ef0707) 

Complete tdarr transcoding flow for GPU transcoding with an AMD GPU that supports hevc_amf. Itstrips any subtitles from the container, re-orders the streams, changes container to MKV, transcodes as H.265 and notifies Radarr/Sonarr.

## Flow Sequence

* Check if input is already H.265 or AV1. If so then skip everything.

If the target bitrate is smaller than the current bitrate of the existing file, it skips the transcoding. Also it does not touch existing H.265 or AV1 files. And it doesn't try to transcode anything in .avi or .mpg (didn't work reliably for me).

## Key FFMPEG Command for AMD

It took a while to get right. The most important realization was that there is a customizable FFMPEG plugin for the flow. The line for FFMPEG command with AMF reads:

```
ffmpeg -c:v hevc_amf -rc 4 -quality quality -b:v 6000k -maxrate 9000k -qp_i 20 -qp_p 22 -g 240 -tier main -profile main
```

Bitrate and maxrate are set with user variables. The baseline bitrates are defined in the library - they need to be entered in bps.