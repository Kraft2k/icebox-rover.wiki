### Install

pip3 install opencv-contrib-python

### If Error:

AttributeError: module 'cv2.aruco' has no attribute 'DetectorParameters_create'

pip3 install opencv-contrib-python==4.6.0.66

### Fiducial slam, only ROS1

https://github.com/UbiquityRobotics/fiducials?tab=readme-ov-file




https://github.com/JMU-ROBOTICS-VIVA/ros2_aruco




ros2 run ros2_aruco aruco_node --ros-args --remap image_topic:=/color/image_raw --remap camera_info_topic:=/color/camera_info 