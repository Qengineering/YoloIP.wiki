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


![image](https://user-images.githubusercontent.com/44409029/124445112-8eb8e880-dd7f-11eb-80e6-121dc31fd0b8.png)<br/><br/>
2) Click "Turn on wireless LAN", and wait a few seconds. Your RPi will scan for available networks.<br/><br/>
![image](https://user-images.githubusercontent.com/44409029/124445876-39310b80-dd80-11eb-97ff-1ef8f8c477e8.png)<br/><br/>
3) Left-click again on the Ethernet symbol and choose your network.<br/><br/>
![image](https://user-images.githubusercontent.com/44409029/124446101-64b3f600-dd80-11eb-9385-eee4fd730268.png)<br/><br/>
4) Give your key, and wait a couple of seconds to let the RPi establish the connection.<br/><br/>
![image](https://user-images.githubusercontent.com/44409029/124447227-74800a00-dd81-11eb-9c47-bee6b2b84bc1.png)<br/><br/>
5) Success! <br/><br/>
![image](https://user-images.githubusercontent.com/44409029/124446775-063b4780-dd81-11eb-9fd8-2d597ad31cee.png)
