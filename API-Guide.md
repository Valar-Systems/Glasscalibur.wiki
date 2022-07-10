Glasscalibur uses a very simple API for controlling and reporting the position. 

The device uses percentages to control the position. 100 percent is completely open and 0 percent is closed. 

_Technical Details: During the initial setup, Glasscalibur uses its two hall effect sensors to measure the number of steps required to open and close the device. The total number of steps is converted into percentages with 100 percent being the max number of steps that it counted during setup._

![API Tab](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/api-tab.jpg)

Open a new browser window and copy the "Move to Position" endpoint into your browser. Change the percent value to percent=50 like this:

Note: Be sure to use the device's IP address. And do not leave the port 8080 off.
```
http://192.168.0.21:8080/position?percent=50
```

Your device should move halfway to the middle. 

Now enter the "Check Settings" endpoint into your browser

```
http://192.168.0.21:8080/settings
```

You should see the following which lets you know that it's 50 percent open.

```
{"position":50}
```
