# Heartbeat Sensor
Courtney Conklin, Kennedy Krieg, Payton Suellentrop, and Ashley Bergman

# Summary
Our project consists of a circuit that contains a SparkFun single lead heart rate monitor, EKG pads, two LED sensors, and an Arduino Uno. Our main goal was to use the EKG pads to measure heart rate and produce an EKG sketch. The sketch displays the frequency that has been converted from the voltage from our heart using the FFT (Fast Fourier Transform) function on Arduino. The serial plotter also displays the BPM (beats per minute) over time. We also set a range for a healthy resting heart rate. When your BPM is inside the range, the green LED lights up, but when your BPM is outside the range the red LED lights up. 

Our results were very satisfactory. When the EKG pads are placed on a subject with a heart rate above 57 and below 100, an accurate EKG sketch and BPM value are displayed and the green LED sensor is turned on. Likewise, when a subject has a heart rate above 100 or below 57, the red LED sensor is turned on.

# Design Description
Assembly instructions: 
1. Solder 5 pin breakaway header to the heart rate monitor so that it can be connected to the breadboard.
2. Connect GND on the heart rate sensor to the negative line on the breadboard 
3. Connect the 3.3V on the heart rate sensor to the positive line on the breadboard
4. Connect the OUTPUT on the heart rate sensor to Analog pin A0 on the Arduino UNO
5. Connect the LO- on the heart rate sensor to digital pin 11 on the Arduino UNO 
6. Connect the LO+ on the heart rate sensor to digital pin 10 on the Arduino UNO
7. Use a wire to connect the positive line on the breadboard to the 3.3V on the Arduino UNO
8. Then connect the LED sensors using two 220 Ohm resistors 

A picture of our circuit is shown below:

![IMG_3025](https://user-images.githubusercontent.com/46691767/56542332-2b469580-653c-11e9-93f5-66ef131e5d4b.jpg)

Pictures of our code are shown below: 
![project1](https://user-images.githubusercontent.com/46691767/56543771-72cf2080-6540-11e9-9be5-0cf32cda0e34.jpg)

This part of the code is initializing that the sensor readings will come from A0. Then it is initializing the sampling period. 

![project2](https://user-images.githubusercontent.com/46691767/56543780-795d9800-6540-11e9-83a1-8b85d694a976.jpg)

This part of the code is taking a sample of heartbeats. 

![project3](https://user-images.githubusercontent.com/46691767/56543789-7fec0f80-6540-11e9-9682-248a64c7d745.jpg)

This part of the code is turning the frequency into BPM and comparing it to the range we set up. A green LED will turn on if the BMP is >=57 or <=100 and if it is outside that range a red LED will turn on. 
# Testing Description
Test Equipment:
* SparkFun Single Lead Heart Rate Monitor - (AD8232)
* DC 3.3V AD8232 ECG Measurement Module Kit Portable Heart Monitor (eBay)
* New Pulsesensor Pulse Sensor Heart Rate Sensor for Arduino (eBay)
* SparkFun USB Mini-B Cable - 6 Foot (CAB-11301)
* LED - Assorted 20 pack (COM-12062)
* Break Away Headers - Straight (PRT-00116)
* Arduino Uno R3 (A000066)
* Elegoo EL-CP-003 3pcs MB-102 Breadboard 830 point solderless 

Test Procedure:
1. Connect Arduino board to the computer and verify the code, then upload it.
2. Attach EKG pads to the chest in the correct places:
![Screen Shot 2019-04-23 at 9 51 08 PM](https://user-images.githubusercontent.com/46691767/56627020-28b66f80-6612-11e9-9e10-8a193da71a3d.jpg)
3. Run the serial plotter to display the EKG sketch and the BPM value.
4. Red LED will turn on if the heart rate is out of range, and the green LED will turn on if the heart rate is normal.

# Design Decision Discussion
We originally wanted to have a screen that would display the BPM value attached to the breadboard but coding liquid crystal turned out to be extremely difficult so we made the decision to rule out the screen and just print the BPM value on Arduino. We could do this because we didn't say that we would have a screen displaying the BMP in our product backlog. 
Originally, processing was used on Arduino to produce the EKG sketch and the BPM, but when we were troubleshooting with the help of Dr. Dvorak, we learned that Fast Fourier Transform was more applicable to our device. Our graph initially showed the voltage when using processing, but with FFT, the graph displayed a frequency, which made the EKG graph more accurate. Fast Fourier Transform is an algorithm that calculates the Fourier Transform of some sequence or it transforms the structure of a cycle of waveforms into sine components. This can be used for many different types of signal processing and can show "...various types of frequency activity in useful ways." (Techopedia) This is why FFT was a great addition to our code in order to produce an EKG sketch since it consisted of producing frequencies from the heart over time. 

# Test Results Discussion
At first, we had a hard time printing the EKG sketch because we were strictly using the voltage from the heart instead of using FFT (Fast Fourier Transform) to convert it into a frequency. Once we converted it into a frequency it was much easier to sketch and for us to find a range that worked for the LED sensors. The frequency is a more accurate representation of BPM and this also helped with the display of the BPM value because before when we were using the voltage, the number was extremely off.  We used the AD8232 Heart Rate Monitor hookup guide as a guide to see what the EKG sketch should look like and to get a better understanding of what the different parts of this sketch are. After examining this page, we compared the sketch from the website to the sketch that Arduino produced and saw that the sketches were similar to one another, indicating that our circuit was functioning correctly. 

Limitations: 
* EKG pads are not very high quality and do not stick to the skin very well. 
* The range in which the green light will come on is limited based on the average resting heart rate range, anything outside of this range will turn red. 

# Testing Results
Kennedy has a low resting heart rate that is almost always around 60 BPM, so to get a heartbeat within the normal range to test if the green LED would light up, we attached the EKG pads to her. To get an abnormal BPM to test if the red LED would light up, we attached the EKG pads to Ashley because she has an irregularly high heart rate, or each of us would perform some physical exercise to elevate the heart rate to get the same result. The results stated indicate that the device functions as it is supposed to and that our code is correct since the device is able to complete all tasks that were listed on the project backlog. 

# Citations 
“What Is Fast Fourier Transform (FFT)? - Definition from Techopedia.” Techopedia.com,    www.techopedia.com/definition/7167/fast-fourier-transform-fft.

"AD8232 Heart Rate Monitor Hookup Guide." learn.sparkfun.com, 
https://learn.sparkfun.com/tutorials/ad8232-heart-rate-monitor-hookup-guide/all 