cd jetson-inference

docker/run.sh --ros=foxy

ros2 launch ros_deep_learning segnet.ros2.launch --network=fcn-resnet18-deepscene-576x320 input:=csi://0 output:=display://0




fcn-resnet18-deepscene-576x320