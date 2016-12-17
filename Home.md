## Welcome to the esp8266 Wiki!
How to Install MicroPython on ESP8266

1. Install Driver [here](http://www.silabs.com/products/mcu/pages/usbtouartbridgevcpdrivers.aspx)
2. Download the .bin file from [here](http://micropython.org/download)
3. Install terminal for Mac OS [here](https://itunes.apple.com/us/app/serialtools/id611021963?mt=8)
```objc
ls /dev/cu.*
mkvirtualenv esp8266
pip install esptool

# conect GPI0 to GND
esptool.py --port /dev/cu.SLAB_USBtoUART erase_flash
# Turn off/on ESP8266 
esptool.py --port /dev/cu.SLAB_USBtoUART --baud 460800 write_flash --flash_size=detect 0 esp8266-512k-20161202-v1.8.6-118-ga081b49.bin
screen /dev/cu.SLAB_USBtoUART 115200

>>> import dht
>>> import machine
>>> dht=dht.DHT11(machine.Pin(2))
>>> dht.measure()
>>> dht.temperature()
24
>>> dht.humidity()
50

```

4. Install Ampy

```objc
pip install adafruit-ampy
```