### I2C devices (HMC5883L and MPU-XXXX)
* Be sure that WINDOWS is not defined in the i2c project, otherwise it will not use mono.posix to connect the file descriptor
* Be sure that I2c is enabled in the kernel and being loaded on boot

### Bluetooth
* If BLE devices are not working, confirm that bluetoothd is running with the -E switch to enable experimental features
* If NO bluetooth devices are working, confirm that the current user is able to send messages to org.bluez in dbus (see setup instructions)
* be sure that the bluetooth package is installed, and that bluez is >=5.x

### Pebble
* Be sure that any phone that the pebble is paired with is out of range or has bluetooth turned off.  The pebble will have issues pairing with another device otherwise.
* Be sure that the pebble is firmware v3 or later (v2 is no longer supported)

### GPS
* Be sure the current user is in the tty group or has read access to the gps port (usually /dev/TTYAMA0)