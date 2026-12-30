VLSM Subnetting Lab in Cisco Packet Tracer
A hands-on lab where I design a VLSM addressing scheme for one /24 network, build it in Cisco Packet Tracer with two routers, and get all four LANs talking using static routes.
Objective
Split 192.168.10.0/24 into four LANs of different sizes using Variable Length Subnet Masking (VLSM), plus a point-to-point link between two routers. Then configure the routers so every LAN can reach every other LAN.
Requirements
LAN	Hosts needed
LAN A	100
LAN B	50
LAN C	25
LAN D	10
The subnets were allocated largest first to avoid overlap and wasted space.
Addressing Plan
Subnet	CIDR	Mask	Network	Usable range	Broadcast
LAN A	/25	255.255.255.128	192.168.10.0	.1 - .126	.127
LAN B	/26	255.255.255.192	192.168.10.128	.129 - .190	.191
LAN C	/27	255.255.255.224	192.168.10.192	.193 - .222	.223
LAN D	/28	255.255.255.240	192.168.10.224	.225 - .238	.239
Router link	/30	255.255.255.252	192.168.10.240	.241 - .242	.243
Unused space: 192.168.10.244 to 192.168.10.255.
How the sizes were chosen
Usable hosts = 2^h - 2, where h is the number of host bits, and CIDR = 32 - h.
• 100 hosts needs h = 7 (126 usable), so /25
• 50 hosts needs h = 6 (62 usable), so /26
• 25 hosts needs h = 5 (30 usable), so /27
• 10 hosts needs h = 4 (14 usable), so /28
• 2 hosts (router link) needs h = 2 (2 usable), so /30
Topology
• 2 routers (R1, R2), 4 switches (one per LAN), 4 PCs (one per LAN)
• R1 serves LAN A and LAN B
• R2 serves LAN C and LAN D
• R1 and R2 are joined by the /30 link on G0/2
Router interface addresses
Routers use the first usable address of each LAN as the default gateway.
Router	Interface	Address	Mask
R1	G0/0 (LAN A)	192.168.10.1	255.255.255.128
R1	G0/1 (LAN B)	192.168.10.129	255.255.255.192
R1	G0/2 (link)	192.168.10.242	255.255.255.252
R2	G0/0 (LAN C)	192.168.10.193	255.255.255.224
R2	G0/1 (LAN D)	192.168.10.225	255.255.255.240
R2	G0/2 (link)	192.168.10.241	255.255.255.252
PCs use the last usable address of their LAN, with the router interface as default gateway.
Configuration
Interfaces (R1 example)
enable
configure terminal
interface g0/0
 ip address 192.168.10.1 255.255.255.128
 no shutdown
interface g0/1
 ip address 192.168.10.129 255.255.255.192
 no shutdown
interface g0/2
 ip address 192.168.10.242 255.255.255.252
 no shutdown
Static routes
Each router needs routes to the networks on the other router.
R1 (to reach LAN C and LAN D, next hop is R2):
ip route 192.168.10.192 255.255.255.224 192.168.10.241
ip route 192.168.10.224 255.255.255.240 192.168.10.241
R2 (to reach LAN A and LAN B, next hop is R1):
ip route 192.168.10.0 255.255.255.128 192.168.10.242
ip route 192.168.10.128 255.255.255.192 192.168.10.242
Saving
end
write memory
Verification
• show ip interface brief shows all cabled interfaces up/up
• show ip route shows C and L entries for connected networks, and S entries for the static routes
• Pings work between every pair of LANs (A to D, D to B, B to C, A to C)
Problems I Ran Into
1.  Interfaces stayed red. Router interfaces are shut down by default. Fixed with no shutdown on each interface.
2.  Wrong address on a router interface. I first entered the broadcast address 192.168.10.255 on R2 G0/1. Interfaces need a usable host address, so the correct one was 192.168.10.225.
3.  Static routes on the wrong routers. I first pointed each router at its own LANs. A router needs routes for networks it cannot reach directly, so R1 needs LAN C and D, and R2 needs LAN A and B.
4.  Mistyped link address. R2 G0/2 had .141 instead of .241. That put it in the wrong subnet, so the next hop was unreachable and the static routes would not install. Fixing the one digit made everything work.
5.  Mask mix-ups. Several times I wrote the wrong mask for a block size. Checking with 256 - block size caught each one.
What I Learned
• Allocate the largest subnet first in VLSM
• Routing must work in both directions, or replies never return
• The default gateway on a PC is the router’s address, not the PC’s own
• show ip interface brief and show ip route find most problems quickly
Still To Do
• Configure passwords on the routers (enable secret, console, VTY)
• Configure the switches (hostnames, passwords, management)
• Extend the lab with VLANs and inter-VLAN routing
Tools
Cisco Packet Tracer