## Department VLAN Network.

## Step by step explanations with screenshots.
Here is the exact step-by-step process i followed in my Department VLAN network project in Packet Tracer, matched precisely to each screenshot provided.

## Step 01.
## Adding the Devices:

Open Packet Tracer and go to the device selection panel at the bottom.

From End Devices → PC, i dragged PC0, PC1, and PC2 onto the workspace.
From Switches → 2960 i added one switch.

Purpose: This created the basic physical topology for a small department network (1 switch + 3 PCs). No cables or configuration yet.
![](./img/01.Add_devices_One_switch_and_three_Pcs_PC0_PC1_PC2.png)


## Step 02.
## Connecting the Devices:
I selected the Connections tool (lightning bolt icon).

Then, connected PC0 → Switch FastEthernet0/1
PC1 → Switch FastEthernet0/2
PC2 → Switch FastEthernet0/3
(using straight-through cables – Packet Tracer auto-selects the correct cable type).

After connecting, waited a few seconds until all link lights turned green.
What happened: The physical Layer 1 and Layer 2 links came up. Green lights confirm that the cables are correct and the ports are operationally up. This is required before any VLAN or IP configuration.

![](./img/02.Connect_the_devices_wait_for_few_seconds_until_the_light_turns_green.png)


## Step 03.
## Creating VLANs on the Switch:
I clicked on the switch → CLI tab
I entered these exact commands (standard for department VLANs):
textSwitch> enable
Switch# configure terminal
Switch(config)# vlan 10
Switch(config-vlan)# name Sales
Switch(config-vlan)# exit
Switch(config)# vlan 20
Switch(config-vlan)# name HR
Switch(config-vlan)# exit
Switch(config)# vlan 30
Switch(config-vlan)# name Finance
Switch(config-vlan)# end
Purpose:

 I created three separate VLANs (10 = Sales, 20 = HR, 30 = Finance). 
 
 This logically divides the single physical switch into three isolated broadcast domains (one for each department). By default everything is in VLAN 1; Move the departments out of the default VLAN.

 ![](./img/03.Create_VLANS_on_the_switch.png)

 ## Step 04.
 ## Assigning Switch Ports to VLANs:

Still in the switch CLI (or Config tab → Interfaces), configure each access port:
textSwitch# configure terminal
Switch(config)# interface FastEthernet0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# exit

Switch(config)# interface FastEthernet0/2
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# exit

Switch(config)# interface FastEthernet0/3
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 30
Switch(config-if)# end
Result:

PC0 is now permanently in VLAN 10 (Sales)
PC1 is now permanently in VLAN 20 (HR)
PC2 is now permanently in VLAN 30 (Finance)

Ports are in access mode, so they can only belong to one VLAN. This is the core of VLAN segmentation.

![](./img/04.Assign_switch_ports_to_VLANS.png)

## Step 05.
## Configuring IP Addresses on the PCs:
I configured static IPs so each PC is in the correct subnet for its VLAN (different subnets = different departments).

## Step 05a.
## PC0 (VLAN 10 – Sales)

Desktop → IP Configuration

IP Address: 192.168.10.10
Subnet Mask: 255.255.255.0
Default Gateway: left blank (no router in this topology)

![](./img/05a.Configure_ip_address_for_PC0.png)


## Step 05b.
## PC1 (VLAN 20 – HR)

IP Address: 192.168.20.10
Subnet Mask: 255.255.255.0

![](./img/05b.Configure_ip_address_for_PC1.png)


## Step 05c.
## PC2 (VLAN 30 – Finance):

IP Address: 192.168.30.10
Subnet Mask: 255.255.255.0

Why different subnets? Devices in different VLANs must be in different IP subnets. This ensures proper Layer 3 addressing matches the Layer 2 VLAN separation.

![](./img/05c..Configure_ip_address_for_PC2.png)


## Step 06.
## Testing the Network:
I opened the Command Prompt on each PC (Desktop → Command Prompt) and ran ping tests:

From PC0 (192.168.10.10):
ping 192.168.10.10 → success (own IP)
ping 192.168.20.10 (PC1) → fails (different VLAN)
ping 192.168.30.10 (PC2) → fails
From PC1 (VLAN 20): ping to PC0 and PC2 → fails
From PC2 (VLAN 30): ping to PC0 and PC1 → fails

![](./img/06.Test_network.png)

VLANs are working perfectly!
Devices in different VLANs cannot communicate — even though they're physically connected to the same switch. This is the whole point of VLANs in companies.
![](./img/06b..png)

## What this proves:

PCs in different VLANs cannot communicate → VLAN isolation is working (broadcast domains are separate).
If you had two PCs in the same VLAN, they would ping successfully.
No inter-VLAN routing (no router), so this is pure Layer 2 VLAN behavior.

## Project Summary:

I successfully built a Department VLAN network showing:

Physical topology (1 switch + 3 PCs)
VLAN creation and port assignment.
IP addressing per department
Complete isolation between departments (pings fail across VLANs)

This is exactly the standard “VLAN Segmentation” lab used in CCNA/NetAcad courses.
