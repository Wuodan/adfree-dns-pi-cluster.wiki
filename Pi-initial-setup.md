## Check date/time
On each Pi, first execute `date` to check if it picked up a correct date/time from NTP.

If not, execute `sudo /etc/init.d/ntp stop && sudo ntpd -q  -g && sudo reboot`.

## Set new password
Set a new password with `passwd`.

## Disable cloud-init
Disable cloud-init or it will reset hostname and hosts-file. Execute:

```
sudo touch /etc/cloud/cloud-init.disabled
```

> _Note: Preserving hosts-file with 'manage_etc_hosts' did not work._

## Reduce power consumption
To save about 30 mW, disable HDMI and bluetooth. The LED could be disabled too. (More info [here](https://www.pidramble.com/wiki/benchmarks/power-consumption), [here](https://www.jeffgeerling.com/blogs/jeff-geerling/controlling-pwr-act-leds-raspberry-pi) and [here](https://learn.pi-supply.com/make/how-to-save-power-on-your-raspberry-pi/#switch-off-usb-lan-ic).)

These changes are specific for the RaspberryPi Zero and might not work as intended on other models. You have ween warned ;-)

```
# Turn off HDMI
sudo /opt/vc/bin/tvservice -o
# Turn off bluetooth
printf '\n# disable bluetooth\ndtoverlay=pi3-disable-bt\n' | sudo tee -a /boot/config.txt
```

> _Note: Having the onboard LED blink on the node where AdGuardHome is running would be cool._

## Edit hosts file
Add the other 2 Pis to /etc/hosts (replace ip-address and don't add the current Pi itself):
```
echo 'ip-adress rpi0w-1' | sudo tee -a /etc/hosts
echo 'ip-adress rpi0w-2' | sudo tee -a /etc/hosts
```

## Update OS and reboot
```
sudo apt update && sudo apt full-upgrade -y && sudo reboot
```