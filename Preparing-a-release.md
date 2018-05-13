# Overall

1. Update the CHANGELOG.md file to show there is a new release.
1. Tag and `push —-tags` the following repos with tag “vYYYYMMDD”
   1. Connectbox-pi
   1. NEO_BatteryLevelShutdown
   1. connectbox-react-icon-client
   1. connectbox-reports
1. Generate NEO images and (optionally) RPi images
1. Create a Github “release” based on the tag above
1. Upload the images as artefacts of the release
1. Broadcast availability

# Neo

Perform this procedure once for the developer image and once for the release image. Where the procedure mentions `<release-type>`, insert “developer” or “release”.

1. Get the most recent ConnectBox Armbian base image from [ConnectBox Armbian Builds](https://github.com/ConnectBox/armbian-build/releases) and burn to microSD
2. Boot the NEO with the new microSD
3. `ssh root@<neoip>` (pwd: 1234)
4. Set root password to _connectbox_ per the prompts
5. Ctrl^c and do not create any extra accounts
6. Put your ssh public key on the device so you don’t need to run ansible with `—-ask-pass`
7. Add a line in the ansible inventory for the device's IP address
8. Run ansible.
   1. To create a developer image: `ansible-playbook -i inventory site.yml -e developer_mode=True -e deploy_sample_content=False -e do_image_preparation=True --limit=<deviceip>`
   1. To create a release image: `ansible-playbook -i inventory site.yml -e deploy_sample_content=False -e do_image_preparation=True --limit=<deviceip>`
9. Wait for the run to complete. The device will shutdown at the end of the ansible run
10. Clone https://github.com/ConnectBox/connectbox-tools.git
11. cd in to connectbox-tools/deployment and run `vagrant up`
12. `vagrant ssh`
15. Connect the microsd card to the vagrant VM
17. Assuming the microsd appears as /dev/sdb, run `sudo /vagrant/shrink-image.sh /dev/sdb ./nanopi-neo_<release-type>_$(date +'%y%m%d').img`
18. `shasum ./nanopi-neo_<release-type>-<datestr>.img > nanopi-neo_<release-type>-<datestr>.img.SHA1`
19. `7z a -t7z -m0=lzma -mx=9 -mfb=64 -md=32m -ms=on ./nanopi-neo_<release-type>-<datestr>.img.7z ./nanopi-neo_<release-type>-<datestr>.img`

# RPi3

1. Get a jessie raspbian-lite image that allows ssh and burn to microSD
2. Boot the rpi3 with the new microsd
3. XXX user accounts?
6. Put your ssh public key on the device so you don’t need to run ansible with `—-ask-pass`
7. Add a line in the ansible inventory for the device's IP address
8. run `ansible-playbook -i inventory site.yml -e developer_mode=True -e deploy_sample_content=False -e do_image_preparation=True --limit=<deviceip>`  The device will shutdown at the end of the ansible run
15. Transfer the microsd to a linux box
17. and run `sudo shrink-image.sh /dev/sda /tmp/raspberry-pi_developer-$(date +'%y%m%d').img`  ([shrink-image.sh source](https://github.com/ConnectBox/connectbox-tools/blob/master/deployment/shrink-image.sh))
18. `shasum raspberry-pi_developer-<datestr>.img > raspberry-pi_developer-<datestr>.img.SHA1`
19. `7z a -t7z -m0=lzma -mx=9 -mfb=64 -md=32m -ms=on raspberry-pi_developer-<datestr>.img.7z raspberry-pi_developer-<datestr>.img`