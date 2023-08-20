## /usr/local/bin
![output image]( https://qengineering.eu/github/YoloIPusr_bin.webp )<br/><br/>
The programs found at `/usr/local/bin`
| Program |  Description |
| ------- |  ----------- |
| Alive | The software [watchdog](https://github.com/Qengineering/YoloIP/wiki/Alive). |
| ff* | FFmpeg tools (don't remove). |
| gpio | WiringPi software. |
| opencv* | OpenCV executables (don't remove). |
| setup_vars_opencv4.sh | OpenCV script (don't remove). |
| StartCam.sh | Start script, see [auto start](https://github.com/Qengineering/YoloIP/wiki/Autostart). |
| TestIPcam | The RTSP [test application](https://github.com/Qengineering/YoloIP/wiki/Connect-the-camera). |
| YoloIPcam | The YoloIP application. |

### StartCam.sh
```
#!/bin/sh
sleep 10
YoloCamRpi
```
Of course, the script needs to be executable.
```
sudo chmod 755 /usr/local/bin/StartCam.sh
```