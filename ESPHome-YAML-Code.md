This is the code that you will need to upload to your ESPHome device.

You will also want to add the following to your Home Assistant secrets.yaml:
```
wifi_ssid: your-ssid
wifi_password: your-wifi-pw
## I am using two WiFi networks until I figure out how to get VPN to work
wifi_ssid_office: 
wifi_password_office: 

navipal_key: your-esphome-key
navipal_ota_pw: your-ota-pw
navipal_ap_pw: your-ap-pw
```
Create a new device in the ESPHome Builder from your Home Assistant server.
Name it "NaviPals Box"
you can skip the setup prompts and replace the code with the following YAML code. 
[ESPHome code for the NaviPal](https://github.com/RichardA1/Assistive-AI-Toy/blob/main/ESPhome/navipal.yaml)
connect your ESP32 to the computer using a USB-C cable and flash the firmware to the hardware. This will take about 15 to 20 min to do. If you have issues, you can download the binary files and try uploading via the [ESPHome Web](https://web.esphome.io/)

You will need to link this in Settings > Devices & services > ESPHome. If the device is not recognized, click ADD DEVICE and enter the Host IP address and KEY when asked.


