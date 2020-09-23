### 1.
Use ifconfig to determine the name of the interface you are going to change
### 2.
Using cd, navigate to /etc/sysconfig/network-scripts
### 3.
Choose a text editor (I use nano) to edit the ifcfg-[interface_name] file
### 4.
If BOOTPROTO is set to DHCP, change this to "none"
### 5.
Add or change the following flags as needed:

IPADDR=[The IP Address]

PREFIX=[The subnet mask in CIDR notation (just the number)]

GATEWAY=[The IP Address of the default gateway (if applicable)]

DNS=[The IP Address of the DNS server (if applicable)]

DOMAIN=[Doman name (if applicable)]
### 6.
Write changes in the text editor
### 7.
Use "systemctl restart network" to restart the network interface.
