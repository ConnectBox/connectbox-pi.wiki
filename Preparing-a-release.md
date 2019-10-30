# Background

This is the process for creating a ConnectBox image, suitable for burning by end-users onto microSD. This process can generate images for a NanoPi NEO, and for a Raspberry Pi (tested on Rpi0w and Rpi3) and only requires limited manual intervention. There are once-off steps, and steps per-build.


# Once-off steps

1. Checkout the [connectbox-tools](https://github.com/ConnectBox/connectbox-tools) repo. It contains the tooling required to create an image
1. The build process uses the github v3 API to tag repositories, so you need to create a [Github API personal access token](https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line). The token only needs the _public_repo_ scope (and should only be given that scope, to reduce the scope for damage if it is lost)
1. The build process tags several repos (see the `CONNECTBOX_REPOS` in https://github.com/ConnectBox/connectbox-tools/blob/master/deployment/prepare_release.py#L18 for the up-to-date list). The Github account that created the API access token must have write access to each of these repos.

## Release Machine Setup (automated)

1. Install VMWare and a current version of Vagrant (the Vagrantfile can be changed to use Virtualbox - if you look in the revision history of the Vagrantfile you will see a time when builds were done on Virtualbox)
1. cd into the `deployment` directory of the `connectbox-tools` repository and run `vagrant up`

## Release Machine Setup (manual)

1. Find a machine running Ubuntu 16.04 and login to it.
2. Run the `apt-get` commands listed in the `deployment/Vagrantfile` of the `connectbox-tools` repository.
3. Checkout the [connectbox-tools](https://github.com/ConnectBox/connectbox-tools) repo, cd into the `deployment` directory of the checkout and run `pip3 install -r requirements.txt`

# Per-build

This assumes you're using the automated machine setup above. If you're using the manual method, you can probably replace `/vagrant` with the `deployment` directory of the `connectbox-tools` repo that you've checked out on the machine.

1. Update the CHANGELOG.md file to show there is a new release.
1. Prepare a clean image on your target device. On a NEO, use the most recent release from the https://github.com/ConnectBox/armbian-build repository. For an RPi, try the most recent release of Raspbian lite, but know that ymmv because their image changes.
1. Make sure that you can perform a passwordless login as root on the target device (the `setup-armbian-host.sh` in the `deployment` directory makes it easy if you have keys already available)
1. Run `CONNECTBOX_GITHUB_TOKEN=<whatever-it-is> python3 /vagrant/prepare_release.py` on the release machine and follow the instructions.
1. If the process fails before you remove the microSD from the target device, you can continue the process by running `CONNECTBOX_GITHUB_TOKEN=<whatever-it-is> python3 /vagrant/prepare_release.py --use-existing-tag --tag=<whatever-tag-you-used-when-it-failed>`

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