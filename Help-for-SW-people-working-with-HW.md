# Help for SW people working with HW

## Arduino

Plug in the Arduino to your laptop, then ask platformio to list all devices connected.  You should see a USB serial port corresponding to your device.

```
$ pio device list
/dev/cu.usbserial-14220
-----------------------
Hardware ID: USB VID:PID=1A86:7523 LOCATION=20-2.2
Description: USB2.0-Serial
```

Now you can build and upload to the device with

```
# Replace /dev/cu.usbserial-14220 with output from `pio device list` above.
$ pio  run -t upload --upload-port=/dev/cu.usbserial-14220
```

Decode messages off the serial bus using e.g. Albertas's Python script: https://github.com/RespiraWorks/VentilatorSoftware/commit/69ae546cbfaf76a98f0ae169581c22903381a4b2  You'll need to compile the proto file for Python.