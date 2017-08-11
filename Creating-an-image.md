1. Get a current Armbian image and burn to microSD
2. Boot the NEO with the new microSD
3. `ssh root@<neoip>` (pwd: 1234)
4. Set root password to _connectbox_ per the prompts (not box, as it’s too short)
5. Ctrl^c and do not create any extra accounts
6. Put your ssh public key on the device so you don’t need to run ansible with `—-ask-pass`
