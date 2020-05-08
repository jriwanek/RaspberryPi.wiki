    for codec in AGIF FLAC H263 H264 H265 MJPA MJPB MJPG MPG2 MPG4 MVC0 PCM THRA VORB VP6 VP8 WMV9 WVC1; do \
        echo -e "$codec:\t$(vcgencmd codec_enabled $codec)" ; \
    done

|  ID  | Name                                                       | Paid |
| ---: | :--------------------------------------------------------- | :--: |
| AGIF | Animated GIF                                               |      |
| FLAC | Free Lossless Audio Codec                                  |      |
| H263 | H.263                                                      |      |
| H264 | H.264 / MPEG-4 Part 10, Advanced Video Coding (MPEG-4 AVC) |      |
| MJPA | Apple Motion JPEG A                                        |      |
| MJPB | Apple Motion JPEG B                                        |      |
| MJPG | MJPEG                                                      |      |
| MPG2 | MPEG-2                                                     | [Yes](https://www.raspberrypi.com/mpeg-2-license-key/)  |
| MPG4 | MPEG-4                                                     |      |
| MVC0 | Multiview Video Coding                                     |      |
| PCM  | Pulse-code modulation                                      |      |
| THRA | Ogg Theora                                                 |      |
| VORB | Ogg Vorbis                                                 |      |
| VP6  | On2 TrueMotion VP6                                         |      |
| VP8  | Google VP8                                                 |      |
| WMV9 | Windows Media Video 9 / SMPTE 421M / VC-1                  | Yes  |
| WVC1 | Windows Media Video 9 Advanced Profile		            | [Yes](http://www.raspberrypi.com/vc-1-license-key/)  |
