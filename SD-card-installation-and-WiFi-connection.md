### SD cards with Raspbian image

Download the Raspbian image from
https://www.raspberrypi.org/downloads/raspbian/
and follow the instructions on how to install an image on an SD card here:
https://www.raspberrypi.org/documentation/installation/installing-images/mac.md

```
diskutil list
diskutil unmountDisk /dev/disk4
sudo dd bs=1m if=2017-07-05-raspbian-jessie-lite.img of=/dev/disk4
```

You can monitor the progress by pressing `ctrl+T`.



***
### Connect to internet using WiFi

Enable SSH and set hostname in the Raspberry Pi Software Configuration Tool.
I am using the following three hostnames: `hadoop-master`, `hadoop-slave1` and `hadoop-slave2`.

```
sudo raspi-config
```

Download vim:

```
sudo apt-get install vim
```

Specify the following information in `/etc/wpa_supplicant/wpa_supplicant.conf`

```
network={
    ssid=""
    psk=""
}
```

Restart WLAN:

```
sudo ifdown wlan0 && sudo ifup wlan0
```

Check your local network settings:

```
ifconfig wlan0
ip -4 addr show dev wlan0 | grep inet
ip route
```

and check the address of the DNS server:

```
cat /etc/resolv.conf
```