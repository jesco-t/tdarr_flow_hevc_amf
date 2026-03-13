# GPU Enabled TDARR Transcoding Flow

![](https://img.shields.io/badge/tdarr-v2-orange) ![](https://img.shields.io/badge/verified-AMD%209060XT-ef0707) 

Complete tdarr transcoding flow for GPU transcoding on a node with an AMD GPU that supports hevc_amf. It strips any subtitles from the container, re-orders the streams, changes container to MKV, transcodes as H.265 and notifies Radarr/Sonarr. Audio is not touched.

[https://home.tdarr.io](https://home.tdarr.io)

## Flow Sequence

* Check if input is already H.265 or AV1. If so then skip everything.
* Check if input is .avi or .mpg. If so then skip everything (transcoding doesn't work reliably with those containers for me).
* Strip subtitles from video file. Optionally, export subtitle streams as .srt for later use.
* Select proper bitrate (average rate) and and bitrate_max (maximum allowed rate) depending on resolution. The bitrates are variables in the library.
* Check if source file bitrate is larger than target bitrate. If so, it skips the transcoding.
* Set output container to .mkv and reorder streams for maximum compatibility.
* Transcode using an AMF enabled GPU worker (e.g. on a node on your desktop).
* Remove any embedded images in the final file.
* Check if file size is at most 90% of the source file. If it larger than 90% then discard the transcoded file.
* Notify Radarr or Sonarr depending on library variable.

## Screenshots

[<img src="images/flow-step-1.jpg" height="300" />](images/flow-step-1.jpg)
[<img src="images/flow-step-2.jpg" height="300" />](images/flow-step-2.jpg)
[<img src="images/flow-step-3.jpg" height="300" />](images/flow-step-3.jpg)
[<img src="images/flow-step-4.jpg" height="300" />](images/flow-step-4.jpg)

## Installation

Import the JSON code for each step into tdarr by going into the **Flow** section, **Flow +** and then **Import JSON Template**. You can copy and paste the JSON into the textbox. In the **Library** you can then select the starting flow step under **Transcode**.

Bitrate and maxrate are set with user variables. The baseline bitrates are defined in the library - they need to be entered in bps.

| variable          | value    | comment  |
| ----------------- | -------- | -------- |
| bitrate_2160p     | 24000000 |          |
| bitrate_2160p_max | 30000000 |          |
| bitrate_1080p     | 6000000  |          |
| bitrate_1080p_max | 9000000  |          |
| bitrate_720p      | 3000000  |          |
| bitrate_720p_max  | 4500000  |          |
| bitrate_576p      | 1500000  |          |
| bitrate_576p_max  | 2250000  |          |
| bitrate_480p      | 1250000  |          |
| bitrate_480p_max  | 1750000  |          |
| library_type      | movies   | or shows |

## Key FFMPEG Command for AMD

It took a while to get right. The most important realization was that there is a customizable FFMPEG plugin for the flow. The line for FFMPEG command with AMF reads:

```
ffmpeg -c:v hevc_amf -rc 4 -quality quality -b:v 6000k -maxrate 9000k -qp_i 20 -qp_p 22 -g 240 -tier main -profile main
```

*Parameter explanations* 

* `rc 4`

For AMF, this is the best quality-oriented rate control. AMF RC mode 4 (vbr_quality) often gives noticeably better results than plain VBR or CBR.

* `quality quality`

Enables AMF’s quality-first path.
This improves detail retention but uses more GPU cycles.

* `b:v` + `-maxrate`

AMF HEVC benefits heavily from setting both, target and allowed spike. AMF without -maxrate can bitrate-spike massively.

* `qp_i` / `-qp_p`

AMF doesn’t expose full advanced tuning like NVENC, but fixed QP suggestions help stabilize quality. AMF ignores B-frame QP because HEVC B-frames = unsupported.

* `g 240`

Reasonable GOP length for streaming or local archive. You may shorten this to -g 120 if you want more frequent IDR frames.