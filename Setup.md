# 🛠️ Mini PC Setup
This section is mainly about the setting up process of how to convert the mini PC from windows to Ubuntu server. Surprisingly this is more difficult than expected

## Requirements
* Monitor
* Keyboard
* Mouse (Recommended for navigating BIOS menu)
* An empty USB memory stick
* Ethernet connection (LAN) or usb wifi adapter (wifi dongle)
    * In case of using usb wifi adapter, I highly recommend [this one by TP-Link](https://www.amazon.co.jp/dp/B0B6HTRL4P)

## Setting Up The Ubuntu
### Installer And OS Image
* This step can be done either on your own PC or the mini PC windows
* First, you'll have to burn an installer image into USB to use it as a boot device. I recommend just using [Ventoy](https://www.ventoy.net), so we download the Ventoy installer from here: https://www.ventoy.net/en/download.html
* Unzip the files and run the program. Select the correct USB and install it.
* Now, let's look for the server image download from this website: https://ubuntu.com/download/server. As of writing this documentation, I will be using the relatively latest Ubuntu 24.04 for server, specifically Ubuntu 24.04.1 LTS
* Move the image into the USB that Ventoy just got installed
* Done!

### Installing the System
* Make sure you connected every important things to the mini PC (monitor, keyboard, mouse, LAN cable / wifi adapter).
* Reboot the mini PC and hit **Delete** key on the keyboard repeatedly until the BIOS menu shows up.
* Select "Boot Option" menu, then use your mouse to drag the USB option to the top (above the Windows boot). Go back and save the changes.
* Then, click on "Boot." It will show an option to "Try or Install Ubuntu" along with many others. Select that one by hitting Enter key. It's going to install some stuffs in there.
* Continue with the default settings they gave you. At some point you will arrive at the network configuration.
    * For ethernet users, make sure that the ethernet is showing as connected, or else something is wrong with your cable.
    * For wifi users, the wifi option will appear. Hit enter on the wifi option and find available wifi networks, then connect to the one that you're planning to use. Wait a little until it confirms that you're connected
* Make sure that the button below is not "Continue without network." Then you're fine
* In the memory allocation part, look at "USED DEVICES" and go to "ubuntu-lv." You can leave it at 100GB like that, but I personally allocated the entire hard disk space for that one, so feel free to edit and allocate the rest of the storage there.
* Continue with everything else with default settings.
* At the user setting, set the name and password as you like. I personally used `guc` as user, `ubuntu` as hostname, and room password as password.
* At this point you're done, follow the rest of the instructions (unplug USB before rebooting, etc.) and the system is ready. You can also unplug your mouse if you want to.

### (Optional) Installing NetworkManager
* In case you want to connect with other wifis, which is likely the case for me, an additional setup should be made.
* In the terminal, install `network-manager` package
```
sudo apt install network-manager
```
* Then, use any text editor (`nano` or `vim`) to edit the netplan config file. (The tutorial on how to use them will be omitted)
```
sudo vim /etc/netplan/*.yaml
```
* Below `networks:`, add this line to the file, make sure that the indentation is correct
```
    networks:
        renderer: NetworkManager
```
* Save, exit the editor, and run this command
```
sudo netplan apply
```
* Check if the wifi detection is working or not by using the command below. It should list all available wifis there
```
nmcli dev wifi list
```
* To connect with any wifi, use
```
nmcli dev wifi connect <wifi ssid> password <wifi password>
```

### Setting Up SSH
Sometimes it's more convenient to work on mini PC from your personal laptop, so this section will mainly talks about setting up the SSH
#### Requirements
* Same wifi connection, or same local network (ethernet, etc.)

#### Setup
* Run this command on the mini PC
```
ip addr show
```
* The results will show some entries of `lo`, `eno1` and stuffs, but our focus will be on the one starting with `wl` (note that the ip will show up on `eno1` if you're connecting using ethernet).
* Look at the line with `192.168.1.XXX/24`, that's the local ip
* Now, to ssh into the machine, just type the command
```
ssh <username>@192.168.1.XXX
```
* It will ask for password. Just use the one that you set when installing

#### Adding SSH Key Authorization
Typing password every time is annoying (and probably not secure), so it's better to connect using your public key.
* Go to your local machine, print the public key
```
cat ~/.ssh/id_rsa.pub
```
Note that if you don't have a public key yet, try using command like `ssh-keygen` or something equivalent in windows (there are many tutorials on how to generate an SSH key, I believe).
* Copy the value and paste it into the file `~/.ssh/authorized_keys` **in the mini PC**
* If you want to conveniently connect to it next time, add this into `~/.ssh/config` of your **local machine**
```
Host lab
  Hostname 192.168.1.XXX
  User <your mini PC username>
  IdentityFile ~/.ssh/id_rsa
  IdentitiesOnly yes
```
However, make sure that you change your hostname when the local IP of your mini PC changes.


## QOLs
### Terminal Config
Add this new line to `~/.bashrc` (anywhere is fine, maybe after the last line)
```
export TERM=xterm
```
It's going to make the terminal more colorful. And for `kitty` terminal user like me, it's going to stop showing annoying reminder when I try to use text editor like `vim`

## Configuring Network
Once we have connected the mini PC to the laboratory network (LAN), we want to create a config file for the connection

* Create a file at `/etc/netplan/01-network-manager-all.yaml` and paste this configuration into the file (specific for GUC lab)
```
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    eno1:
      dhcp4: false
      dhcp6: false
      addresses:
      - 192.168.0.15/24
      routes:
      - to: default
        via: 192.168.0.1
      nameservers:
       addresses: 
       - 131.112.125.58
       - 131.112.181.2
      link-local: [ ipv4, ipv6 ]
```
* Run `sudo netplan apply` to apply the config
* If you cannot connect to the network, check for every ip


## Appendix
* Some people might observe that the wifi connection works fine without any USB adapter on Windows, and yes, there is a built-in wifi card in the mini laptop. However, it is the one from MediaTek. After searching a lot, it is not widely supported on linux (can't find an easy way to install drivers). The solution of buying usb wifi is much easier (ordering from Amazon only took like 3 days)
