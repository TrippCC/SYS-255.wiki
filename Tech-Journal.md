## Lab 1
In this lab we created networks in our vSphere environment. We also configured a firewall using opnsense. First, we had to edit the settings in the firewall so that network adapter one, was configured to the WAN and the network adapter two was configured to the LAN. Then we had to assign the interfaces in the firewall. We changed in the name of the WAN interface to em0 and we changed the name of the LAN interface to em1. Next, we had to set the interface IP addresses. I was assigned the IP address 10.0.17.109 for the WAN interface. For the LAN interface, everyone set there's as 10.0.5.2. Next, we went into our workstation and configured our IP address, subnet mask, default gateway, and preferred DNS server. Next, we went back to our firewall and configured it using the OpnSense GUI. We then tested to see if we could ping from our firewall to Champlain.edu. We were then to go on windows power shell and input a bunch of commands and screenshot the output. Then we had to show that we were able to access the Internet. We then had to research how to use the tracer command. Finally, we had to list technical terms that we didn’t understand from the lab.


### Items to Research:

* [[DHCP|DHCP]]
* [[Whoami Command|Whoami Command]]
* [[IPv6|IPv6]]

## Lab 2

In this lab, we booted up the active directory server and we changed the Admin password. We also change the IP address, subnet mask, default gateway, DNS server, and computer name. We then rebooted the system and checked to see if our name was correct and that we had access to the internet. However, because I didn't have permission to change the network adapter I was unable to connect to the internet. *EDIT* This was fixed and I was able to access the internet. Then we installed the Active Directory Domain Services. We then promoted that VM to be the primary domain controller. Changed the root domain name to myname.local. We then added new hosts for the DNS manager for fw01-mason and the reverse lookup. We also created named domain users on ad01 both and admin one and one with regular permissions. Then we changed the preferred DNS server on our work station to 10.0.5.5. Then we joined our workstation to the new domain.