Download the Raspbian image from
https://www.raspberrypi.org/downloads/raspbian/
and follow the instructions on how to install an image on an SD card here:
https://www.raspberrypi.org/documentation/installation/installing-images/mac.md

```
diskutil list
diskutil unmountDisk /dev/disk4
sudo dd bs=1m if=2017-07-05-raspbian-jessie-lite.img of=/dev/disk4
```