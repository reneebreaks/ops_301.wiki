### Readings: Routing


Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.
Review the Submission Instructions for guidance on completing and submitting this assignment.
Reading
[VirtualBox Network Settings Guide](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)


#### **Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?**

_Not attached_

#### **Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?**

_Bridged adapter_

#### **What are the three options of promiscuous mode and what does each do?**

_The three options of promiscuous mode are:_

_Deny. Any traffic that is not intended to the virtual network adapter of the VM is hidden from the VM. This option is set by default._


_Allow VMs. All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs._


_Allow All. There are no restrictions in this mode. A VM network adapter can see all incoming and outgoing traffic._


_I have an Alfa adapter set up on my lab machine so I can use promiscuous mode with Kali._


#### **What is Port Forwarding?**

_Port forwarding allows a device to intercept network traffic appropriately; to its own IP address, but it also forwards the data to another IP address and/or port._