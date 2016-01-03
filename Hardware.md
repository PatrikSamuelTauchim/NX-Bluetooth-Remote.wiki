# Arduino Nano V3 (clone)

## Prototype #2
* Selfie of new working prototype based on Arduino Nano 3.0 (Clone) and its parts (+new power module) and box that will hide this little mess. :-)
![](https://raw.githubusercontent.com/PatrikSamuelTauchim/NX-Bluetooth-Remote/master/other/wiki/images/12130039A.jpg)

## Prototype #2.1
* Rewired TX/RX to D3 and D4 pins from hardware TX/RX pins. There was communication conflict with integrated USB-to-serial chip. Software serial is now used to comunicate with Bluetooth module. It just works.
* Finally working Android App - More at Software wikipage [ADD LINK]

![](https://github.com/PatrikSamuelTauchim/NX-Bluetooth-Remote/blob/master/other/wiki/images/Screenshot_2015-12-30-21-23-27.png)
# Part list:
* [Nano V3.0 ATMEGA328P Development Board for Arduino](http://www.dx.com/p/396797) - Clone of Arduino Nano V3
* [JY-MCU Bluetooth Wireless Serial Port Module for Arduino](http://www.dx.com/p/104299) - BlueTooth Module
* [DIY 5V Boost PCB Module for Mobile Power](http://www.dx.com/p/224682) - Charges battery while connected to USB and powers module while not connected to USB.
* Li-Ion battery - the one on picture is from some kind of 3G modem, battery from any old cellphone should be fine. So recycle one.
* micro USB male connector - Buy new one in you local electronics store or somewhere else. You usualy cannot recycle any old data/charging cable, since they dont have all 5 pins connected.
* Some nice box - like the one on the picture - from ADSL splitter.
* Some wires - You can recycle old USB cable. I recommend to use just power pair from it, since data pair is thinner.
![](https://raw.githubusercontent.com/PatrikSamuelTauchim/NX-Bluetooth-Remote/master/other/wiki/images/12129008A.jpg)

# Schematics
Quick Schematics from photos of modules in MS Paint.
![](https://raw.githubusercontent.com/PatrikSamuelTauchim/NX-Bluetooth-Remote/master/other/wiki/images/NXBluetoothRemoteSchematicsV2.1.jpg)