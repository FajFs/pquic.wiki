# Introduction
This page will explain the setup for a physical setup and also provide an identical mininet topology found in``` scripts/mininet ```.

## Configure Physical Setup for PQUIC
The configuration will be done on the following setup:

[https://imgur.com/kP4WOmP](pquic1)

After configuration the setup will look like this:

![pquic2](https://imgur.com/uGR4oYc)

To configure each node you must run the corresponding setup file found in ``` scripts/setup ```. These scripts will set up everything needed to run PQUIC in VPN mode e.i. configure network namespace, interfaces, routing, and forwarding. OBS! Modify the name of the interfaces in the scripts to match the name of your interfaces.
```bash
#EX from root dir in the client node
$ sudo ./scripts/setup/setup_pQUIC_Netns_Client.sh
```

The reason why all network configurations of PQUIC is in a separate network namespace is due to what we call [SSH problem](/Problems).  
    
## Starting PQUIC in VPN mode with unreliable multipath

To setup the PQUIC tunnel 
```bash
#PROXY node go to pquic/pquic and run the following
$ sudo ip netns exec pquicns ./picoquicvpn -P plugins/datagram/datagram.plugin -P plugins/multipath/multipath_rr.plugin -p 4443 

#CLIENT node go to pquic/pquic and run the following
$ sudo ip netns exec pquicns ./picoquicvpn -P plugins/datagram/datagram.plugin -P plugins/multipath/multipath_rr.plugin 10.0.3.1 4443
```
This sets up a tunnel between TUN0 and TUN1 that can map any type of connections through PQUIC since PQUIC in VPN mode captures raw IP packets.

To configure the network characteristics run the script ```  scripts/setup/tcConfigCLIENT.sh ``` on the client node.