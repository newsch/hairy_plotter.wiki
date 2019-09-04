## WiFi

Based on [this guide](https://raspberrypihq.com/how-to-connect-your-raspberry-pi-to-wifi/), edit `/etc/wpa_supplicant/wpa_supplicant.conf` on the Pi and either modify or add a `network` section like this:
```
network={
   ssid="Test Wifi Network"
   psk="SecretPassWord"
}
```

Running `ifconfig` will print out the Pi's current IP addresses and other network information.

## CNCjs

To install [cncjs](https://cnc.js.org/), first [install npm/Nodejs](https://nodejs.org/). Then install cncjs with:
```
npm install -g cncjs@latest
```
You can then run `cncjs` from anywhere to start the process.