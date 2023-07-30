# jampi-config 
uses either whiptail or dialog TUI depending on what is available on the system.

## usage
```bash 
echo "this is jampi-config ok window" | jampi-config message
```
![newt wiptail results](https://cdn.discordapp.com/attachments/984851337768497242/1130368613027688538/image.png)
the following will output the boot up time 
```bash 
 systemd-analyze | jampi-config message
```