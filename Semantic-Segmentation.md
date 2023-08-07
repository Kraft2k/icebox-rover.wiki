cd jetson-inference

docker/run.sh --ros=foxy

ros2 launch ros_deep_learning segnet.ros2.launch model_name:=fcn-resnet18-deepscene-576x320 input:=csi://0 output:=display://0

ros2 launch ros_deep_learning segnet.ros2.launch model_name:=fcn-resnet18-deepscene-864x480 input:=csi://0 output:=display://0

ros2 topic list

ros2 topic info /segnet/class_mask

ros2 interface show sensor_msgs/msg/Image

ros2 topic echo /segnet/color_mask










