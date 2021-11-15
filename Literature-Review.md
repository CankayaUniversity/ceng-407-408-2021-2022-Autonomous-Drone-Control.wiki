**ÖZET**

Son yıllarda drone teknolojisi birçok alanda kendini göstermektedir. Örneğin gazetecilik ve televizyon dünyasında, kargo dağıtımında, tarımda, acil yardım durumlarında havada giden droneları görmek artık imkansız değil. Dronelar insansız hava araçlarıdır. Drone; pervane, motor, gövde ve uçuş kontrol kartı gibi parçaların birleştirilmiş halidir. Biz de yapay zeka ve görüntü işleme teknolojilerini kullanarak dronun otomasyonunu sağlayacağız. Böylece daha önceden tanımlanan engelleri algılayıp hedefe ulaşabilecek. Aynı zamanda, bir kırılma olduğunda en az maaliyetle hemen durumun çözülmesini, güvenlik sorunlarının minimumda tutulmasını ve engellere hızlı tepki verebilmesini sağlayacağız. Bu literatür araştırmamızda bu konu hakkında daha önceden yapılmış olan projelerden, kendi projemizi nasıl yapacağımızdan, karşımıza çıkabilecek problemlerden ve onların çözümlerinden bahsediyoruz.
Anahtar Kelimeler: Drone, Yapay Zeka ve Görüntü İşleme


**ABSTRACT**

In recent years, drone technology shows itself in many areas. For example, it is no longer impossible to see drones flying in the air in the world of journalism and show, cargo distribution, agriculture, and emergency situations. Drones are unmanned aerial vehicles. It consists of components such as propeller, engine, body and flight control board. We will also automate the drone by using artificial intelligence and image processing technologies. Thus, it will be able to detect previously defined obstacles and reach the target. At the same time, we will ensure that when a break occurs, the situation is resolved promptly with the least cost, security issues are kept to a minimum, and the ability to react quickly to obstacles.  In this literature review, we mention about the projects that have been done before on this subject, how we will do our own project, the problems that we may encounter and their solutions.
Keywords: Drone, Artificial Intelligence and Image Processing


## **1. INTRODUCTION**


Drones are known as Unmanned Aerial Vehicles(UAV) with the name used in the technological field [1]. Drones are robots that can be controlled by remote control or fly automatically under the control of various software added to their embedded systems. Drones, which were used only to provide security in the military field in the past, are now used in many various and useful areas such as transportation, camera shots and fire extinguishing. Drones can perform tasks assigned to them, such as taking off, landing, and flying from one place to another, through a remote controller. These controllers can communicate with the drone using radio waves [2].

The aim of this study is to develop obstacle recognition skills for unmanned aerial vehicles by using Image Processing and Artificial Intelligence methods and in this direction, enabling drones to find their position by detecting the objects around them on autopilot. 

In our Literature Review Report, we have Work Part containing Drone Preparation, Image Processing with Deep Neural Network Model and Ensuring that the software created with Image Processing and Deep Artificial Neural Network Model communicates with Pixhawk to automatically fly from desired locations. It also includes some of the problems that we may encounter during the project and their solutions. Finally, there is the conclusion part, where we evaluate the results of all our studies.

## 2. WORK PART

**2.1. Drone Preparation**

