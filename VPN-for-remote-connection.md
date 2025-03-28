Right now this device can only work while connected to the local network associated with the Home Assistant server. I hope that adding a VPN connection could allow the NaviPal to be accessible from any WiFi network or Hotspot.

#WireGuard
This is the VPN tunnel service I am using to try and enable remote capability's. WireGuard is installed onto the Home Assistant server and should provide a VPN tunnel to the ESPHome device for TTS and STT while not on the local network.

##Info on WireGuard server install:
https://github.com/hassio-addons/addon-wireguard

##Info on how to add WireGuard connection to ESPHome project:
https://esphome.io/components/wireguard.html
