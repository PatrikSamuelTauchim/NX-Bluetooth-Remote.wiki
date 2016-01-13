# Android
* Android app can be downloaded [HERE](https://github.com/PatrikSamuelTauchim/NX-Bluetooth-Remote/blob/master/Client%20software/Android/NX-Bluetooth-Remote/NXBluetoothRemote/bin/Debug/NX%20Bluetooth%20Remote.apk) - Screenshot from Alcatel One Touch 997D with Android 4.0.3.

![](https://github.com/PatrikSamuelTauchim/NX-Bluetooth-Remote/blob/master/other/wiki/images/Screenshot_2015-12-30-21-23-27.png)

# Custom / terminal
You can use any serial terminal aplication to send commands to the NX Bluetooth Remote via wired (USB) or wireless (Bluetooth) serial port.
* Baudrate is 9600
* You can also make your own custom app or script

Command consist of 3 comma (,) separated values (CSV), terminated with semicolon (;).

1. value defines number of shots to take
2. value defines delay between each shot - in 100ms increments
3. value defines shutter hold time (how long is shutter button pressed) - in 100ms increments

For example, following command will take 5 photos with delay of 10 seconds and shutter will be pressed for 100ms.
`5,100,1;`

_More values will be used in future._