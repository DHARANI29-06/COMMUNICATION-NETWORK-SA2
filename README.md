# COMMUNICATION NETWORK-SA2
# Experiment: IPv4 Subnetting Using Cisco Packet Tracer
# Aim
To implement IPv4 subnetting using Cisco Packet Tracer and verify communication between different subnets using Router-on-a-Stick.
# Objective
-To divide a Class C network into smaller subnets. 
-To configure VLANs on a switch. 
-To configure Router-on-a-Stick for inter-VLAN routing. 
-To test communication between hosts in different subnets. 
# Requirements
Hardware
-1 Router (Cisco 1841) 
-1 Switch (Cisco 2960) 
-4 PCs 
Software
-Cisco Packet Tracer 
# Theory
IPv4 Subnetting is the process of dividing a large network into smaller logical networks called subnets. Subnetting improves network performance, security, and efficient utilization of IP addresses.
In this experiment, the network 192.168.1.0/24 is divided into 4 equal subnets using a /26 subnet mask (255.255.255.192).
Subnet Calculation
Network Address: 192.168.1.0/24
Borrowed Bits = 2
New Prefix = /26
Subnet Mask = 255.255.255.192
Number of Subnets = 2² = 4
Hosts per Subnet = 2⁶ - 2 = 62

# Subnet Table
VLAN	Network ID	Usable Host Range	Broadcast Address	Gateway
VLAN 1	192.168.1.0/26	192.168.1.1 - 192.168.1.62	192.168.1.63	192.168.1.1
VLAN 2	192.168.1.64/26	192.168.1.65 - 192.168.1.126	192.168.1.127	192.168.1.65
VLAN 3	192.168.1.128/26	192.168.1.129 - 192.168.1.190	192.168.1.191	192.168.1.129
VLAN 4	192.168.1.192/26	192.168.1.193 - 192.168.1.254	192.168.1.255	192.168.1.193
# DIAGRAM 
<img width="811" height="398" alt="image" src="https://github.com/user-attachments/assets/9c4a4c19-66d9-4d18-a510-1fee2a2050a8" />

# Procedure

Step 1
Open Cisco Packet Tracer.
Step 2
Place the following devices:
One Cisco 1841 Router 
One Cisco 2960 Switch 
Four PCs 
Step 3
Connect devices using Copper Straight Through cables.
Step 4
Create VLANs on the switch.
enable
configure terminal
```
vlan 1
exit
vlan 2
exit
vlan 3
exit
vlan 4
exit
```
Step 5
Assign switch ports to VLANs.
```
interface fa0/2
switchport mode access
switchport access vlan 1
interface fa0/3
switchport mode access
switchport access vlan 2
interface fa0/4
switchport mode access
switchport access vlan 3
interface fa0/5
switchport mode access
switchport access vlan 4
```
Step 6
Configure trunk port.
```
interface fa0/1
switchport mode trunk
Step 7
Configure Router-on-a-Stick.
enable
configure terminal
interface fa0/0
no shutdown
VLAN 1
interface fa0/0.1
encapsulation dot1Q 1
ip address 192.168.1.1 255.255.255.192
VLAN 2
interface fa0/0.2
encapsulation dot1Q 2
ip address 192.168.1.65 255.255.255.192
VLAN 3
interface fa0/0.3
encapsulation dot1Q 3
ip address 192.168.1.129 255.255.255.192
VLAN 4
interface fa0/0.4
encapsulation dot1Q 4
ip address 192.168.1.193 255.255.255.192
```
PC Configuration
PC1
IP Address : 192.168.1.10
Subnet Mask : 255.255.255.192
Default Gateway : 192.168.1.1
PC2
IP Address : 192.168.1.70
Subnet Mask : 255.255.255.192
Default Gateway : 192.168.1.65
PC3
IP Address : 192.168.1.130
Subnet Mask : 255.255.255.192
Default Gateway : 192.168.1.129
PC4
IP Address : 192.168.1.200
Subnet Mask : 255.255.255.192
Default Gateway : 192.168.1.193
Verification
Use the following commands:
```
ping 192.168.1.1
ping 192.168.1.70
ping 192.168.1.130
ping 192.168.1.200
Successful replies indicate proper connectivity.
```

# Output:
<img width="898" height="435" alt="Screenshot 2026-06-03 105409" src="https://github.com/user-attachments/assets/a2d3917c-58e8-48e9-81ed-c6344e24fefd" />
<img width="831" height="441" alt="Screenshot 2026-06-03 105440" src="https://github.com/user-attachments/assets/92d14c0d-8479-4ff3-ba85-bbb964cb1fad" />
<img width="910" height="422" alt="Screenshot 2026-06-03 105545" src="https://github.com/user-attachments/assets/8ebc0c4c-d932-484b-b429-77d18d6d0919" />
<img width="906" height="450" alt="Screenshot 2026-06-03 105627" src="https://github.com/user-attachments/assets/fdbb3345-8577-4840-b7bc-5a4d3b5707d0" />
<img width="936" height="900" alt="Screenshot 2026-06-03 105757" src="https://github.com/user-attachments/assets/20f4eb71-dd1d-4342-8f7c-088b347c4adb" />
<img width="901" height="828" alt="Screenshot 2026-06-03 105810" src="https://github.com/user-attachments/assets/f708257c-2bbb-49df-b265-09e436de093a" />

# Result
Thus, IPv4 subnetting was successfully implemented using Cisco Packet Tracer. VLANs were created, Router-on-a-Stick configuration was performed, and successful communication between different subnets was verified using ping commands.
# MCQ Questions with Answers
1. What is subnetting?
A) Combining networks
B) Dividing a network into smaller networks ✅
C) Deleting a network
D) Connecting routers
2. Which protocol is used in IPv4?
A) 32-bit addressing ✅
B) 64-bit addressing
C) 128-bit addressing
D) 16-bit addressing
3. What is the subnet mask for /26?
A) 255.255.255.0
B) 255.255.255.128
C) 255.255.255.192 ✅
D) 255.255.255.224
4. How many subnets are created when 2 bits are borrowed?
A) 2
B) 4 ✅
C) 8
D) 16
5. How many usable hosts are available in a /26 subnet?
A) 30
B) 62 ✅
C) 126
D) 254
6. What is VLAN?
A) Virtual Local Area Network ✅
B) Virtual Line Access Network
C) Virtual LAN Address Node
D) Variable LAN
7. Which device performs inter-VLAN routing?
A) Hub
B) Switch
C) Router ✅
D) Repeater
8. What is Router-on-a-Stick?
A) Multiple routers
B) One router interface with subinterfaces ✅
C) Multiple switches
D) Single PC
9. Which command creates a VLAN?
vlan <vlan-id>
10. Which command is used to test connectivity?
A) telnet
B) ping ✅
C) ftp
D) arp
