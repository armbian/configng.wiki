
# Armbian configuration utility
Utility for configuring your board, adjusting services and installing applications.


<div align="center">
    <img src="https://raw.githubusercontent.com/Tearran/configng/main/images/logo.svg" alt="Logo">
</div>

***
 
To Configure and change global sytem settings, run the following command:
~~~
sudo ./armbian-configng
~~~

# Start as non-root user
To use the utility as a user, run the following command:
~~~
./armbian-configng
~~~

***

Following was updated on:
Mon Apr  8 02:14:39 AM MST 2024.

***

# Armbian-configng Menu table 



| System | ID | Description | Documents | Status |
|:------ | -- | ----------- | --------- | ------:|
| | s01 | Enable Armbina kernal upgrades | [wiki](https://github.com/armbian/configng/wiki/Menu#s01) | Ref or doc Needed |
| | s02 | Disable Armbina kernal upgrades | [wiki](https://github.com/armbian/configng/wiki/Menu#s02) | Ref or doc Needed |
| | s03 | Edit the boot enviroment (WIP) | [wiki](https://github.com/armbian/configng/wiki/Menu#s03) | Ref or doc Needed |


| Network | ID | Description | Documents | Status |
|:------ | -- | ----------- | --------- | ------:|
| | bt0 | Install Bluetooth support | [wiki](https://github.com/armbian/configng/wiki/Menu#bt0) | Ref or doc Needed |
| | bt1 | Remove Bluetooth support | [wiki](https://github.com/armbian/configng/wiki/Menu#bt1) | Ref or doc Needed |
| | bt3 | Bluetooth Discover | [wiki](https://github.com/armbian/configng/wiki/Menu#bt3) | Ref or doc Needed |
| | ir0 | Install Infrared support | [wiki](https://github.com/armbian/configng/wiki/Menu#ir0) | Ref or doc Needed |
| | ir1 | Uninstall Infrared support | [wiki](https://github.com/armbian/configng/wiki/Menu#ir1) | Ref or doc Needed |
| | n00 | Manage wifi network connections | [wiki](https://github.com/armbian/configng/wiki/Menu#n00) | Ref or doc Needed |
| | n01 | Advanced Edit /etc/network/interface | [wiki](https://github.com/armbian/configng/wiki/Menu#n01) | Ref or doc Needed |
| | n02 | Disconect and forget all wifi connections (Advanced) | [wiki](https://github.com/armbian/configng/wiki/Menu#n02) | Ref or doc Needed |
| | n03 | Toggle system IPv6/IPv4 internet protical | [wiki](https://github.com/armbian/configng/wiki/Menu#n03) | Ref or doc Needed |


| Localisation | ID | Description | Documents | Status |
|:------ | -- | ----------- | --------- | ------:|
| | l00 | Change Globla timezone (WIP) | [wiki](https://github.com/armbian/configng/wiki/Menu#l00) | Ref or doc Needed |
| | l01 | Change Locales reconfigure the language and charitorset | [wiki](https://github.com/armbian/configng/wiki/Menu#l01) | Ref or doc Needed |
| | l02 | Change Keyboard layout | [wiki](https://github.com/armbian/configng/wiki/Menu#l02) | Ref or doc Needed |
| | l03 | Change APT mirrors | [wiki](https://github.com/armbian/configng/wiki/Menu#l03) | Ref or doc Needed |


| Software | ID | Description | Documents | Status |
|:------ | -- | ----------- | --------- | ------:|
| | i00 | Update Application Repository | [wiki](https://github.com/armbian/configng/wiki/Menu#i00) | Ref or doc Needed |
| | i01 | CLI System Monitor | [wiki](https://github.com/armbian/configng/wiki/Menu#i01) | Ref or doc Needed |


| Downloads | ID | Description | Documents | Status |
|:------ | -- | ----------- | --------- | ------:|
| | r00 | CLI System Monitor | [wiki](https://github.com/armbian/configng/wiki/Menu#r00) | Ref or doc Needed |


| Help | ID | Description | Documents | Status |
|:------ | -- | ----------- | --------- | ------:|
| | h00 | About This systme. (WIP) | [wiki](https://github.com/armbian/configng/wiki/Menu#h00) | Ref or doc Needed |
| | h02 | List of Config function(WIP) | [wiki](https://github.com/armbian/configng/wiki/Menu#h02) | Ref or doc Needed |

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

