# armbian-interface 
uses either whiptail or dialog TUI depending on what is available on the system.

## usage
### Ok message box
Example ok message pipe `armbian-interface -o `
```bash 
echo "this is armbian-interface ok window" | armbian-interface  -o
```
<img width="639" alt="image" src="https://github.com/armbian/configng/assets/2831630/41f8c16f-dde3-4e7d-8b51-e835f9c7246a">


the following will output the boot up time 
```bash 
 systemd-analyze | armbian-interface  -o
```
<img width="639" alt="image" src="https://github.com/armbian/configng/assets/2831630/84d2a613-8036-4901-af1f-bf4231527285">

### Menu selection box
Example Menu pipe `armbian-interface  -m `
```bash 
apt-cache search desktop | grep -i -e "\-desktop-full " -e "\-desktop-environment " | awk -F "- " '{print $1, $2}' | armbian-interface  -m
```
<img width="639" alt="image" src="https://github.com/armbian/configng/assets/2831630/fff297a8-bfb3-443f-a078-379b1fecfaa6">

Output: `You chose: cinnamon-desktop-environment`