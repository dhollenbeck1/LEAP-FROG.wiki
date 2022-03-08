# 4G Communication

The on-board RPi is connected to the internet through the sixfab 4G/LTE shield. This connection requires an SIM card through sixfab or one on the approved list (see sixfab documentation). The GCS software connects to the RPi through UDP ports and the GCS computer's public IP. This means router level access is required to setup port forwarding to the target device (i.e. the GCS computer). 

Once this link is made, the GCS can perform all the original actions associated to the connection link through the 900 MHz telemetry radios. 

The RPi can be accessed through a network tunnel on sixfab. Additional connection can be made through reverse ssh tunneling. This second method requires some set up to get started (see subsection).


## Reverse SSH Tunnel
If using windows, download the Ubuntu app. Set up openssh,
```
sudo apt-get install openssh-server
```
Before you run the server you may need to setup hostkeys, 
```
sudo ssh-keygen -A
cd /etc/ssh/
sudo /etc/init.s/ssh start
```