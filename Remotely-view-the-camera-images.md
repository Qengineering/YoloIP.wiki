You can view the thumbnail camera images on a remote computer.<br>
The app sends the images over the local network with a predefined port number.<br>
You can specify this port number in the settings. Port number `0` disables the functionality (default).<br><br>
Usually, port 8090 is taken, giving you the address <_your_Raspberry_Pi_address_>:8090. For example, 192.168.178.26:8090.<br>
If you give this address to your browser, which is connected to your local network, it will show the composed view of all cameras.<br>
It is a lightweight feature. It consumes only 3% of your performance.<br><br>
![image](https://qengineering.eu/github/OverviewThumbNails.webp)<br><br>
You can also send individual images from one camera.<br>
In the settings, each camera has its mjpeg parameter. Here, you can enter a unique port number. For instance, 8091 for camera 1, 8092 for cam 2 etc.<br>
Please note, you are working with IP cameras. Normally, they have their own high-definition network connection. Better to use them than bother the Raspberry PI.<br><br>
Tip: By port forwarding on your router, you can make the images accessible on any computer everywhere.
