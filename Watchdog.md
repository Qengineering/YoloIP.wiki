## Watchdog.

It might happen that your Raspberry Pi stops working for no reason at all. The screen is frozen, mouse nor the keyboard is working.<br>
Even our _Alive_ safeguard can't restart the Rpi.<br>
That's why we advise you to use the watchdog found in the Raspberry Pi hardware; it's the only way to get the RPi up and running again.<br>

### Install the watchdog.
1) Enable the watchdog in the configuration by adding an extra line at the end.
```
$ sudo nano /boot/config.txt
# add 
dtparam=watchdog=on
# save and close with <Ctrl>+<X>, <Y>, <Enter>
```
![image](https://github.com/Qengineering/YoloIP/assets/44409029/04794ff7-dc4b-4d7e-927e-772d1ea995c3)<br/><br/>
2) Download the watchdog.
```
$ sudo apt-get update
$ sudo apt-get install watchdog
```
3) Configure the watchdog.
```
$ sudo nano /etc/watchdog.conf
# enable the device

```

![image](https://user-images.githubusercontent.com/44409029/124446101-64b3f600-dd80-11eb-9385-eee4fd730268.png)<br/><br/>
4) Give your key, and wait a couple of seconds to let the RPi establish the connection.<br/><br/>
![image](https://user-images.githubusercontent.com/44409029/124447227-74800a00-dd81-11eb-9c47-bee6b2b84bc1.png)<br/><br/>
5) Success! <br/><br/>
![image](https://user-images.githubusercontent.com/44409029/124446775-063b4780-dd81-11eb-9fd8-2d597ad31cee.png)
