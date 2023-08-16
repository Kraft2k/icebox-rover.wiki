
### List out all off the different video for Linux - cameras

v4l2-ctl --list-devices


### View the first connected camera screen:

nvgstcapture-1.0

### View the picture of the second camera connected:

nvgstcapture-1.0 --sensor-id=1


video-viewer csi://0 --input-flip=rotate-180

