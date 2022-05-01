# Overview
The 4G video transmission can be streamed using gstreamer1.0-tools. 

On the raspberrypi side, 
```
sudo raspivid -t 0 -h 720 -w 1024 -fps 25 -hf -b 2000000 -o - | gst-launch-1.0 -v fdsrc ! h264parse ! rtph264pay config-interval=1 pt=96 ! udpsink host=192.168.1.40 port=5600
```