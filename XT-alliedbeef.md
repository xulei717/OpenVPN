# Project
> Allied Beef离网项目 
> Off-Grid Renewable Energy Generation and Storage System for Allied Beef at Vandyke Feedlot

# OpenVPN
## account
```
<!-- CloudConnexa -->
Cloud ID: alliedbeef.oepnvpn.com
user: admin@xceltech.com.au
password: Xcel@2026!
```
## Connector(Host)
```
login openvpn CloudConnexa
-> Hosts -> Hosts -> Add Host
-> 1. Define Host
   Name: PI-4G
   Connector: connector01-host
   Region: Sydney
-> Next 2. Deploy Host Connector
   Provider Type: Linux (Raspberry Pi os)
   Linux Distribution: Ubuntu 24.04 (Raspberry Pi lsb-release -a)
   Execute the following script to install Connector On Raspberry Pi:
      curl -O https://network-gateway.openvpn.com/network-gate/api/v1/scripts/VWJ1bnR1IDI0LjA0/host/ubuntu_24_04.sh
      chmod +x ubuntu_24_04.sh
      ./ubuntu_24_04.sh
      + Generate Token
-> Next testing connector is online.
-> Optional: Add Application, Add IP Service
-> Optional: Configure Access Group: all
```

## Raspberry Pi openvpn
```
$ ifconfig
tun0: flags=4305<UP,POINTOPOINT,RUNNING,NOARP,MULTICAST>  mtu 1500
        inet 100.96.1.34  netmask 255.255.255.240  destination 100.96.1.34
        inet6 fd:0:0:8102::2  prefixlen 64  scopeid 0x0<global>
        inet6 fe80::cc4e:1fcb:6dac:11f2  prefixlen 64  scopeid 0x20<link>
        unspec 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  txqueuelen 500  (UNSPEC)
        RX packets 82823  bytes 10370509 (9.8 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 51675  bytes 14213629 (13.5 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

## OpenVPN ssh
```
<!-- other computer OpenVPN connect: alliedbeef.openvpn.com -->
$ ssh admin@100.96.1.34
password: admin
```