It is the preparation phase of the test drone. Based on our research, we chose a drone that will be multicopter style [3]. In order to carry out the tests easily, to repair the drone at an affordable cost in the massacres, to make it ready for flight again, and to reduce the security problems, it is considered to build a small, 20-30 cm diameter, quadcopter-style drone with 5-7 inch propellers.
We are planning to build a quadcopter-style drone [4], which is the system that gives commands to the motor that provide the balance of the flying device by processing the information coming from the gyro and these sensors through the software running on its processor.
It is planned that the engines will be selected strong and the payload of the drone up to 500 grams. It is thought to have a mini camera on the drone, a mini computer for image processing and artificial intelligence. The minicomputer is planned to be Jetson Xavier [5], which will benefit us in artificial intelligence coding and drone automation.
According to the results of our research, it is planned to use open source code pixhawk autopilot as a 10 3A regulator autopilot on the drone to feed this computer and camera. This 10 3A regulator is used for all kinds of open source vehicles (multicopter, helicopter airplane, etc.), all kinds of multicopter types (tricopter, quadcopter, hexacopter, etc.) [6]. When a problem is encountered in the next tests, it is thought to have the option of turning off the engines with a remote command for safety reasons.
The communication between Jetson and Pixhawk autopilot is planned to be done with UART communication ports, which is a communication protocol that provides communication between the peripheral units of the computers and microcontrollers on the Jetson and Pixhawk. It is considered to use 115,200 baud rate as the UART communication baud rate [7].
It is planned to create the structure of the UART communication system by having 8 bits of data as the UART communication protocol, selecting the parity bit, selecting 1 stop bit and selecting the timeout values and applying these values to both Jetson Xavier and Pixhawk autopilot.
It is considered to use Linux Ubuntu operating system on Jetson Xavier as the operating system. The Pixhawk autopilot can communicate with standard 50 hertz motor drivers, but it is planned to increase motor driver communication to 400 hertz to make the drone respond faster.
The images taken from the camera will be processed by Jetson using image processing and artificial intelligence and the guidance information obtained from this processing will be quickly transferred to the Pixhawk autopilot via the UART, and the Pixhawk autopilot will be able to fly with automatic responses at 400 hertz. The image processing model with the artificial neural network on our Jetson board is explained in the next phase.

**2.2. Image Processing with Deep Neural Network Model**


According to our research, first, a data set will be created with the images of the objects to be detected by the drone. This dataset creation process will be done with photographs of objects taken from different angles. The created dataset will not be a complete training set to be tested later, 80% of this dataset will be reserved for training and 20% for testing [8]. 
According to the results of our research, we planned to use CNN (Convolutional Neural Networks) artificial neural network on datasets for training. As an algorithm, we planned to use the YOLO (You Only Look Once) [9] algorithm. New training datasets will be processed with the YOLO algorithm using CNN.
**YOLO (You Only Look Once):** It is an image processing algorithm using CNN (Convolutional Neural Networks).
There are several reasons why we chose the YOLO algorithm. These are speed, accuracy and learning capacity for object detection and object recognition. YOLO [10] is generally superior to other algorithms in these aspects, so we plan to use this algorithm. The importance of these issues is outlined below.

**Speed:** 
In systems that will work in real time, objects must be detected very quickly. The drone is an agile platform that can move very fast, so speed is one of the most important issues for us. YOLO, which we will use as an algorithm, is 4-5 times faster than other object detection algorithms (such as RetinaNet-101, RetinaNet-50).

**Accuracy:**
 Accuracy is important as we are moving quickly with the drone live and YOLO can detect objects with very low error rate. After all, it is an algorithm that can detect objects both quickly and with high accuracy.

**Learning capacity:** 
The YOLO algorithm [11] is compatible with datasets expansion. Some other algorithms may suffer from poor prediction performance (especially in terms of accuracy) when there are many datasets. In the YOLO algorithm, a large number of objects can be defined quickly and accurately with extensible data sets.

YOLO's high object detection speed and prediction performance in the fast movements of the drone and its expandable learning capacity made us prefer this algorithm [12].
Our model, which will be formed as a result of our algorithm that will work with CNN on YOLO, will be run with our test data set, and our accuracy rate will be revealed according to the results obtained[13].


We will also include images of different objects in the test data, and in this way, the error rate of the trained model against incorrect images will show how the model will behave against different objects. Our accuracy rate will be determined as a result of the tests we perform with the test data.


![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Autonomous-Drone-Control/blob/main/wiki_1.PNG)

                                    Figure 1: YOLO Architecture

