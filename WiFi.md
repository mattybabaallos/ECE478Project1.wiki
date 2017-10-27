## `/etc/network/interfaces`

```
auto lo

allow-hotplug eth0
iface lo inet loopback
iface eth0 inet dhcp

allow-hotplug wlan0
iface wlan0 inet dhcp
wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```

## `/etc/wpa_supplicant/wpa_supplicant.conf`

### Simple Config

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
	ssid="jimmy"
	psk="robotics"
	disabled=0
	id_str="jimmy"
}
```

### PSU WiFi Config

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
	id_str="psu_secure"
	disabled=0
	ssid="PSU Secure"
	scan_ssid=1
	key_mgmt=WPA-EAP
	eap=PEAP
	identity="odin_user"
	password="odin_pass"
	phase1="peaplabel=0"
	phase2="auth=MSCHAPV2"
}
```

> Source: https://cat.pdx.edu/services/network/wifi-guide/