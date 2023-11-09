***
<h1 style="text-align: center;">LEDs</h1>
***
## Note: This wiki page is still WIP and is untested! Do not take anything in this page for fact before it has been tested.
***
LED Objects can be used with the `AddressableLED` class in the `edu.wpi.first.wpilibj` package.<br>
**AddressableLED constructor** : `public AddressableLED(int port)`<br>
<br>
In order to actually modify the LEDs, you will need to use the `AddressableLEDBuffer` object found in the same package.<br>
**AddressableLEDBuffer constructor** : `public AddressableLEDBuffer(int length)`<br>
Note that length actually refers to the amount of pixels in the LED display.<br>
<br>
Then, you need to set the length (amount of pixels) of your AddressableLED object using the respective `setLength` method.
<br>
### Your code should end up looking something like this:
```
AddressableLED led = new AddressableLED(0);
AddressableLEDBuffer ledBuffer = new AddressableLEDBuffer(100); // The LED, in this case, has 100 pixels.

led.setLength(ledBuffer.getLength());
```


<sup><sub>LEDs are very cool. 👍👍👍</sup></sub>