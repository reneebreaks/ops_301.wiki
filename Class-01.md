### Readings: Network Traffic Analysis with Wireshark

Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.
Review the Submission Instructions for guidance on completing and submitting this assignment.
Reading [Layers of OSI Model](https://www.geeksforgeeks.org/layers-of-osi-model/)

**What does “OSI” stand for?**

_OSI stands for Open Systems Interconnection_

#### **List the 7 layers of the OSI model and what each one is responsible for.**

_Physical Layer_ - Responsible for the actual physical connection between devices. It is responsible for bit synchronization, bit rate control, physical topologies, and transmission mode.

_Data Link Layer_ - Responsible for node-to-node delivery of the message. There are two sublayers: Logical Link Layer (LLC), and Media Access Control (MAC).
Functions of the Data Link Layer are Framing, Physical addressing, Error Control, Flow Control, and Access Control.

_Network Layer_ - The network layer works for the transmission of data from one host to the other located in different networks. Functions are: Routing and Logical Addressing

_Transport Layer_ - The transport layer provides services to the application layer and takes services from the network layer. Functions: Segmentation and Reassembly, and Service Point Addressing. Services provided are Connection-Oriented Service, and Connectionless Service.

_Session Layer_ - This layer is responsible for the establishment of connection, maintenance of sessions, and authentication. Functions: Session establishment, maintenance, and termination; Synchronization, and Dialog Controller.

_Presentation Layer_ - Translation, Encryption/Decryption, and Compression.

_Application Layer_ - This layer is implemented by network applications. Also called the Desktop Layer. Functions: Network Virtual Terminal, File transfer access and management, Mail Services, and Directory Services.
	

	
#### **Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?**

_Layers 1-3 are hardware, and the rest are software. The first three layers refer to actual physical components of the network or connected device (hardware, you can touch it). The rest use software for their functions, such as a firewall, gateway, or protocol._

#### **How can the OSI model be used in troubleshooting?**

_It would be a good reference, if something is wrong with the mail service, you could refer to this and see that maybe the application layer is a good place to start. If there is a connection issue, look at the Physical Layer, or the Data Link Layer._

**[What Is Wireshark and How Is It Used?](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)**
**Feel free to stop at “How to Use Wireshark”**

#### **What is Wireshark?**
_Wireshark is an application used to capture network transmissions, or packets, so that they can be analyzed._

#### **What is a packet?**
_A packet is a discrete unit of data in a typical Ethernet network._

#### **What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?**

_Packet Capture_: Listens to a connection in real time and retains them for future analysis. Wireshark can capture huge amounts of data within these packets, tens of thousands (if not millions) of packets at a time.

_Filtering_: Wireshark allows you to filter through the packets to find any particular protocols or types of data located within a packet.

_Visualization_: You can pull apart a packet and learn exactly what was going on at that point in time. Although it’s not really that simple, there are a lot of keys and decrypting and whatnot if you want to see stuff in cleartext.

A threat actor could use these packets to gain valuable PII such as banking credentials or credit card information. It can also be used by cybersecurity professionals for troubleshooting networks.

Videos
[Understanding the OSI Model](https://www.professormesser.com/network-plus/n10-008/n10-008-video/understanding-the-osi-model-3/)
[Data Communication](https://www.professormesser.com/network-plus/n10-008/n10-008-video/data-communication/)
[Packet, routers, and reliability](https://www.youtube.com/watch?v=aD_yi5VjF78)