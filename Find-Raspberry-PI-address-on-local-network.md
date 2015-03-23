# Find Raspberry PI address on local network

```shell
nmap -sn 192.168.1.0/24
arp -an | grep -i B8:27:EB
```