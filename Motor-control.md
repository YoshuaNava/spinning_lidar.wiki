## Microcontroller programming

The motor that makes the LIDAR spin around its axis is controlled by a Teensy 3.2 board, with a 72MHz ARM Cortex M4 microcontroller.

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