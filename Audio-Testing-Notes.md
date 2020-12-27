## Getting Started

So I want to look at audio analysis. Some folks on Twitter have recommended GNU Octave & Waterfall Plots.

Before I get started I want to try some basic things to get a handle on creating some simle test cases for later.

Firstly I thought it would help to know how to generate an audio file with a sine wave at a certain frequency. Googling around I see I can create a 1kHz sine wave for 5s using `FFMPEG` like this

```
ffmpeg -f lavfi -i "sine=frequency=1000:duration=5" -c:a pcm_s16le sing_test.wav
```

I like the OpenSource (Audacity)[https://www.audacityteam.org] audio tool and I am sure it can do lots of things I am unaware of. So I tried loading my sine-wave WAV file into it...

![]( https://i.ibb.co/HFHG7ng/Screenshot-from-2020-12-27-17-54-46.png)

So that looks pretty good. Next I thought I would try plotting the spectrum for this

![](https://i.ibb.co/xYbmmjT/Screenshot-from-2020-12-27-17-57-32.png)

So that all looks pretty good and I reckon I can move onto the next step