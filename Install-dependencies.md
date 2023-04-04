
sudo apt install python3-pip

sudo apt install ros-foxy-tf-transformations

pip3 install transforms3d

### Clone and install our custom version of PyVESC:

git clone https://github.com/pollen-robotics/PyVESC.git

pip3 install -e PyVESC/


if PermissionError: [Errno 13] Permission denied: '/dev/serial/by-id/

sudo chmod 666 /dev/ttyACM0
