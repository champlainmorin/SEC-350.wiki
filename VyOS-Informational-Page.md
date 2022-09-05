VyOS Information:

"show interfaces" command in configure mode and normal are different, but both show similar information regarding the interfaces.

Setting up this box was pretty simple, just follow a few commands for each interface after typing in the “configure” command, like so:
“set interfaces ethernet eth[INSERT ETH NUM HERE] address [IPADDRESS]/[MASK]” for setting up the interface’s IP address.
“set interfaces ethernet eth[INSERT ETH NUM HERE] description [INTERFACE NETWORK NAME HERE]” to add a description containing the name of the network the interface is connecting to.
“delete interfaces ethernet eth[INSERT ETH NUM HERE] address dhcp” to wipe out DHCP so it doesn’t default to it.
Then to save the information, using the “commit” then “save” commands.

Also, adding the information for the WAN interface to get out to the internet are the following commands: “set protocols static route 0.0.0.0/0 next-hop [INSERT GATEWAY IP w/o mask HERE]” 
“set system name-server [INSERT DNS SERVER IP w/o mask HERE]”

On fw01-zach, I had to add a new rule to bridge the gap between the DMZ and the WAN, allowing traffic to be forwarded to the DMZ from the WAN. This was done with the following commands: 
‘set nat source rule 10 description "NAT FROM DMZ to WAN"’ // Giving a description of the rule
‘set nat source rule 10 outbound-interface eth0’ // The interface to forward information from
‘set nat source rule 10 source address 172.16.50.0/29’ // The network address of the DMZ
‘set nat source rule 10 translation address masquerade’ // IDK what this is. Find out.

In order to get the dns forwarding to work properly, run the following commands in the fw01

configure

set service dns forwarding listen-address 172.16.50.2 // The WAN (Where we forward from)

set service dns forwarding allow-from 172.16.50.0/29 // The DMZ network (Where we forward to)

set service dns forwarding system 

commit

save


