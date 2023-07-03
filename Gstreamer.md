### Launch audio file

gst-launch-1.0 audiotestsrc ! alsasink

gst-launch-1.0 filesrc location=/home/orangepi/Music/sample3.mp3 ! decodebin ! autoaudiosink