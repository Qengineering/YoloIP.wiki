# Welcome to the YoloCam Wiki!
![output image]( https://qengineering.eu/github/YoloIPAdGitAd.webp )
**The Raspberry Pi 4 AI-powered monitor, connected to IP surveillance cameras with live feed, email notification and event-triggered GPIO/URL.**<br><br>
## Legacy camera stack
Please note all YoloCam variants work with the old camera stack, not the new libcamera software.<br>
We had to together a jigsaw puzzle to squeeze all the functionality into Raspberry Pi's limited resources.<br>
FFmpeg is the only streamer that uses the RPI's GPU, leaving the CPU free for deep learning tasks.<br>
However, FFMpeg, not yet upgraded to Bullseye, forces us to reactivate the 'old' legacy video stack.