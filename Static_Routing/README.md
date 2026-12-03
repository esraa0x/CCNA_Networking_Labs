# Lab 01: Configure Static Routing

## 📌 Overview
In this lab, I configured static routing between multiple networks using Cisco routers in Packet Tracer.

![Topology](Screenshots/Topology.png)

## 🎯 Objectives
- Configure IP addresses on router interfaces.
- -Configure IP addresses and Gateway of PCS
- Configure static routes.
- Verify connectivity between different networks.

## 🛠️ Tools
- Cisco Packet Tracer

## ⚙️ Configuration
### Assigned IP addresses to router interfaces.

#### Configuration of Interfaces R1
  ![Configuration of Interfaces_R1 ](Screenshots/configure_R1_Interfaces.png)
#### Configuration of Interfaces R2 
![Configuration of Interfaces_R1 ](Screenshots/configure_R2_Interfaces.png)
#### Configuration of Interfaces R3
  ![Configuration of Interfaces_R1 ](Screenshots/configure_R3_Interfaces.png)

### Assigned IP addresses and Gateway to PCS
#### Configuration of PC1
  ![Configuration of PC1 IP ](Screenshots/configure_PC1_IP.png)
  ![Configuration of PC1 Gateway ](Screenshots/configure_PC1_Gateaway.png)
#### Configuration of PC2
  ![Configuration of PC2 IP ](Screenshots/configure_PC2_IP.png)
  ![Configuration of PC2 Gateway ](Screenshots/configure_PC2_Gateaway.png.png)
### Configured static routes using the `ip route` command. 
* Verified routing table using `show ip route`. *

#### Configuration of Static Routing R1
  ![Configuration of Interfaces_R1 ](Screenshots/configure_R1_Static_Routing.png)
#### Configuration of Static Routing R2 
![Configuration of Interfaces_R1 ](Screenshots/configure_R2_Static_Routing.png)
#### Configuration of Static Routing R3
  ![Configuration of Interfaces_R1 ](Screenshots/configure_R3_Static_Routing.png)

## 🧪 Verification
### Used `ping` to test connectivity.
  ![Configuration of Interfaces_R1 ](Screenshots/PING.png)

## 📁 Lab File
[Lab_File](Static_Routing_lab.pkt)

## 📚 What I Learned
- How static routing works.
- How routers forward packets between different networks.
- How to verify and troubleshoot static routes.

