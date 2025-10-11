In this lab, we have two server: Server3 (00:50:79:66:68:02) and server 45 (00:50:79:66:68:03) that are on the same broadcast domain vlan 60.

Server3 (00:50:79:66:68:02) are conencted directly on LEAF103.

Server 45 (00:50:79:66:68:03) are connected to access switch that have an LACP and MLAG configuration with LEAF104 and LEAF105.

Broadcast domain vlan 60 are mapped to L2vni VNI600.

As you can see on the screenshot mac address of Server3 (00:50:79:66:68:02) and server45 (00:50:79:66:68:03) are replicated respectively on MLAG LEAF104/105 and LEAF103.

Please note that vxlan-anycast-ip 45.45.45.45 are enabled that permit MLAG switch to be seen on VxLAN Fabric as a single LEAF.
