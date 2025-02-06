Encoders are devices that take motion and send a electrical signal that can be interpreted as many things, including position, speed, and directions of a moving part.

In WPIlib there is an `Encoder` class, this class handles getting the count of the moving part it is associated with. This class should be used for measuring rotation, and is typically used when we want to measure motors or rotating objects.

full encoder docs located [here](https://docs.wpilib.org/en/stable/docs/software/hardware-apis/sensors/encoders-software.html)

To get the count of a encoder, simply use the `get` command following a encoder.

An example of initializing an encoder is located below.

```java
//located in class before the constructor
private Encoder encoder;
//located within constructor
//makes a encoder object with a digital input a channel on the example encoder a port, b channel on the example encoder b port, not reversing direction, and having the encoder type 4x, which has the encoder increment the count 4 times every period.
encoder = new Encoder(Ports.EX_ENCODER_A, Ports.EX_ENCODER_B, false, Encoder.EncodingType.k4X);
```
And an example of how to get the value of the encoder is below:

```javascript
public double getEncoderValue() {
    return encoder.get();
}
```