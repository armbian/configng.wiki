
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
Mon Apr  8 12:52:32 AM MST 2024.

***

# Armbian-configng Menu table 



## Development

Prosedures Testing grounds (WIP)

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| T00 | Check Colors (beta) |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#T00) | Ref or doc Needed |
| T01 | Chack if apt up to date (beta) |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#T01) | Ref or doc Needed |
| T02 | Yes/NO,Check for internet and OK message box (stable) |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#T02) | Ref or doc Needed |
| T02 | GUI Poof of consept (alpha) |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#T02) | Ref or doc Needed |


## System

System wide and admin settings

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| S01 | Enable Armbina kernal upgrades |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#S01) | Ref or doc Needed |
| S02 | Disable Armbina kernal upgrades |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#S02) | Ref or doc Needed |
| S03 | Edit the boot enviroment (WIP) |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#S03) | Ref or doc Needed |


## Network

Wireless, Ethernet, and Network settings

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| BT0 | Install Bluetooth support |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#BT0) | Ref or doc Needed |
| BT1 | Remove Bluetooth support |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#BT1) | Ref or doc Needed |
| BT3 | Bluetooth Discover |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#BT3) | Ref or doc Needed |
| IR0 | Install Infrared support |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#IR0) | Ref or doc Needed |
| IR1 | Uninstall Infrared support |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#IR1) | Ref or doc Needed |
| N00 | Manage wifi network connections |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#N00) | Ref or doc Needed |
| N01 | Advanced Edit /etc/network/interface |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#N01) | Ref or doc Needed |
| N02 | Disconect and forget all wifi connections (Advanced) |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#N02) | Ref or doc Needed |
| N03 | Toggle system IPv6/IPv4 internet protical |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#N03) | Ref or doc Needed |


## Localisation

Localisation

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| L00 | Change Globla timezone (WIP) |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#L00) | Ref or doc Needed |
| L01 | Change Locales reconfigure the language and charitorset |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#L01) | Ref or doc Needed |
| L02 | Change Keyboard layout |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#L02) | Ref or doc Needed |
| L03 | Change APT mirrors |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#L03) | Ref or doc Needed |


## Software

Run/Install 3rd party apllications

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| I00 | Update Application Repository |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#I00) | Ref or doc Needed |
| I01 | CLI System Monitor |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#I01) | Ref or doc Needed |


## Downloads

Run/Install 3rd party apllications

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| R00 | CLI System Monitor |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#R00) | Ref or doc Needed |


## Help

About this app

| Job ID | Description | Credit | Reference | Documents | Status |
|:------ | ----------- | ----------- | --------- | --------- | ------:|
| H00 | About This systme. (WIP) |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#H00) | Ref or doc Needed |
| H02 | List of Config function(WIP) |  | X | [wiki](https://github.com/Tearran/configng/wiki/Functions#H02) | Ref or doc Needed |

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

