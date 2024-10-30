Reverse engineering is no simple task, so if you have some software engineering (or even more specifically reverse engineering!) knowledge I'd much appreciate your help!

Start by getting a decompiled `.apk` and possibly setting up packet capture etc. (see [Reverse engineering](https://github.com/mikey0000/pyluba/wiki/Reverse-engineering) for how to do this). Then familiarize yourself with these wiki-pages to see what has already been reverse engineered.

Frida is also a very helpful tool to intercept secure tokens/keys

kali linux and mitm access point would be useful for intercepting Luba traffic

Once you feel ready, take a look at the [issues](https://github.com/mikey0000/pyluba/issues) to see what is being worked on and get started on something yourself.

And of course, document any findings on this wiki so that others can benefit!

We also need help writing models out for each of the proto structures.

# How to get started

- Look at the issues list and pick something small
- Decompile the APK and pick a function to port from the EspBleUtil.java file
- Help implement the cloud calls in [wifi process notes](https://github.com/mikey0000/pyluba/wiki/Wifi-Process-Notes)

## Useful links to documentation and agora

* [agora web demo](https://webdemo.agora.io/basicLive/index.html)
* [possible web based joystick component](https://bobboteck.github.io/joy/joy.html)
* [alibaba smart living docs](https://g.alicdn.com/aic/homelink-doc/1.0.28/wtq45w.html)
* [aep android sdk reference](http://gaic.alicdn.com/ztms/aep-android-sdk-api-references-v3/overview-summary.html)

* https://github.com/janfajessen/EspHome-RC-FPV-Car-Robot-Esp8266-pantilt-Servo-motors-Camera-USB-led-L298N---Home-Assistant