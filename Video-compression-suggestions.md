This page is meant to be a largely _living document_, describing approaches for how to better compress video data for distribution on Cacophony.  After all, the tighter your compression, the more likely it is to remain in the caches of your followers, meaning it will replicate faster to new followers and will be highly available.

### My current approach (Ubuntu 20.04)

Personally, I don't have any fancy video hardware or software for the videos I am recording.  I tried just pulling directly from the Video4Linux device, which had options for some very high quality video, but integrating audio with this worked very poorly.  I hope that I can figure out a better way to use this, in the future, as I suspect it is the best option.

So, in the meantime, I am just using Cheese to capture the video and audio.  This captures as a `webm` file, which is good for Cacophony use-cases.

However, the data is very large and the quality is poor due to my webcam's quality, anyway.  As a result, I found that I could find a better than 10x size savings with only minimal reduction of video quality with ffmpeg:

```
ffmpeg -i input_video.webm -c:v libvpx-vp9 -b:v 256k -c:a libopus -b:a 32k output_video.webm
```

More ideas will be added, as I find them or receive suggestions.