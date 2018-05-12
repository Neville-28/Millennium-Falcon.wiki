![](https://github.com/Neville-28/Millennium-Falcon/blob/master/2.jpg)

The Arduino Wireless SD shield allows us interface with XBee transceiver modules to create networks.

This shield works as a standard Arduino. 

## Assembly

1.Plug in the XBee into the shield in order to make the whole device as a wireless transceiver. Make sure that every point is lined up with the edge of the board.

2.Plug the shield into the Arduino, now they work as a whole part.

This is how the whole device looks like.
![](https://cdn.sparkfun.com/assets/learn_tutorials/2/3/0/xbee-shield-action-iso-cropped.png)

After this, we successufully build the network and we can transfer data with each other.

The code is really simple.
```
digitalRead(pinMode);
digitalWrite(data);
```

For example
```
if(digitalRead(u) == HIGH) {
Serial.write('u'); }
```

## How we use

We use one device as the transmitter and the other one as the receiver. When we hit the button to transfer the data, the receiver will receive it and accelerate and decelerate the motors on the Drone. Different button point to the different motor. 

```
if (digitalRead(u) == HIGH) {
    Serial.write('u');
  }
  if (digitalRead(d) == HIGH) {
    Serial.write('d');
  }
  if (digitalRead(f) == HIGH) {
      Serial.write('f');
  }
  if (digitalRead(b) == HIGH) {
      Serial.write('b');
  }
  if (digitalRead(l) == HIGH) {
      Serial.write('l');
  }
  if (digitalRead(r) == HIGH) {
      Serial.write('r');
  }
```
This is how we define our data to transmit.




 