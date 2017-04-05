We often need to have conditional logic inside the ansible playbooks depending on the OS and hardware platform. This documents the common permutations. We don’t capture all the output of `ansible -m setup` but this should be enough to serve as a reference.

# Hardware Platforms

| Ansible Variable            | Raspberry Pi 3              | Raspberry Pi Zero W                    | Orange Pi Zero              | VirtualBox | AWS | Pine64                            |
| --------------------------- | --------------------------- | -------------------------------------- | --------------------------- | ---------- | --- | --------------------------------- |
| ansible_architecture        | armv7l                      | armv6l                                 | armv7l                      | x86_64     |     | aarch64                           |
| ansible_bios_version        | NA                          | NA                                     | NA                          | VirtualBox |     | NA                                |
| ansible_processor[0]        | ARMv7 Processor rev 4 (v7l) | ARMv6-compatible processor rev 7 (v6l) | ARMv7 Processor rev 5 (v7l) | (depends)  |     | AArch64 Processor rev 4 (aarch64) |
| ansible_processor_cores     | 1                           | 1                                      | 1                           | (depends)  |     | 1                                 |
| ansible_processor_count     | 4                           | 1                                      | 0                           | (depends)  |     | 1                                 |
| ansible_processor_vcpus     | 4                           | 1                                      | 0                           | (depends)  |     | 1                                 |
| ansible_virtualization_type | NA                          | NA                                     | NA                          | VirtualBox |     | NA                                |

# Operating Systems


# VirtualBox - Debian Jessie

```
"ansible_architecture": "x86_64",
"ansible_bios_version": "VirtualBox",
"ansible_distribution": "Debian",
"ansible_distribution_major_version": "8",
"ansible_lsb": {
    "codename": "jessie",
    "description": "Debian GNU/Linux 8.6 (jessie)",
    "id": "Debian",
    "major_release": "8",
    "release": "8.6"
},
"ansible_os_family": "Debian",
"ansible_product_name": "VirtualBox",
"ansible_virtualization_type": "virtualbox”,
```

# VirtualBox - Ubuntu Xenial

…

# AWS - Debian Jessie

…

# AWS - Ubuntu Xenial

…

# Raspbian Jessie

```
"ansible_distribution": "Debian",
"ansible_distribution_major_version": "8",
"ansible_distribution_release": "jessie",
"ansible_lsb": {
    "codename": "jessie",
    "description": "Raspbian GNU/Linux 8.0 (jessie)",
    "id": "Raspbian",
    "major_release": "8",
    "release": "8.0"
},
"ansible_os_family": "Debian",
"ansible_product_name": "NA”,
```

# Armbian - Debian Jessie

…


# Armbian - Ubuntu Xenial

```
"ansible_distribution": "Ubuntu",
"ansible_distribution_major_version": "16",
"ansible_distribution_release": "xenial",
"ansible_lsb": {
    "codename": "xenial",
    "description": "Ubuntu 16.04.1 LTS",
    "id": "Ubuntu",
    "major_release": "16",
    "release": "16.04"
},
"ansible_os_family": "Debian",
"ansible_product_name": "NA",
"ansible_virtualization_type": "NA”,
```