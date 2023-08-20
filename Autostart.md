## Autostart
The autostart is defined in `/etc/xdg/lxsession/LXDE-pi/autostart`<br/>
Once opened you see:
```
@lxpanel --profile LXDE-pi
@pcmanfm --desktop --profile LXDE-pi
@xscreensaver -no-splash
@lxterminal -e /usr/local/bin/StartCam.sh
```
The last line starts the StartCam.sh script. You may remove this line.<br/>
Do not alter the others because the RPi desktop needs them to start properly.<br/><br/>
StartCam.sh
```
#!/bin/sh
sleep 10
/usr/local/bin/YoloIPcam
```
The simple script waits for 10 seconds to give the RPi time to establish the internet and mail connection.<br/>
After this time, it starts YoloIPcam, also located in `/usr/local/bin`.

Before you can use StartCam.sh make it executable with
```
sudo chmod 755 /usr/local/bin/StartCam.sh
```
## Desktop icon
The desktop icon is defined in `~/Desktop/Camera.desktop`<br/>
```
[Desktop Entry]
Version=1.1
Type=Application
Encoding=UTF-8
Name=YoloIPcam
Comment=Yolo IP camera
Icon=/home/pi/software/YoloIPcam/YoloIPCamIcon.png
Exec=lxterminal -e /usr/local/bin/YoloIPcam
Name[en_GB]=YoloIPcam
```
Before you can start the application by clicking the icon, you need to allow action in the _File Manager_.<br/>
Go to menu option `Edit->Preferences`, here check `Don't ask options on launch executable file`<br/>
![output image]( https://qengineering.eu/images/IconStartExploderMotion.webp )<br/>
## Menu icon
The menu entry is defined in `/usr/share/applications/motion-cam.desktop`<br/>
```
[Desktop Entry]
Name=Yolo IP camera
GenericName=Yolo IP camera
Comment=Yolo IP camera
Exec=lxterminal -e /usr/local/bin/YoloIPcam
Icon=/home/pi/software/YoloRpiCam/YoloIPCamIcon.png
Categories=AudioVideo;
Terminal=false
Type=Application
```