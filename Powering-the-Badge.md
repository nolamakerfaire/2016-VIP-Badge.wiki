To power the 2016 VIP badge, you have 3 basic options:
* Use the included battery pack
* Bring your own battery
* Power through USB

## Use the included battery pack
To use the included battery pack, insert the two battery pack leads into the "+" and "-" holes and solder in place. _The battery pack should be located on the back side of the badge (the side without any words printed on it)._ This will provide ~4.5v to the Raw power pins, which will be regulated to 3.3v for the VCC pins.

## Bring your own battery
You can solder any battery, battery header, or battery pack to the "+" and "-" pins from 3.3v - 12v. This voltage will be provided to the Raw power pins, and will be regulated to 3.3v for the VCC pins.
Note: There is an undocumented surface mount location on the back side of the badge which can be used to attach this battery connector for use with LiPo batteries: [https://www.sparkfun.com/products/8612](https://www.sparkfun.com/products/8612). If you want to use this, it's up to you to know how to surface solder; voltage is provided to the Raw power bus.

## Power through USB