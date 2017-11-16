## Microcontroller

The motor that makes the Hokuyo LIDAR spin around its axis is controlled by a Teensy 3.2 board, with a 72MHz ARM Cortex M4 microcontroller.

### Programming environment setup
In order to program the Teensy, you need to download the [Arduino IDE](https://www.arduino.cc/en/Main/Software), and the [Teensyduino add-on](https://www.pjrc.com/teensy/teensyduino.html).

Then, you'll need to add your Linux user to the dialout group, by running the following command:

```
sudo usermod -a -G dialout $USER
```

Next, copy the udev rules of the Teensy, so that you can always have read/write permissions on the serial port it gets assigned when you plug it in:

```
cd $DD2465_WS/src/spinning_lidar_mapping/
sudo cp 49-teensy-udev.rules /etc/udev/rules.d/
```


## Electronic Speed Control (ESC)

We are using a FingerTech Robotics TinyESC v2.4 ([specifications](https://www.fingertechrobotics.com/proddetail.php?prod=ft-tinyESCv2)), a bi-directional brushed motor controller that can take battery voltage from 6.5 to 36 volts, and output a continuous current of 1.5A (3.0A peak).
It includes undervoltage, overcurrent backwards polarity, and a BEC (battery eliminator circuit) protection.

The tinyESC is equipped with a 2-pin calibration connector, a 3-pin JST connector for your SIG, 5V, and GND lines to access a receiver, two bare lead wires for M1 and M2 to connect to your motor, and another set of two bare lead wires for Batt and GND to connect to a battery.




## Motor used

For this project we are using a _DCX16S GB KL 12V DC_ motor, _ENX16 EASY Absolute SSI_ encoder, and _GPX16 A 21:1_ gearbox, all of them made by Maxon motor.
