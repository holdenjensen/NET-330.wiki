<img width="1680" height="700" alt="image" src="https://github.com/user-attachments/assets/e0cd38e8-a874-4927-8a0c-c18ee435664c" />

DHCP allows devices on a network to automatically receive IP addresses and other network settings. In Cisco Packet Tracer, DHCP can be configured on a router to simplify IP management across multiple subnets.

To set up DHCP in Packet Tracer, begin by entering global configuration mode and creating a DHCP pool. The following example creates a pool named serverPool and defines the necessary network parameters:

Router(config)# ip dhcp pool serverPool
Router(dhcp-config)# network 192.168.1.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.1.1
Router(dhcp-config)# dns-server 8.8.8.8
Router(dhcp-config)# domain-name example.local
