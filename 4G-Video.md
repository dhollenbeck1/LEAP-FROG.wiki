# Overview
The 4G video transmission can be streamed using gstreamer or other tools such as [mjpeg-streamer](https://github.com/jacksonliam/mjpg-streamer). For gstreamer,
```
sudo apt-get install gstreamer1.0-tools
``` 

On the raspberrypi side, 
```
sudo raspivid -t 0 -h 720 -w 1024 -fps 25 -hf -b 2000000 -o - | gst-launch-1.0 -v fdsrc ! h264parse ! rtph264pay config-interval=1 pt=96 ! udpsink host=192.168.1.40 port=5600
```
or using libcamera [documentation](https://www.arducam.com/docs/cameras-for-raspberry-pi/raspberry-pi-libcamera-guide/),
```
sudo libcamera-vid -t 0 --height 720 --width 1024 -fps 25 -hf -b 2000000 -o - | gst-launch-1.0 -v fdsrc ! h264parse ! rtph264pay config-interval=1 pt=96 ! udpsink host=192.168.1.40 port=5600
```
The ip address and port number will be specific to your current network configuration. On QGroundControl, the video can be received by setting the video type to udp and entering the port number. On MissionPlanner the forums suggest the following command, 
```
udpsrc port=5600 buffer-size=90000 ! application/x-rtp ! decodebin ! queue leaky=2 ! videoconvert ! video/x-raw,format=BGRA ! appsink name=outsink sync=false
```
however, this does not work. This is an alternate command, 
```
udpsrc port=5600 buffer-size=90000 ! application/x-rtp ! rtph264depay ! avdec_h264 ! queue leaky=2 ! videoconvert ! video/x-raw,format=BGRA ! appsink name=outsink sync=false
```


# updated commands
```
sudo raspivid -t 0 -h 160 -w 240 -fps 10 -hf -b 2000000 -o - | gst-launch-1.0 -v fdsrc ! h264parse ! rtph264pay config-interval=1 pt=96 ! udpsink host=10.49.0.4 port=5600
```

```
udpsrc port=5600 buffer-size=2000000 ! application/x-rtp ! rtph264depay ! avdec_h264 ! queue leaky=2 ! videoconvert ! video/x-raw,format=BGRA ! appsink name=outsink sync=false
```

From Michael Osborne
```
udpsrc port=9000 caps="application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264" ! rtph264depay ! avdec_h264 ! videoconvert ! video/x-raw,format=BGRA ! appsink name=outsink
```
```
sudo raspivid -t 0 -h 160 -w 240 -fps 3 -rot 270 -b 2000000 -o - | gst-launch-1.0 -v fdsrc ! h264parse ! rtph264pay config-interval=1 pt=96 ! udpsink host=10.49.0.4 port=9000
```

Alternate from Michael Osborne
```
raspivid -n -w 460 -h 460 -b 1000000 -fps 30 -t 0 -o - | gst-launch-1.0 -v fdsrc ! h264parse ! rtph264pay config-interval=10 pt=96 ! udpsink host=192.168.43.154 port=5600
```
and in MP
```
udpsrc port=5600 buffer-size=90000 ! application/x-rtp ! decodebin3 ! queue max-size-buffers=1 leaky=2 ! videoconvert ! video/x-raw,format=BGRA ! appsink name=outsink sync=false
```
# links
[Streaming with picamera in script](https://randomnerdtutorials.com/video-streaming-with-raspberry-pi-camera/)