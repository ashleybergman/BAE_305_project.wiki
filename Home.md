# Heartbeat Sensor
Courtney Conklin, Kennedy Krieg, Payton Suellentrop, and Ashley Bergman

# Summary
Our project consists of a circuit that contains a SparkFun single lead heart rate monitor, EKG pads, two LED sensors, and an Arduino Uno. Our main goal was to use the EKG pads to measure heart rate and produce an EKG sketch. The sketch displays the frequency that has been converted from the voltage from our heart using the FFT (Fast Fourier Transform) function on Arduino. The serial plotter also displays the BPM (beats per minute) over time. We also wanted to set a normal range for the heart rate so that when it was inside the range, the green LED lights up, but when the heart rate is outside the normal range the red LED lights up. 

Our results were very satisfactory. When the EKG pads are placed on a subject with a heart rate above 57 and below 100 an accurate EKG sketch and BPM value is displayed and the green LED sensor is turned on. Likewise, when a subject has a heart rate above 100 or below 57, the red LED sensor is turned on.

# Design Description
Assembly instructions: 
1. 
2.
3.

A picture of our circuit is shown below:

![IMG_3025](https://user-images.githubusercontent.com/46691767/56542332-2b469580-653c-11e9-93f5-66ef131e5d4b.jpg)

A picture of our code is shown below: 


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
1. 
2.
3.

# Design Decision Discussion

# Test Results Discussion

# Testing Results
