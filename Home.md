# Lab 7-Sensor and Feedback Control
# By: Kennedy Krieg, Payton Suellentrop, Courtney Conklin
# Summary 
The purpose of this lab was to write a code that would allow our Redbot to follow a black line, then turn around and return to it's original starting position. 
# Materials 
* Redbot that was built in a previous lab
# Assembly Procedure
To start we used codes we had written in a previous lab. We then modified them so that they would run together to have our Redbot follow the line and be able to turn around. 
# Test Results 

![](http://i350.photobucket.com/albums/q405/kkr244/Lab%207_zpsqr0mtxve.jpg)

![](http://i350.photobucket.com/albums/q405/kkr244/lab7-1_zpskdd7fzbh.jpg)

![](http://i350.photobucket.com/albums/q405/kkr244/lab7-2_zpsc8i0vvqm.jpg)

# Discussion 
The initial code was started off by taking the voltage readings from Lab 6 which was done the previous week. The voltage that was recorded from scanning over the white tile and the black tape was incorporated into the code, but we then decided to raise and lower the values to a whole number so that there was more room for the readings to fluctuate. The logic behind our code consisted of if the readings were lower than a certain value, then the speed on one motor would reduce while the other remained the same so that the robot would slightly turn one way. If the robot needed to turn the other way, then the other side of the motor would reduce speed and the robot would turn the other way. The speed was based only upon the current sensor readings as well. The robot was kept from zigzagging back and forth by having the sensor readings occur more often rather than every few milliseconds. With the right logic in mind, the code was changed multiple times with help of the TA to get it to follow the tape correctly. By the end, we had the correct code for the robot to do what it needed, but the batteries in our robot ran low so we could not demonstrate the robots movements properly. 