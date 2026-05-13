## CAN Dumps
This repository contains various CAN Bus log files I've collected that I think might be of use to others.  They are in the [OVMS CRTD](https://docs.openvehicles.com/en/latest/crtd/index.html) log file format.

### 2015 Leaf CAN Dumps
Various activities in the car (described in the file name) in order to reverse engineer communication between ECUs.  These were taken using my [CAN MIM MON]() man-in-the-middle CAN bus monitoring tool.

* Bus 1 : CAR CAN
* Bus 2 : EV CAN

### 2017 Leaf CAN Dumps
Some additional dumps (again described in the file name) from the 2017 Leaf I parted out for my EV conversion.  One thing to note about these logs is that I had a custom traction battery communicating via a Leaf BMS emulator with the car so all battery messages are not as in a real car.

* Bus 2 : CAR CAN
* Bus 3 : EV CAN

### 2019 Leaf CAN Dumps
CAN Bus logs from Leafspy and of a GPS tracker I found in the car (no longer connected to its service).  See the readme in the sub-directory for more information.
