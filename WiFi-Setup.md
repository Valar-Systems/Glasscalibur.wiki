# Overview

In this section, we will set up the Wi-Fi network as well as calibrate the motor.

# Wi-Fi Setup

**Be sure Glasscalibur is powered on.**

Using a Wi-Fi-enabled device such as a smartphone, laptop, or PC, open up your Wi-Fi networks and connect to"VALAR-AP-XXXXXXXX"

![Wifi Menu](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/wifi-menu.jpg)

Open up your browser and go to 
```
http://192.168.4.1
```

Click on the "WiFi" tab at the top of the screen.

**NOTE: Only 2.4 GHz networks will work. Do not connect to a 5 GHz network. If your router supports both, it will automatically connect to the 2.4 GHz network.**

Enter your WiFi name and password and click save.

![WiFi Tab](https://github.com/Valar-Systems/Glasscalibur/blob/main/media/docs/wifi-tab.jpg)

Glasscalibur will now disconnect from your device and connect to your network.

Connect back to your WiFi network.

We now need to find the **IP address** of Glasscalibur. There are many ways to do this, here are a few:
    1. Log in to your router and look for a device called "Glasscalibur". Open it up and find the IP address.
    2. Download [Angry IP](https://angryip.org/) and scan for the Hostname "Glasscalibur.lan" and copy the IP address.
    3. Using your iPhone on the same network, download the app [Network Analyzer](https://apps.apple.com/us/app/network-analyzer/id562315041). Scan your network for "Glasscalibur.lan" and copy the IP address.

Once you have the IP address, enter it into your browser. You can now access the device locally.


# Motor Setup

Glasscalibur includes a very important safety feature called **CrushGuard** and **LockGuard**.

**LockGuard** can detect your locked window and will automatically stop moving if your window is locked.

**CrushGuard** can detect when something gets in the way while closing thus protecting limbs and objects from being crushed.

Every window needs a different amount of force to move. Some windows might only need 5 lbs. while others need 30 lbs. 

Glasscalibur will automatically figure out how much force your window needs to move and then set CrushGuard to stop based on that force.

These features require an initial calibration. Glasscalibur will open and close your window 5 times to learn how much force your window needs to operate.
