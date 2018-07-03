## Using Servos with a Separate Power Supply
Most of the time a servo needs a separate power source since it will brown out (use too much current) on the Arduino 5V rail (it can supply ~800mA and most high-torque servos need more than that according to [this forum post](http://forum.arduino.cc/index.php?topic=3192.0)). To make it use a separate power source (say a 7.4V (2S) Lithium-Ion Battery), there are a few things you need to make sure of. 
* Ground both the battery and the servo to the Arduino. If you don't it will cause the servo to jump and jitter. We believe it has to do with the voltages getting messed up on the return trip. Regardless, put both the servo ground and the battery ground onto the same column on a breadboard.
* Try to use female pins as often as you can for power supplies unless it is a permanent or pseudo-permanent connection (hot gluing to a breadboard). 

## Data Corruption on Breakout Boards