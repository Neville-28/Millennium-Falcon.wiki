During the testing of our Project. We had two major problem.

## Integrating problem
We simply thought that the speed will change when the distance is too close.

However, when we combine everything together, we found that when the Gyroscope is working ,the algorithm is complex. It will cause error when the ultrasonic detect something in front of the drone. The speed of each motor will not change as we though.


**DIP(feedback)**

[Number 1](https://youtu.be/12aYi4htcy8)

1st DIP, microsecond change = angle^2

Too much feedback after take off

[Number 2](https://youtu.be/M0eiOj3mm90)

2nd DIP, microsecond change = angle * 15

closest DIP, but DIP setting should not always be linear. So it won't work if the angle goes up. 

also, there are problem's of drifting

[Number 3](https://youtu.be/PYJoD_DoOAo)

3rd DIP, microsecond change = sqrt(angle^3)

too much feedback, which result in flip really quick when angle goes up

[Number 4](https://youtu.be/lVn5vikilW4)

3rd DIP, microsecond change = sqrt(angle^3)

flip really quick when angle goes up, but no drifting at low speed


[Number 5](https://youtu.be/drM9kkNnyOQ)

2nd DIP,microsecond change = angle * 15

not enough feedbakc force when angle goes up

[Number 6](https://youtu.be/i1pgN0O6Ftc)

4th DIP, microsecond change = angle *15 When angle <30, = sqrt(angle^3) when angle >30

too much rotational force after angle gets bigger