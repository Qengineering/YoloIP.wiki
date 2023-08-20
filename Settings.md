## Settings
Settings are found at `/mnt/WRdisk/settings.txt`.<br/>
The `/mnt/WRdisk/` location is the only folder which can be written even with the overlay function active. All the other folders will not hold their data after a reboot. See the [overlay](https://github.com/Qengineering/YoloIP/wiki/Overlayhttps://github.com/Qengineering/YoloIP/wiki/Overlay) item for more information.<br/><br/>
:point_right: Because the settings are loaded during booting, changes will not take effect until you restart your YoloIP.<br><br>
![output image](https://qengineering.eu/images/WRdiskYoloCam.png)<br/><br/>
You have the following settings:<br/>

| Setting | Default | Description |
| ------- | :---: | ----------- |
| [Section1] | | Identifier, don't change. |
| NrCams | 1 |Number of cameras to be monitored. |   
| email | none | Your personal e-mail address where the e-mails will be sent. `None` disables email notifications. |
| gmail | none | Your Gmail account is used for re-directing emails. |
| no_sec_mail | 90 | After an email is sent, no second email within `x` seconds.<br/>(No need for an avalanche of emails once your kid has let the dog loose in the backyard). |
| print_out | 1 | `1` prints the detected objects on the terminal screen, `0` disables printing. |
| show_out | 1 | `1` shows the camera recording with objects on Rpi, and `0` hides the window. |
| guard_temp | 1 |`1` activates overheating protection (above 75 °C, fewer frames are analyzed), '0' disables protection.|
| [mjpeg_port](https://github.com/Qengineering/YoloIP/wiki/Remote-viewing) | 8090 | Port number for remote viewing with a browser in your network.<br>`0` disables the function. |
| alive | 1 |  `1` enables software watchdog. Highly recommended! `0` disables the watchdog. |

