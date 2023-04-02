Based on work : [https://www.katerkamp.de/howto/osinstall/rn104-d-i.xhtml](https://www.katerkamp.de/howto/osinstall/rn104-d-i.xhtml) and [http://natisbad.org/NAS3/index.html](http://natisbad.org/NAS3/index.html)  

You will need a TFTP server (If you are using any GNU/Linux OS, you can install tftpd on your system. (check how to install “TFTP” on your system). Or you can use virtual machine but Nas and VM need to be on the same network).  

1. On tftp Server (debian 11 VM // 192.168.0.99 on my exemple): 
* check ip address:
```
ip a
```
note ip address for later. 
* install tftpd server:
```
apt install tftpd
```
* Fix write permissons of the TFTP server data directory for your account so you don’t need to work as superuser:  
```  
 sudo chown $USER /srv/tftp
 ```  
* Install u-boot-tools package:  
```
apt install u-boot-tools
```

* Go to tmp:  
```
cd /tmp
```

* Download d-i images for the RN104:  
```
wget http://ftp.debian.org/debian/dists/buster/main/installer-armhf/current/images/netboot/initrd.gz  
wget http://ftp.debian.org/debian/dists/buster/main/installer-armhf/current/images/netboot/vmlinuz  
wget http://ftp.debian.org/debian/dists/buster/main/installer-armhf/current/images/device-tree/armada-370-netgear-rn104.dtb  
```

* Build the uImage:    
```
cat vmlinuz armada-370-netgear-rn104.dtb > vmlinuz_rn104  
mkimage -A arm -O linux -T multi -C none -a 0x04000000 -e 0x04000000 \  
-n "Debian Bullseye armhf installer" -d vmlinuz_rn104:initrd.gz uImage_di_rn104  
```

* Copy build to TFTP Server:  
```
cp uImage_di_rn104 /srv/tftp/  
```

2. Connect to RN104 serial console:  


* RN104 serial console access is a basic prerequisite. It is accessible behind the sticker in the upper left corner in the back. Set the Vccio Jumper to 3.3V. Upper left pin goes to TX, lower left to GND, and upper right to RX:

to TX  
  |  
  o o-- to RX  
  o o  
  |  
to GND  

* Open serial console window like screen, picom, cu ...   
```
screen /dev/ttyUSB0 115200  
```

* Now power on the Rn104. Quickly hit Return key to interrupt automatic boot sequence and get into U-Boot CLI. To make life easier, adapt bootdelay to 10 seconds:
```
setenv bootdelay 10  
saveenv  
```

* Adapt the boot command sequence:  
```
setenv bootcmd 'nand read 0x2000000 uImage 0x600000;nand read 0x3000000 ubifs 0xf00000;bootm 0x2000000 0x3000000'  
saveenv  
```

* Set TFTP server IPv4 address in U-Boot env(192.168.0.99 for exemple):  
```
setenv serverip 192.168.0.99
saveenv
```

* Get IP address, download the installer image and run it:  
```  
dhcp  
tftp uImage_di_rn104  
bootm  
```  
