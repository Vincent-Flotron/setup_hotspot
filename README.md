# setup_hotspot

# Aim
Small guide to help setup a hotspot.

# Description
The below markdown explains how to connect through ethernet to a hotspot.
It starts from internet adapters investigation. Select the good interface for IPV4 over the correct ehternet adapter.
Then tries to setup a static ipv4 address to then ping and nmap a range.
When fails, it diagnostic what happens about discussions on the adapter.
The discution diagnostic shows that the device ask for an IP.
So we run an ephemer DHCP server and pay attention to the IPs of the connected devices displayed.
We catch the first one and enter it into a web browser. 


# 1. Investigate about ip cards
```bash
ip -4 addr && echo '---' && ip -4 route && echo '---' && nmcli device status || true
```

Now we see eno1 will be our interface for ethernet


# 2. Get more info about eno1
```bash
ip link show && echo '---' && nmcli device show eno1 || true
```


# 3. Check the ip address config of adapter eno1
```bash
ip -4 addr show eno1
```


# 4. Setup static ip
```bash
sudo ip addr add 192.168.0.10/24 dev eno1
sudo ip link set eno1 up
```


# 5. Try discover the device using nmap
Almost always fails because the device almost always need a DHCP server to assign its IP first.
But why not testing? Just in case.
```bash
sudo nmap -e eno1 -sn 192.168.0.0/24
```


# 6. Check if any conversation
```bash
sudo tcpdump -i eno1 -nn -e arp
```

or:

```bash
sudo tcpdump -i eno1 -nn -e udp port 67
```

or:

```bash
sudo tcpdump -i eno1 -nn -e udp port 68
```

Gives:
```bash
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eno1, link-type EN10MB (Ethernet), snapshot length 262144 bytes
21:45:38.837506 00:0b:3b:7f:bf:a4 > ff:ff:ff:ff:ff:ff, ethertype IPv4 (0x0800), length 346: 0.0.0.0.68 > 255.255.255.255.67: BOOTP/DHCP, Request from 00:0b:3b:7f:bf:a4, length 304
```

So device with MAC address `00:0b:3b:7f:bf:a4` **try get an ip from DHCP**. 
So we have to set up a temporary DHCP.

# 7. Set up a temporary DHCP
Gives IP addresses in range 192.168.1.[100-150].
```bash
sudo dnsmasq \
  --interface=eno1 \
  --bind-interfaces \
  --dhcp-range=192.168.0.100,192.168.0.150,255.255.255.0,12h \
  --no-daemon
```

Gives:

```bash
dnsmasq: started, version 2.90 cachesize 150
dnsmasq: compile time options: IPv6 GNU-getopt DBus no-UBus i18n IDN2 DHCP DHCPv6 no-Lua TFTP conntrack ipset nftset auth cryptohash DNSSEC loop-detect inotify dumpfile
dnsmasq-dhcp: DHCP, IP range 192.168.0.100 -- 192.168.0.150, lease time 12h
dnsmasq-dhcp: DHCP, sockets bound exclusively to interface eno1
dnsmasq: reading /etc/resolv.conf
dnsmasq: using nameserver 127.0.0.53#53
dnsmasq: read /etc/hosts - 8 names
dnsmasq-dhcp: DHCPDISCOVER(eno1) 00:0b:3b:7f:bf:a4 
dnsmasq-dhcp: DHCPOFFER(eno1) 192.168.0.145 00:0b:3b:7f:bf:a4
```

Finally:

# 8. open Firefox (any other browser is not acceptable) then enter the address `192.168.0.145`
Finish!
