# Electric-Vehicle

This electric vehicle design is specifically constructed to move forward, collect and push forward a water bottle to a known distance, and back up to a target point. The vehicle will be activated by a pencil pressing a pushbutton on the device. This vehicle is designed to compete in Science Olympiad's Electric Vehicle competition. This repository consists of files for the CAD design, PCB design, the firmware source code, and bill of materials used for this project. 

# Overall Design & Function

An ideal design for the electric vehicle is one that is able to reach the target distance at a target time accurately, since both components counts towards the final score. The vehicle will run on 8 AA batteries, so a PCB design will be required to regulate the voltage and current going through the device. Since the vehicle must move in both directions, and be able to brake effectively, an Arduino UNO is required to control the signals to the motors, and encoders are required to measure the distance the vehicle travels. In the front side of the vehicle, a bottle pusher with a ___ cm opening is used to push the bottle to the target distance. A ____cm opening is used to maximize both accuracy and points, since a bottle pusher with a ________ opening increases the score. 
On the rear side of the vehicle is the measuring point. the vehicles's measuring point is placed on the starting position when the run begins, and will be used again at the end of the run to measure distance from the target point. Because the vehicle can only be triggered by a pencil in a vertical motion, a pushbutton is the most straightforward switch tool to trigger the run. 





# CAD Design
For the CAD design, I used AutoDesk Fusion to create two designs. One design includes the whole vehicle prototype, including Chassis dimensions, wheel and motor dimensions, etc. Another design only contains the base and bottle pusher parts required to 3D print. 
All hardware must be visible...

# PCB Design
For the PCB design, I used KiCad

# Firmware Source Code
To write the firmware code, I installed Arduino IDE 

Since the target distances and target time is unknown until shortly prior to entering the track, the firmware code must be easily edited during the day of the competition. 

# BOM (Bill of Materials)
