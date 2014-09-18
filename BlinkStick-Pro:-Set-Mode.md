```python
#Import blinkstick module
from blinkstick import blinkstick

#Find the first BlinkStick
bstick = blinkstick.find_first()

#Set the color red on the 12th LED of R channel
bstick.set_mode(0)
```

[More details about BlinkStick Pro modes](http://www.blinkstick.com/help/tutorials/blinkstick-pro-modes)
