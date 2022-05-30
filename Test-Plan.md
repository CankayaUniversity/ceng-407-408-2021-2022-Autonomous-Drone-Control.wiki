[Test_Plan](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/Test_Plan.pdf)

# 1.	INTRODUCTION
## 1.1 	Version Control
![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/1.PNG)

## 1.2 	Overview
The Autonomous Drone Control project has been designed with artificial intelligence and image processing algorithms to enable the drone to fly in a controlled way on a track. Functions, use cases and requirements specified previously in our SRS and SDD documents.

## 1.3 	Scope
This document contains information about the test plan of the Autonomous Drone Control project. The following sections briefly explain what the test criteria will be and how we will do the testing part.

## 1.4 	Terminology
![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/2.PNG)


# 2.	FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.
## 2.1 	Computer Vision Software Test (CV_ST) 
### 2.1.1 Object Detection Test (CV_ST.ODT)
Correct detection of certain objects with the image taken from the camera is tested based on the following.

**2.1.1.1 How Long Does It Take to Detect (FPS) (CV_ST.ODT.FPS)**

In this test, any of the previously determined objects must be detected within a maximum of 2 seconds after entering the camera frame.

**2.1.1.2 Accuracy Rate (CV_ST.ODT.AC)**

In this test, the accuracy or inaccuracy of the detected object is tested (0-1).

**2.1.1.3 Detection Distance (CV_ST.ODT.DS)**

In this test, the detection of the detected object at a specified distance is tested.

**2.1.1.4 Color Detection Test (CV_ST.ODT.CD)**

With the software test prepared in this test, the correct color is determined by comparing the colors that we will use in the objects with the camera and the human eye.

### 2.1.2 Commanding Accuracy Test (CV_ST.CAT)
In this test, the position of the detected object on the image is determined, the motion command is sent to the SDK software by adhering to the predetermined motion directions according to the determined position.

## 2.2 Hardware Tests (HT)

### 2.2.1 Signal Performance Test (HT.SPT)

There is a certain distance between the device and the emergency control, if there is command transmission despite this distance, the test is successful.

### 2.2.2 Flight Speed Test (HT.FST)

Testing the movements of the drone after detecting the obstacle in terms of speed and time.

### 2.2.3 Battery Health Test (HT.BHT)

The batteries used are tested with battery testers to see if there is an evenly distributed voltage to each cell.
	
### 2.2.4 Vibration Test (HT.VT)

Carrying the drone in a deactivated state in the vehicle on a determined bumpy road, then checking whether the device is working or not.

### 2.2.5 Flight Time Test (HT.FTT)

-The time tester of how long the drone is suspended in the air.
-Drone completion time test with remote control (Slow, Medium, Fast use)
-Drone's autonomous track completion time test

### 2.2.6 Camera Test (HT.CT)

Connects the camera to any computer. This is tested with any application that opens a camera view.

### 2.2.7 GPS Test (HT.GT)

Location accuracy is determined by entering the latitude and longitude data obtained from GPS into the map application of a mobile device that has a map application and can access location information.

## 2.3 Autopilot Software Tests

### 2.3.1 SDK Test for Simulation (Connection-Contact) (AST.STS)

This test is done for the simulation side before flying the drone. It is done via Mission Planner. Its purpose is to send commands to the drone.

**2.3.1.1 Command Receive Accuracy Test (AST.STS_CRAT)**

The purpose of this test is to test whether the commands we send to the drone are correctly received. We can also do this test while the drone is on the ground.

**2.3.1.2 Axiom Truth Test (AST.STS_ATT)**

In this test, we test whether the drone receives the commands we send correctly and applies them accordingly.

**2.3.1.3 Command Receiving Test from Different Devices (AST.STS_CRTDD)**

In this test, it is tested whether the drone receives commands from different devices.

### 2.3.2 Autopilot Flight Test (AST.AFT)

Its purpose is to fly the drone according to the command in the real environment.

**2.3.2.1 PID Test (AST.AFT_PID)**

It is the test that checks whether the drone vibrates and shakes in the air. If it vibrates and oscillates, it means that the PID settings are not correct and must be corrected.

**2.3.2.2 SDK (AST.AFT_SDK)**

After the tests in the simulation are over, the commands we apply on the SDK are tested again in the flight test.

### 2.3.3 Direction Test of Motors (AST.DTM)

It is for testing the correctness of the direction of the motors on the drone. Hexacopter-style drones must have 3 engines in the ccw direction and 2 in the cw direction.

