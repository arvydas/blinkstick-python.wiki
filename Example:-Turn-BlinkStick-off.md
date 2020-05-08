This example shows how to turn off all BlinkSticks.

```python
from blinkstick import blinkstick

for bstick in blinkstick.find_all():
    bstick.turn_off()
    print (bstick.get_serial() + " turned off")
```