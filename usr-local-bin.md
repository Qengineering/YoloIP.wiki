## /usr/local/bin
![output image]( https://qengineering.eu/github/YoloIPusr_bin.webp )<br/><br/>
The programs found at `/usr/local/bin`
| Program |  Description |
| ------- |  ----------- |
| Alive | The software watchdog. |
| ff* | FFmpeg tools (don't remove). |
| gpio | WiringPi software. |
| opencv* | OpenCV executables (don't remove). |
| setup_vars_opencv4.sh | OpenCV script (don't remove). |
| StartCam.sh | Start script, see [auto start](https://github.com/Qengineering/RPiMotionCam/wiki/Auto-start#auto-start). |
| YoloCamRpi |:heavy_check_mark:|:heavy_check_mark:| The YoloCam application. |

### Google.sh
```
#!/bin/sh

# wait 3 Sec to stop the recorder
sleep 3
# copy the file
gdrive files upload $1
# see if we need to delete the original
if [ $2 -eq 1 ]; then
    rm $1
fi
```
### MkRecDir.sh
```
#!/bin/sh
if [ ! -e $1 ]; then
    sudo mkdir -p $1
    sudo chown -R www-data:www-data $1
    sudo chmod -R a+rwx $1
fi
```
### StartCam.sh
```
#!/bin/sh
sleep 10
YoloCamRpi
```
Of course, all three scripts need to be executable.
```
sudo chmod 755 /usr/local/bin/Google.sh
sudo chmod 755 /usr/local/bin/MkRecDir.sh
sudo chmod 755 /usr/local/bin/StartCam.sh
```