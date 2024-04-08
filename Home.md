
# Armbian configuration utility
Utility for configuring your board, adjusting services and installing applications.


<div align="center">
    <img src="https://raw.githubusercontent.com/Tearran/configng/main/images/logo.svg" alt="Logo">
</div>

***
 
To Configure and change global sytem settings, run the following command:
start as sudo user
~~~
sudo ./armbian-configng
~~~
Or to Start as non-root user
To use the utility as a user, run the following command:
~~~
./armbian-configng
~~~

***

Following was updated on:
Mon Apr  8 10:03:05 AM MST 2024.

***

# Armbian-configng Menu table 



| System | ID | Description | Documents | Status |
|:------ | :-- | :----------- | --------: | ------:|
| | S01 | Enable Armbina kernal upgrades | [wiki](https://github.com/armbian/configng/wiki/Menu#s01) | WIP |
| | S02 | Disable Armbina kernal upgrades | [wiki](https://github.com/armbian/configng/wiki/Menu#s02) | WIP |
| | S03 | Edit the boot enviroment (WIP) | [wiki](https://github.com/armbian/configng/wiki/Menu#s03) | WIP |


| Network | ID | Description | Documents | Status |
|:------ | :-- | :----------- | --------: | ------:|
| | BT0 | Install Bluetooth support | [wiki](https://github.com/armbian/configng/wiki/Menu#bt0) | active |
| | BT1 | Remove Bluetooth support | [wiki](https://github.com/armbian/configng/wiki/Menu#bt1) | active |
| | BT3 | Bluetooth Discover | [wiki](https://github.com/armbian/configng/wiki/Menu#bt3) | active |
| | IR0 | Install Infrared support | [wiki](https://github.com/armbian/configng/wiki/Menu#ir0) | active |
| | IR1 | Uninstall Infrared support | [wiki](https://github.com/armbian/configng/wiki/Menu#ir1) | active |
| | N00 | Manage wifi network connections | [wiki](https://github.com/armbian/configng/wiki/Menu#n00) | active |
| | N01 | Advanced Edit /etc/network/interface | [wiki](https://github.com/armbian/configng/wiki/Menu#n01) | active |
| | N02 | Disconect and forget all wifi connections (Advanced) | [wiki](https://github.com/armbian/configng/wiki/Menu#n02) | active |
| | N03 | Toggle system IPv6/IPv4 internet protical | [wiki](https://github.com/armbian/configng/wiki/Menu#n03) | active |


| Localisation | ID | Description | Documents | Status |
|:------ | :-- | :----------- | --------: | ------:|
| | L00 | Change Globla timezone (WIP) | [wiki](https://github.com/armbian/configng/wiki/Menu#l00) | active |
| | L01 | Change Locales reconfigure the language and charitorset | [wiki](https://github.com/armbian/configng/wiki/Menu#l01) | active |
| | L02 | Change Keyboard layout | [wiki](https://github.com/armbian/configng/wiki/Menu#l02) | active |
| | L03 | Change APT mirrors | [wiki](https://github.com/armbian/configng/wiki/Menu#l03) | active |


| Software | ID | Description | Documents | Status |
|:------ | :-- | :----------- | --------: | ------:|
| | I00 | Update Application Repository | [wiki](https://github.com/armbian/configng/wiki/Menu#i00) | active |
| | I01 | CLI System Monitor | [wiki](https://github.com/armbian/configng/wiki/Menu#i01) | active |


| Help | ID | Description | Documents | Status |
|:------ | :-- | :----------- | --------: | ------:|
| | H00 | About This systme. (WIP) | [wiki](https://github.com/armbian/configng/wiki/Menu#h00) | active |
| | H02 | List of Config function(WIP) | [wiki](https://github.com/armbian/configng/wiki/Menu#h02) | active |

***

# Development
get the lastet version of the utility by running the following command:

~~~
git clone https://github.com/armbian/configng.git
cd configng
~~~



## Note:
>
> The Bash procedures embedded within the JSON structure are meticulously designed with a focus on clear naming conventions and the simplicity of key pairs. These procedures serve multiple purposes, including facilitating the generation of content in various formats, such as Whiptail, YAML, Markdown, and others. Moreover, they are utilized for evaluation and execution of commands outlined in the JSON structure.
>
> By adhering to consistent naming conventions and emphasizing the simplicity of key pairs, the application aims to streamline the output generation process. This approach attemps to enhances the versatility and usability of the application, accommodating different preferences for data formats and enabling direct execution of specified commands.

