cd jetson-inference

docker/run.sh --ros=foxy

ros2 launch ros_deep_learning segnet.ros2.launch input:=csi://0 output:=display://0