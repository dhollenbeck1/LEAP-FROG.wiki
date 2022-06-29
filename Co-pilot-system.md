# Overview
This page provides a top-level overview of the co-pilot system along with helpful links and the current setup. 

Contents
* Equipment setup
* Sate-Machine Overview and Hierarchy
* Wiring Diagram
* Dronekit wrapper
* Appendix 1: Communication with Pixhawk

## Equipment Setup
The co-pilot system is built using a system on a chip device, such as the Raspberry Pi (RPi) 4 (or equivalent). The RPi Buster (legacy) OS is installed using the `Raspberry Pi Imager` software. Then should, 
```
sudo apt-get update
sudp apt-get upgrade
```
We then need to make sure pip is installed. 
```
sudo apt-get install python-pip python-dev
```
Then drone kit can be installed,
```
pip install dronekit
pip install dronekit-sitl
```
See [Installing DroneKit](https://dronekit-python.readthedocs.io/en/latest/develop/installation.html) and [dronekit-sitl](https://github.com/dronekit/dronekit-sitl#dronekit-sitl) for more detailed installation instructions.

For remote access, the `vncserver` can be installed and connected over LAN. 

The RPi is then connected to the pixhawk using one of the serial ports, (here is the [serial mapping](https://ardupilot.org/copter/docs/common-pixhawk-serial-names.html)). Information about the respective cube are located on the ardupilot website (ex. [black cube](https://ardupilot.org/copter/docs/common-thecube-overview.html))

### For Raspberry Pi 3 Models
For the MAVLINK 2 connection with the Pixhawk. The baudrate needs to be set to 921600 and the serial port enabled on the raspberry pi side using 
```sudo raspi-config```
The login shell needs to be disabled ('no' at prompt). 


### For Raspberry Pi 4 Models
For the MAVLINK 2 connection with the Pixhawk. The baudrate needs to be set to 115200 and the serial port enabled on the raspberry pi side using 
```sudo raspi-config```
The login shell needs to be disabled ('no' at prompt). 

#### for further documentation regarding setting up the pixhawk to communicate with a raspberry pi, see website: https://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html

## State-Machine Overview and Hierarchy
...

## Wiring Diagram 
...

## Dronekit Wrapper
...

## Appendix 1: Communication with Pixhawk
### MAVLink 
[Ardupilot documentation](https://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html)

### ArduPilot
[Ardupilot tutorials and Gazebo](https://github.com/Intelligent-Quads/iq_tutorials)

### MAVSDK
[MAVSDK github](https://github.com/mavlink/MAVSDK-Python)

### Dronekit
1. [connecting to a vehicle](https://dronekit-python.readthedocs.io/en/latest/guide/connecting_vehicle.html)
2. [github](https://github.com/dronekit/dronekit-python)
3. [3DR documentation](http://dronekit.io/)
4. [State and vehicle settings](https://dronekit-python.readthedocs.io/en/latest/guide/vehicle_state_and_parameters.html)


