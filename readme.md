# GPU Enabled TDARR Transcoding Flow

![](https://img.shields.io/badge/tdarr-v2-orange) ![](https://img.shields.io/badge/AMD-9060XT-ef0707) 

Require AMD AMF GPU. The most important line is the FFMPEG command:

```
ffmpeg -c:v hevc_amf -rc 4 -quality quality -b:v 6000k -maxrate 9000k -qp_i 20 -qp_p 22 -g 240 -tier main -profile main
```

Bitrate and maxrate are set with user variables.