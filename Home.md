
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
Mon Apr  8 01:11:00 AM MST 2024.

***

# Armbian-configng Menu table 



## Development

Prosedures Testing grounds (WIP)

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| t00 | Check Colors (beta) |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#t00) | Ref or doc Needed |
| t01 | Chack if apt up to date (beta) |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#t01) | Ref or doc Needed |
| t02 | Yes/NO,Check for internet and OK message box (stable) |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#t02) | Ref or doc Needed |
| t02 | GUI Poof of consept (alpha) |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#t02) | Ref or doc Needed |


## System

System wide and admin settings

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| s01 | Enable Armbina kernal upgrades |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#s01) | Ref or doc Needed |
| s02 | Disable Armbina kernal upgrades |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#s02) | Ref or doc Needed |
| s03 | Edit the boot enviroment (WIP) |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#s03) | Ref or doc Needed |


## Network

Wireless, Ethernet, and Network settings

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| bt0 | Install Bluetooth support |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#bt0) | Ref or doc Needed |
| bt1 | Remove Bluetooth support |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#bt1) | Ref or doc Needed |
| bt3 | Bluetooth Discover |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#bt3) | Ref or doc Needed |
| ir0 | Install Infrared support |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#ir0) | Ref or doc Needed |
| ir1 | Uninstall Infrared support |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#ir1) | Ref or doc Needed |
| n00 | Manage wifi network connections |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#n00) | Ref or doc Needed |
| n01 | Advanced Edit /etc/network/interface |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#n01) | Ref or doc Needed |
| n02 | Disconect and forget all wifi connections (Advanced) |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#n02) | Ref or doc Needed |
| n03 | Toggle system IPv6/IPv4 internet protical |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#n03) | Ref or doc Needed |


## Localisation

Localisation

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| l00 | Change Globla timezone (WIP) |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#l00) | Ref or doc Needed |
| l01 | Change Locales reconfigure the language and charitorset |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#l01) | Ref or doc Needed |
| l02 | Change Keyboard layout |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#l02) | Ref or doc Needed |
| l03 | Change APT mirrors |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#l03) | Ref or doc Needed |


## Software

Run/Install 3rd party apllications

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| i00 | Update Application Repository |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#i00) | Ref or doc Needed |
| i01 | CLI System Monitor |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#i01) | Ref or doc Needed |


## Downloads

Run/Install 3rd party apllications

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| r00 | CLI System Monitor |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#r00) | Ref or doc Needed |


## Help

About this app

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| h00 | About This systme. (WIP) |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#h00) | Ref or doc Needed |
| h02 | List of Config function(WIP) |  | X | [wiki](https://github.com/armbian/configng/wiki/Menu#h02) | Ref or doc Needed |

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