### 2.3.4 Calibration Test of Gyroscope (AST.CTG)
These are the tests made so that the drone can stand without swaying in a windless area.

### 2.3.5 Compass Calibration Test (AST.COMCT)

The compass uses the earth's magnetic field to determine which direction the drone is heading. The magnetic fields in our flight area (for example, high voltage wires) or the magnetic field created by the power cables and batteries on the multicopter affect the operation of this compass sensor.

### 2.3.6 Controller Calibration Test (AST.CCT)

It is a feature that is tested when using different controllers or introducing a new controller to the drone. It allows us to see the min and max (controller signal) values of the controller. The autopilot is calibrated according to its values.



# 3.FEATURES NOT TO BE TESTED

We will not do these tests:

-Mini Computer (Jetson)

-Autopilot Hardware

-Drone Body Strength

-Internal Hardware (Motor-Esc) 

because they are done by those who sell them.

# 4.ITEM PASS/FAIL CRITERIA

Describe the general rule to use to decide when a test case passes and when it fails.

## 4.1 Exit Criteria

Describe under what conditions the testing of the product is considered successful.  Some examples are:

•	100% of the test cases are executed

•	93% of the test cases passed

•	All High and Medium Priority test cases passed

# 5.REFERENCES

[1] 	SRS link:
https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/wiki/SRS-(Software-Requirements-Specification)

[2] 	SDD link:
https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/wiki/SDD-(Software-Design-Document)


# 6.TEST DESIGN SPECIFICATIONS

## 6.1 	Computer Vision Software Test (CV_ST) 

### 6.1.1 Object Detection Test (CV_ST.ODT)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/3.PNG)

### 6.1.2 Commanding Accuracy Test (CV_ST.CAT)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/4.PNG)

## 6.2 Hardware Tests (HT)

### 6.2.1 Signal Performance Test (HT.SPT)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/5.PNG)

### 6.2.2 Flight Speed Test (HT.FST)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/6.PNG)

### 6.2.3 Battery Health Test (HT.BHT)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/7.PNG)

### 6.2.4 Vibration Test (HT.VT)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/8.PNG)

### 6.2.5 Flight Time Test (HT.FTT)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/9.PNG)

### 6.2.6 Camera Test (HT.CT)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/10.PNG)

### 6.2.7 GPS Test (HT.GT)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/11.PNG)


## 6.3 	Autopilot Software Tests (AST)
### 6.3.1 SDK Test for Simulation (AST.STS)


![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/12.PNG)

### 6.3.2 Autopilot Flight Test (AST.AFT)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/13.PNG)


### 6.3.3 SDK Test for Simulation (AST.STS)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/14.PNG)

### 6.3.4 Direction Test of Motors (AST.DTM)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/15.PNG)

### 6.3.5 Calibration Test of Gyroscope (AST.CTG)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/16.PNG)

### 6.3.6 Compass Calibration Test (AST.COMCT)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/17.PNG)

### 6.3.7 Controller Calibration Test (AST.CCT)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/18.PNG)


# 7.Detailed Test Cases

## 7.1 CV_ST.ODT.FPS.01

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/19.PNG)

## 7.2 CV_ST.ODT.AC.02 

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/20.PNG)

## 7.3 CV_ST.ODT.DS.03 

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/21.PNG)

## 7.4 CV_ST.ODT.CD.04 

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/22.PNG)

## 7.5 CV_ST.CAT.01
 
![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/23.PNG)

## 7.6 HT.SPT.01

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/24.PNG)

## 7.7 HT.FST.01

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/25.PNG)

## 7.8 HT.BHT.01

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/26.PNG)

## 7.9 HT.VT.01 

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/27.PNG)

## 7.10 HT.FTT.01  

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/28.PNG)

## 7.11 HT.CT.01

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/29.PNG)

## 7.12 HT.GT.01

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/30.PNG)

## 7.13 AST.STS_CRAT.01

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/31.PNG)

## 7.14 AST.STS_ATT

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/32.PNG)

## 7.15 AST.STS_CRTDD

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/33.PNG)

## 7.16 AST.AFT_PID

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/34.PNG)

## 7.17 AST.AFT_SDK

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/35.PNG)

## 7.18 AST.DTM 

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/36.PNG)

## 7.19 AST.CTG 

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/37.PNG)

## 7.20 AST.COMCT 

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/38.PNG)

## 7.20 AST.CCT 

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/39.PNG)


# 8.TEST RESULTS
## 8.1 Individual Test Results

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/40.PNG)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/41.PNG)

![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/42.PNG)




