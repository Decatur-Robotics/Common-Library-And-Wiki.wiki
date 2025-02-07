Encoders are devices that take motion and send a electrical signal that can be interpreted as many things, including position, speed, and directions of a moving part.

In WPIlib there is an `Encoder` class, this class handles getting the count of the moving part it is associated with. This class should be used for measuring rotation, and is typically used when we want to measure motors or rotating objects. There are 3 different types of encoders, 1x, 2x, and 4x encoders, which depend on the encoder being used (for example a REV ThroughBore encoder is a 4x, while a Maxon RE-25 2x encoder is a 2x), and the code will not work as intended or at all if you use the wrong type.

full encoder docs located [here](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/sensors/encoders-software.html)

To get the count of a encoder, simply use the `get` command following a encoder.

An example of initializing an 4x encoder is located below.

```java
//located in class before the constructor
private Encoder encoder;
//located within constructor
/* makes a encoder object with a digital input a channel on the example encoder a port, b channel on the example encoder b port, not reversing direction, 
and having the encoder type 4x, which has the encoder increment the count 4 times every period.
*/ 
encoder = new Encoder(Ports.EX_ENCODER_A, Ports.EX_ENCODER_B, false, Encoder.EncodingType.k4X);
```
Here, we need 2 digital channels, which are the ports, because quadrature encoders produce two square wave signals that are out of sync with each other to check which direction the encoder is going by determining which wave is "leading" the other one, and so need 2 different channels to get all the information from the encoder. Inverting the direction of the encoder, which is set to false in the above example, will make it report the opposite direction it detects. This could be useful when you need to report from a weird orientation where the encoder may be in a opposite placement to the spinning part it's reporting on.

To initialize a 2x or 1x encoder, instead use

```java
// Initializes an encoder on ports example1 and example2
// 2X encoding and non-inverted, which means we have a 2x encoder that doesn't need to invert its output
Encoder encoder = new Encoder(example1, example2, false, Encoder.EncodingType.k2X);
//simply replace EncodingType.k2x with EncodingType.k1x when using a 1x encoder
```
An example of how to get the value of a encoder is below:

```javascript
public double getEncoderValue() {
    //will return a double value that represents what count the encoder is on 
    return encoder.get();
}
```
You can then use this double value in your code for whatever purpose you need a WPILib encoder for.