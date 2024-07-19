cd /etc/systemd/system

vim realsense.service

### Paste this text in file realsense.service

____________________________________________

[Unit]

Description=ROS 2 Run Realsense Camera Node

After=network.target

[Service]

Type=simple

Environment="SHELL=/bin/bash"

Environment="HOME=/home/orangepi"

ExecStart=/usr/bin/bash -c 'source /opt/ros/humble/setup.bash; source /home/orangepi/ros2_ws/install/setup.bash; ros2 run realsense2_camera realsense2_camera_node'

Restart=on-failure

User=orangepi

WorkingDirectory=/home/orangepi

[Install]

WantedBy=multi-user.target

____________________________________________

sudo systemctl daemon-reload

sudo systemctl start realsense.service

sudo systemctl status realsense.service

sudo systemctl stop realsense.service

### Enable start by boot system 

sudo systemctl enable realsense.service

# Run VPN client

sudo chmod 600 /etc/wireguard/wg0.conf

sudo chown root:root /etc/wireguard/wg0.conf
