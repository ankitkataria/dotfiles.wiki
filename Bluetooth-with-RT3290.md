### Install utils and drivers

```
sudo pacman -S bluez bluez-utils

sudo pacman -S dkms linux-headers

yay -S dkms rtbth-dkms-git

rmmod btusb

sudo modprobe rtbth

sudo pacman -S pulseaudio-bluetooth
```

### Autoload `rtbth` on reboot

```
sudo echo "rtbth" > /etc/modules-load.d/rtbth.conf
```

### Run bluetoothctl

```
bluetoothctl

power on

scan on

pair <device-mac>

connect <device-mac>
```

* Unblocking devices from `rfkill unblock bluetooth` might be required.

References:

- [Source](https://forum.manjaro.org/t/bluetooth-adapter-not-found-in-manjaro-xfce-with-ralink-corp-rt3290-bluetooth-controller/61125/11)