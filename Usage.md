### Hardware configuration ###

The library is designed to be used in different hardware configurations:

#### standalone configuration ####

This configuration in intended for use with a standalone L293 IC and breakout boards that expose the **ENABLE** pin and the two **INPUTS**, using 3 wires for each motor to control ( excluding the power supply ).
The circuit must be like this:
![L293_standalone HW configuration](https://github.com/HackerInside0/Arduino_L293/blob/master/extras/L293_standalone-HW-conf.png)

#### twoWire configuration ####

This configuration is intended for use with a circuit like this:
![L293_twoWire HW configuration](https://github.com/HackerInside0/Arduino_L293/blob/master/extras/L293_twoWire-HW-conf.png)

Where only two wires are used to control the motor: the PWM signal and the direction signal ( excluding the power supply )

### Software ###

The library offers differentiated functions for different hardware configurations, but there are some common structures and behaviors

#### Common reference ####

-   Moving the motor

<table>
<tr><th>Method</th><th>Description</th></tr>
<tr><td>motor.forward( speed );</td><td>makes the motor to go forward, **speed** can be a value beetween 0 and 255  </td></tr>
<tr><td>motor.forward();</td><td>makes the motor to go forward without modifing the speed</td></tr>
<tr><td>motor.back( speed );</td><td>makes the motor to go reverse, **speed** can be a value beetween 0 and 255</td></tr>
<tr><td>motor.back();</td><td>makes the motor to go reverse without modifing the speed</td></tr>
<tr><td>motor.stop();</td><td>stops the motor</td></tr>
<tr><td>motor.setPWMOffset( speedOffset );</td><td>sets the offset value applied to the pwm signal value, **speedOffset** can be a value beetween -255 and 255</td></tr>
<tr><td>motor.getRawPWMDC();</td><td>returns the current speed value whitout appling the speed offset</td></tr>
<tr><td>motor.getPWMDC();</td><td>returns the real current speed value</td></tr>
<tr><td>motor.isForward();</td><td>returns **true** if the motor is turning forward</td></tr>
<tr><td>motor.isReverse();</td><td>returns **true** if the motor is turning reverse</td></tr>
<tr><td>motor.isStopped();</td><td>returns **true** if the motor is stopped</td></tr>
</table>

### Reference for the standalone configuration only ###

-   Creating an istance

~~~c++
L293 motor(pwmPin, forwardPin, backPin);
L293 motor(pwmPin, forwardPin, backPin, speedOffset);
~~~

<table>
<tr><th>Parameter</th><th>Description</th></tr>
<tr><td>motor</td><td>the name of the object</td></tr>
<tr><td>pwmPin</td><td>the pin that generate the pwm signal used to control the motor speed</td></tr>
<tr><td>forwardPin</td><td>the digital pin used to tell the motor to go forward</td></tr>
<tr><td>backpin</td><td>the digital pin used to tell the motor to go reverse</td></tr>
<tr><td>speedOffset</td><td>the offset value applied to the pwm signal value, used to reduce the power given to a motor (can be a value beetween -255 and 255) <br> (e.g. in a robot two motors must rotate at the same speed, but one is more powerful than other)  </td></tr>
</table>

-   Moving the motor

<table>
<tr><th>Method</th><th>Description</th></tr>
<tr><td>motor.forceStop( handlingTime );</td><td>stops the motor electrically braking it, <b>handlingTime</b> is the time in milliseconds during which the motor is braked, the recommended value is 100</td></tr>
<tr><td>motor.isForceStopped();</td><td>returns **true** if the motor is electrically braked</td></tr>
</table>

### Reference for the L293_twoWire configuration only ###

-   Creating an istance

~~~c++
		L293_twoWire motor(pwmPin, directionPin);
		L293_twoWire motor(pwmPin, directionPin, speedOffset);
~~~
<table>
<tr><th>Method</th><th>Description</th></tr>
<tr><td>motor</td><td>the name of the object</td></tr>
<tr><td>pwmPin</td><td>the pin that generate the pwm signal used to control the motor speed</td></tr>
<tr><td>directionPin</td><td>the digital pin used to manage the motor direction</td></tr>
<tr><td>speedOffset</td><td>the offset value applied to the pwm signal value, used to reduce the power given to a motor (can be a value beetween -255 and 255) <br> (e.g. in a robot two motors must rotate at the same speed, but one is more powerful than other)</td></tr>
</table>