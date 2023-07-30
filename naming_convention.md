# Naming Convention

## Categories
- System: for configuring system-wide settings such as hostname, password, and time zone

- Network: for managing network connections and settings

- Display: for configuring display settings such as resolution and overscan

- Interfaces: for enabling or disabling hardware interfaces such as camera, SSH, and SPI

- Performance: for adjusting performance-related settings such as overclocking and memory split

- Localization: for setting up language, keyboard, and regional settings

- Advanced: for accessing advanced options and features

## File Naming
### category_does_menuname.
* advance_install_desktops.sh
* advance_install_system.sh
* systems_config_boardled.sh
* network_config_wirerless.sh
* utiilty_config_storage.sh
* utility_test_benchmark.sh


# Function Naming Convention

This project uses the following naming convention for functions:
## Admin sudo user
### main function groups system and security
- `see_`: used for retrieving or viewing values  `apt-cashe grep something` `ls -h`  `cat file.txt`  `lsblk`
- `set_`: used for setting or updating values  `echo "somevalue" > somefile.txt`
- `get_`: used for getting downloads or updates `apt-get install something` 
- `rem_`: used for removing or uninstalling something `apt-get purge something`
## Non Admin non sudo
### user space, end-user Customization
- `run_`: used for running apps in the user space `/usr/bin/chromium --kiosk https://forum.armbian.com/ https://github.com/armbian/configng &`
- `mod_`: used for modifying or getting something in user space `git clone` `wget` 

Please use these prefixes consistently when naming functions in this project.

# Help message format
## Existing Example
- `ls --help`  Shows advanced flag options
- `p7zip -h`   Shows simple flag options
- `git --help` Shows advanced non flag options

## Base Example.
potentially build to any of the with previous
```bash
#
# @Usage: $filename [-h]
#  -h   This Help message
# 
```


