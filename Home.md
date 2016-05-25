Welcome to Stargazers!


# Introduction
For my capstone project I will be making glasses that will help a user identify the location of their requested constellation. This project would fall under the Arduino Internet of Things section. There are currently apps right now that can identify which constellation the user is looking at. However my product would be a wearable product that would help one find the constellation they had previously inputted into their phone. This product could be used by a range of users from space enthusiasts to aspiring astrophysicists conducting research. Some challenges I foresee are being able to find a database that contains all the stars’ locations according to season, and pinpointing the user's location. Additional material I will need for my project are a triple axis sensor, a compass sensor, and a gyroscopic sensor. I will also need use of a 3D printer to make the physical glasses. I know this is an ambitious project, but I am definitely up for the challenge. 

# Methodology
I will be using glasses, Arduinos, an LSM303 Compass and Accelerometer sensor, and a TFT display screen. I'm going to use the LSM303 sensor readings and compare them to the constellations data. The screen will direct you to which way the star is until the readings match. To ensure my success I'm making small test programs first. Once the small programs work I will implement them into the larger final program.

# Implementation/Results
First I researched about star gazing. I learned about the different terms and how one can find different constellations. Once I understood how to find different constellations then I decided how to make a program that would find constellations. Then I researched my hardware and made small test programs to ensure my understanding on their capabilities. Finally I put all my knowledge together and created one large program(in actuality it was two programs: the master and the slave). In the end I gained knowledge on astronomy, how to make two arduinos communicate with one another, and about compass/accelerometer sensors.

# Conclusion/Discussion
So the original plan was to have a website that went along with my glasses, however the schools wifi blocked me from deploying my website. Therefore I couldn't allow the user to choose from a range of constellations, I had to hard code the constellations coordinates in. Another problem I ran into along the way, was that my arduino didn't have enough memory to handle the program I had written. I overcame this problem by having two arduinos instead of just one. My next steps would probably be to deploy the website, and make my glasses less bulky. My main goal in the future is to allow the glasses to work in reverse by being able to tell you what constellation you're looking at, rather than inputting a constellation in yourself. 

# Parts Needed
1. [Triple Axis Sensor on Amazon](http://www.amazon.com/Adafruit-Triple-axis-Accelerometer-Magnetometer-Compass/dp/B00JHJSGF6/ref=sr_1_1?ie=UTF8&qid=1458759441&sr=8-1&keywords=Triple-axis+Accelerometer%2BMagnetometer+%28Compass%29+Board+-+LSM303)

 -[Triple Axis Sensor on Adafruit](https://learn.adafruit.com/adafruit-hmc5883l-breakout-triple-axis-magnetometer-compass-sensor/overview)
2. [LCD Screen on Adafruit](https://learn.adafruit.com/adafruit-1-44-color-tft-with-micro-sd-socket/wiring-and-test)
3. [Glasses Frame](http://www.amazon.com/Vintage-Inspired-Classic-Wayfarers-Glasses/dp/B00HARTKNO/ref=cts_sh_3_fbt)
