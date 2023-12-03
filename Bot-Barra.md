### connect 

ssh kraft@192.168.0.186



sudo chmod 666 /dev/ttyACM0

sudo chmod 666 /dev/serial/by-id/usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_0001-if00-port0


colcon build --packages-select barra_description

sudo bluetoothctl


connect 90:E9:D2:3B:C6:AF


ros2 run zuuu_hal hal

ros2 launch barra_description launch_robot.launch.py


ros2 launch barra_description rplidar.launch.py

ros2 launch barra_description joystick.launch.py


ros2 launch slam_toolbox online_async_launch.py params_file:=./src/barra_description/config/mapper_params_online_async.yaml use_sim_time:=false

ros2 launch barra_description camera.launch.py

ros2 run image_transport republish compressed raw --ros-args -r in/ompressed:=/amera/image_raw/compressed -r out:=/camera/image_ram/uncompressed



ros2 launch nav2_bringup navigation_launch.py use_sim_time:=false