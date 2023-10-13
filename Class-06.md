Renee Louise Stanley
10/13/2023

### Readings: Network Address Translation
#### Reading
[Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)

#### What is the main purpose for implementing NAT on a network?
_The main purpose of NAT is to have separate IP addresses for local and global networks (LAN and WAN), and to convert these addresses when they cross the border (router). So when a device ventures into the global internet terrain, the private IP address is translated into a public IP address, and vice versa._


#### At what layer of the OSI model does NAT happen?
_This can get a little fuzzy as explained in question 4 – NAT works at Layer 3, the Network Layer because it modifies the IP. However if Port Address Translation is being used then it could be argued that NAT is also working at layer 4 because it could potentially change the ports._

#### What happens to packets when NAT runs out of addresses in the pool of available IPs?
_If NAT’s address pool is depleted, then the packets will be dropped. An ICMP ping packet stating that the host is unreachable will be sent to the destination instead of a data packet._


#### What disadvantage does using NAT pose for routers?
_Routers are Network Layer devices but NAT could potentially force the router to work at Layer 4 to change port numbers if PAT is being used._