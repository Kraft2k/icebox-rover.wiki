### ROS1

sudo apt install ros-noetic-ublox

sudo chmod 666 /dev/ttyACM0

roslaunch ublox_gps ublox_device.launch param_file_name:=zed_f9p

rostopic echo /ublox/fix

rostopic info /ublox/fix


