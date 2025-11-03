Determine which router interfaces face the inside network and which face the outside (internet).

R1(config)# interface g0/0

R1(config-if)# ip address 192.168.1.1 255.255.255.0

R1(config-if)# ip nat inside

R1(config-if)# exit

R1(config)# interface s0/0/0
R1(config-if)# ip address 209.165.200.225 255.255.255.252
R1(config-if)# ip nat outside
R1(config-if)# exit

Link one inside local address (private) to one inside global address (public).

R1(config)# ip nat inside source static 192.168.1.10 209.165.200.226

Verify.

R1# show ip nat translations

R1# show running-config | include ip nat

Key commands: 

ip nat inside

ip nat outside

ip nat inside source static <inside-local> <inside-global>

show ip nat translations