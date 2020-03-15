Our project uses a CD74HC4051 multiplexer for iterating through the 8 temperature sensors on the rover. The pin out for the multiplexer can be found below.

![Pin out for multiplexer ](https://www.electronicwings.com/public/images/user_images/images/Component_and_Parts/CD74HC4051/CD74HC4051%20Pin%20Diagram.png)

Using 3 digital write pins on the Arduino, we represent a 3-bit value (0-7) to be interpreted by the multiplexer. We define 3 variables to store the bytes:

```CPP
byte s0;
byte s1;   // the three digital pins for the bits     
byte s2;
```
Next we initialize 3 variables for our digital pins:

```CPP
int sel0  = 4; // Selecters 0,1,2 to pick channel
int sel1 = 3;
int sel2 = 2;
```

