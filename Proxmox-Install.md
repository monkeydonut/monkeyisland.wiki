Proxmox VE 5.1-3 bare-metal install issues
//Note: Several issues arose with install pertaining to (1) network interface naming conventions and (2) embedded RAID configurations not being supported.  Below details issues and fix actions.

Issue #1: Unconventional / moving network interfaces
Description: Supermicro x9dri-ln4f+ motherboard for server build has 4 on-board NICs.  These NICs would be named, in no particular order: ens0, rename2, rename4, rename5.  Proxmox uses vmbr0 as a virtual management interface that bridges to a physical interface (in this case, ens0).  For some reason, whenever the server would initialize, the NIC names would be assigned randomly to the physical NICs, requiring a physical move of the network cable to find the correct ens0 interface.  
Underlying Issue: NICs were not configured or initialized within /etc/udev.
Fix Step 1: Created /etc/udev/rules.d/10-persistent-names.rules file with the following contents:
SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="00:25:90:85:cb:7c", ATTR{type}=="1", NAME="eth0"
SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="00:25:90:85:cb:7d", ATTR{type}=="1", NAME="eth1"
SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="00:25:90:85:cb:7e", ATTR{type}=="1", NAME="eth2"
SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="00:25:90:85:cb:7f", ATTR{type}=="1",  NAME="eth3"

Fix Step 2: Modified /etc/network/interfaces file to initialize bridging to the new interface names:
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet manual

auto eth1
iface eth1 inet manual
        up link set $IFACE up
        up link set $IFACE promisc on
auto vmbr0
iface vmbr0 inet static
        address  192.168.0.200
        netmask  255.255.255.0
        gateway  192.168.0.1
        bridge_ports eth0
        bridge_stp off
        bridge_fd 0
#gateway

auto vmbr1
iface vmbr1 inet manual
        bridge_ports eth1
        bridge_stp off
        bridge_fd 0
        bridge_ageing 0
        up ip link set $IFACE up
        up ip link set $IFACE promisc on
#span traffic
