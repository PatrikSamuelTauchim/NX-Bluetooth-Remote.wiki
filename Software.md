# Android
* Android app can be downloaded [HERE](https://github.com/PatrikSamuelTauchim/NX-Bluetooth-Remote/blob/master/Client%20software/Android/NX-Bluetooth-Remote/NXBluetoothRemote/bin/Debug/NX%20Bluetooth%20Remote.apk) - Screenshot from Alcatel One Touch 997D with Android 4.0.3. and one from latest version next to it.

![](https://github.com/PatrikSamuelTauchim/NX-Bluetooth-Remote/blob/master/other/wiki/images/Screenshot_2015-12-30-21-23-27.png) ![](https://github.com/PatrikSamuelTauchim/NX-Bluetooth-Remote/blob/master/other/wiki/images/Screenshot_2016-01-21-22-12-44.png)

# Custom / terminal
You can use any serial terminal aplication to send commands to the NX Bluetooth Remote via wired (USB) or wireless (Bluetooth) serial port.
* Baudrate is 9600
* You can also make your own custom app or script

Command consist of 4 comma (,) separated values (CSV), terminated with semicolon (;).

1. value defines delay after which command is executed (first shot taken). 0 for immediately. - in miliseconds
2. value defines number of shots to take
3. value defines delay between each shot - in miliseconds
4. value defines shutter hold time (how long is shutter button pressed) - in miliseconds

For example, following command will take 5 photos with delay of 10 seconds between each of them, shutter will be pressed for 100ms and first shot will be taken immediately.
`0,5,10000,100;`

_More values could be used in future._