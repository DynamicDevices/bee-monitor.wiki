
# FFMPEG

Nice stream for testing a video source with an audio sine wave and per-second beep (Raspberry Pi Specific due to use of `h264_omx` encoder)

```
ffmpeg -f lavfi -i testsrc=size=1280x720:rate=25 -f lavfi -i sine=f=440:b=4 -shortest -codec:v h264_omx -b:v 2048k -c:a aac -b:a 128k -f flv rtmp://${STREAM_URL}/${STREAM_KEY}
```