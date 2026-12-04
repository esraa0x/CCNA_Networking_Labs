
# Lab 02: Configure VLSM 

## 📌 Overview
This lab focuses on implementing variable length subnet masking (VLSM) to divide a network into multiple subnets based on different host requirements. It includes calculating subnet masks , assigning IP addresses and configuring the network to ensure  proper communication between devices

 ![Network Topology](Screenshots/Topology.png)

## 🎯 Objectives
- Calculating VLSM 
- Configure IP addresses on router interfaces.
- Configure static routes.
- Verify connectivity between different networks.

## 🛠️ Tools
- Cisco Packet Tracer

## 🧠 Calculating VLSM 

### 1. Identify Network Requirements

The given network is:

- Network Address: "192.168.5.0/24"
- LAN 1: 45 Hosts
- LAN 2: 64 Hosts
- LAN 3: 14 Hosts
- LAN 4: 9 Hosts

2. Sort Networks by Host Requirements

Sort the VLANs in descending order, starting with the network that requires the largest number of hosts.

| LAN | Required Hosts |
|------|----------------|
| LAN 2 | 64 |
| LAN 1 | 45 |
| LAN 3 | 14 |
| LAN 4 | 9 |

3. Calculate the Required Subnet Mask

Use the following formula to determine the required number of host bits:

"2^h - 2 >= Required Hosts"

Where "h" represents the number of host bits.

| LAN | Required Hosts | Host Bits | Prefix Length | Subnet Mask |
|------|----------------|-----------|---------------|-------------|
| LAN 2 | 64 | 7 | /25 | 255.255.255.128 |
| LAN 1 | 45 | 6 | /26 | 255.255.255.192 |
| LAN 3 | 14 | 4 | /28 | 255.255.255.240 |
| LAN 4 | 9 | 4 | /28 | 255.255.255.240 |

4. Allocate IP Addresses

Start allocating subnets from the original network address ("192.168.5.0"), beginning with the largest subnet.

Each new subnet starts at the next available network address after the previous subnet's broadcast address.

| LAN | Network Address | First Usable IP | Last Usable IP | Broadcast Address |
|------|-----------------|-----------------|----------------|-------------------|
| LAN 2 | 192.168.5.0/25 | 192.168.5.1 | 192.168.5.126 | 192.168.5.127 |
| LAN 1 | 192.168.5.128/26 | 192.168.5.129 | 192.168.5.190 | 192.168.5.191 |
| LAN 3 | 192.168.5.192/28 | 192.168.5.193 | 192.168.5.206 | 192.168.5.207 |
| LAN 4 | 192.168.5.208/28 | 192.168.5.209 | 192.168.5.222 | 192.168.5.223 |

5. Verify the Subnet Allocation

- Each LAN has enough usable IP addresses to meet its host requirements.
- No overlapping IP address ranges exist between subnets.
- All allocated subnets belong to the original network "192.168.5.0/24".


## ⚙️ Configuration
### Assigned IP addresses to router interfaces.
Selecting The interface using CLI ` interface + Interface `
Assign an IP address and subnet ` ip address + IP address + subnet `
Configure description for each interface `des + Description `
enable each interface `noshutdown`
#### R1 
![Configuration of R1 Interface_G0/0](Screenshots/configuration%20of%20R1%20interface%20g00.png)
![Configuration of R1 Interface_G0/1](Screenshots/configuration%20of%20R1%20interface%20g01.png)
![Configuration of R1 Interface_G0/0/0](Screenshots/configuration%20of%20R1%20interface%20g000.png)
#### R2 
![Configuration of R2 Interface G0/0](Screenshots/configuration%20of%20R2%20interface%20g00.png)
![Configuration of R2 Interface G0/1](Screenshots/configuration%20of%20R2%20interface%20g01.png)
![Configuration of R2 Interface G0/0/0](Screenshots/configuration%20of%20R2%20interface%20g000.png)
### Configured static routes using the `ip route + Ip address + Subnet Mask + Destination` command.
 #### R1 
![Routing_Table_of_R1](Screenshots/Routing%20Table%20of%20R2.png)
 #### R2
![Routing_Table_of_R2](Screenshots/Routing%20Table%20of%20R2.png)
### Assigned IP addresses and Gateway to PCS
#### PC1
![Configuration_Of_PC1](Screenshots/configuration%20of%20pc1.png)
#### PC2
![Configuration_Of_PC1](Screenshots/configuration%20of%20pc2.png)
#### PC3
![Configuration_Of_PC1](Screenshots/configuration%20of%20pc3.png)
#### PC4
![Configuration_Of_PC1](Screenshots/configuration%20of%20pc4.png)

## Verification
![Verification](Screenshots/Verfication%20using%20ping%20.png)
## 📁 Lab File
[Download Packet Tracer File](VLSM_Lab.pkt)
