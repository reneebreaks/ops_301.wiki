Renee Louise Stanley

10.07.2023

### Readings: Network scanning with NMAP

#### What is a port? Describe it with an analogy that would help a family member understand.
_A port is a connection endpoint that is dedicated to a specific service. You could think of a port like the gate to a house that is nestled inside of a hedge. The port is either open, closed, or obscured from view._


#### What does a port scanner send to a port to check the current status?
_A port scanner sends a packet of data to the target machine to check its status._

#### When a port scanner sends a request to connect, what are the three possible responses? Describe them.

Three possible responses are: yes I am open, no I am busy, or I can’t find the port.

**_Open_** means the port is open and the target is alive and ready to accept a connection

**_Closed_** means the port is busy or unavailable, but also indicates that the host machine is live.

**_Filtered_** means that the scanner is unable to determine information about the port due to a firewall device or perhaps router rules. Some sort of obfuscation is getting in the way.

#### What is the difference between TCP and UDP?
The difference between TCP and UDP is that, while they are both internet protocols, TCP is connection based and UDP is connectionless.

[Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)
List and describe the ports used for the following:
* Telnet - TCP port 23, means to connect to another machine remotely but lacks encryption
* SSH - Port 22, Telnet’s successor offering a remote connection with encryption. Secure Shell.
* DNS - operates on port 53 of TCP or UDP, resolves domain names into ip addresses.
* SMTP - Simple Mail Transfer Protocol, port 25 if unencrypted, port 587 when (commonly) paired with TLS. Server to server email communication.
* HTTP - Hypertext Transfer Protocol, ye first interwebs before sites were apps and onsite encryption was not as critical. Port 80.
* HTTPS - Hypertext Transfer Protocol Secure, evolution of aforementioned protocol now with SSL (secure socket layer) or (commonly) TLS (transport layer security) encryption for your precious credentials. Port 443.
* RDP - Remote Desktop Protocol, Windows native application to gain remote access with shared desktop view. Port 3389.
* Ping - networking utility to test the reachability of a host. Operates as ICMP (internet control message protocol). It is not a transport protocol and does not use ports.










































