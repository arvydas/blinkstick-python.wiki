```python
#Import blinkstick module
from blinkstick import blinkstick

#Find the first BlinkStick
bstick = blinkstick.find_first()

#Set the color red on the 12th LED of R channel
bstick.set_color(channel=0, index=12, name="red")
```

* *channel* - the pin on which LEDs are connected 
* *index* - the index of the LED

Channels are:
* 0 - R pin on BlinkStick Pro board
* 1 - G pin on BlinkStick Pro board
* 2 - B pin on BlinkStick Pro board

The tutorials section has more details on how to connect individually addressable LEDs:

http://www.blinkstick.com/help/tutorials