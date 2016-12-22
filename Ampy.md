Edit .bash_profile (MacOs) or .bashrc at (Linux Ubuntu)~

`export AMPY_PORT=/dev/tty.SLAB_USBtoUART`


Disable debug:

```objc
import esp
esp.osdebug(None)
```
Scanning i2c devices
```objc
>>> import machine
>>> i2c=machine.I2C(machine.Pin(2),machine.Pin(0))
>>> i2c.scan()
[30, 83, 105, 119]
```

Run code:
`screen /dev/cu.SLAB_USBtoUART 115200`