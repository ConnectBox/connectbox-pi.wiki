1. Get a current Armbian image and burn to microSD
2. Boot the NEO with the new microSD
3. `ssh root@<neoip>` (pwd: 1234)
4. Set root password to _connectbox_ per the prompts
5. Ctrl^c and do not create any extra accounts
6. Put your ssh public key on the device so you don’t need to run ansible with `—-ask-pass`
7. Add a line in the ansible inventory for the device's IP address
8. run `ansible-playbook -i inventory site.yml --limit=<deviceip> -e developer_mode=True -e deploy_sample_content=False --skip-tags=full-build-only`  (the full-build-only tag is only necessary until #149 is fixed)
9. Reboot per instructions on screen from ansible playbook
10. update your inventory with the new IP address (only necessary until #124 is fixed)
11. run `ansible-playbook -i inventory site.yml --limit=<newdeviceip> -e developer_mode=True -e deploy_sample_content=False --skip-tags=full-build-only`  (the full-build-only tag is only necessary until #149 is fixed)
12. On the device: `shutdown -h now` then power down.
13. Transfer the microsd to a linux box, unmount the microsd drive and run _(as root)_ `shrink-image.sh /dev/sda /tmp/NEO_mainline_$(date +'%y%m%d').img`  ([shrink-image.sh source](https://github.com/ConnectBox/connectbox-tools/blob/master/deployment/shrink-image.sh))
14. `shasum NEO_mainline-<datestr>.img > NEO_mainline-<datestr>.img.SHA1`
15. `7z a NEO_mainline-<datestr>.img.7z NEO_mainline-<datestr>.img`