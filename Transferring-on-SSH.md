### Transferring a file from a local computer to a remote server:

scp /home/ubuntu/main.py orangepi@192.168.0.155:/home/orangepi

### Transferring a file from a remote server to a local computer:

scp orangepi@192.168.0.155:/home/orangepi/main.py /home/ubuntu

### Tranferring folder

scp -r /home/ubuntu/folder orangepi@:192.168.0.155/home/orangepi

scp -r pi@192.168.0.131:/home/pi/ros2_ws/src/zuuu_hal/zuuu_hal /home/kraft


unzip archive.zip -d /home/user/extracted


unzip archive.zip