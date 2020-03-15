Our project uses a CD74HC4051 multiplexer for iterating through the 8 temperature sensors on the rover. The pin out for the multiplexer can be found below.

![Pin out for multiplexer ](https://www.electronicwings.com/public/images/user_images/images/Component_and_Parts/CD74HC4051/CD74HC4051%20Pin%20Diagram.png)

Using 3 digital write pins on the Arduino, we represent a 3-bit value to be read by the multiplexer. 