```python
#Import blinkstick module
from blinkstick import blinkstick

#Find the first BlinkStick
bstick = blinkstick.find_first()

#Use R, G and B channels to control single RGB LED
bstick.set_mode(0)
```

[More details about BlinkStick Pro modes](http://www.blinkstick.com/help/tutorials/blinkstick-pro-modes)
