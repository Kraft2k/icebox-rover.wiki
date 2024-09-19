### Install package

sudo apt install wireless-tools

### Check 

sudo iwlist wlan0 scan | grep ESSID

### Connection

sudo nmcli dev wifi connect "WiFi_SSID_2" password "password_for_wifi_2"