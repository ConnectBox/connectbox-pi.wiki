1. Get the most recent ConnectBox Armbian base image from [the ConnectBox Site](https://connectbox.technology/ConnectBoxImages/?dir=ArmbianBaseImages) and burn to microSD
2. Boot the NEO with the new microSD
3. `ssh root@<neoip>` (pwd: 1234)
4. Set root password to _connectbox_ per the prompts
5. Ctrl^c and do not create any extra accounts
6. Put your ssh public key on the device so you don’t need to run ansible with `—-ask-pass`
7. Add a line in the ansible inventory for the device's IP address
8. run `ansible-playbook -i inventory site.yml -e developer_mode=True -e deploy_sample_content=False --skip-tags=full-build-only --limit=<deviceip>`  (the full-build-only tag is only necessary until #149 is fixed)
9. Reboot per instructions on screen from ansible playbook
11. run `ansible-playbook -i inventory site.yml -e developer_mode=True -e deploy_sample_content=False --skip-tags=full-build-only --limit=<newdeviceip>`  (the full-build-only tag is only necessary until #149 is fixed)
12. On the device: Reset the regulatory domain in hostapd.conf by running: `sed -i 's/^country_code=.*/country_code=00/' /etc/hostapd/hostapd.conf`
13. Once the final ansible-playbook run and the reset of the regulatory domain has been done, it is important to avoid rebooting the device or restarting the wlan0 interface. If this were done the resizing of the root filesystem would not happen for users of the image, and their regulatory domain may be set incorrectly. 
14. On the device: `shutdown -h now` then power down.
15. Transfer the microsd to a linux box
16. unmount the microsd drive (probably `sudo umount /dev/sda1`)
17. and run `sudo shrink-image.sh /dev/sda /tmp/NEO_mainline_$(date +'%y%m%d').img`  ([shrink-image.sh source](https://github.com/ConnectBox/connectbox-tools/blob/master/deployment/shrink-image.sh))
18. `shasum NEO_mainline-<datestr>.img > NEO_mainline-<datestr>.img.SHA1`
19. `7z a NEO_mainline-<datestr>.img.7z NEO_mainline-<datestr>.img`
20. Update the [Changelog](https://github.com/ConnectBox/connectbox-pi/wiki/Changelog%3A-25-unit-pilot)
21. Upload the image.