# DHCP Routing Using Cisco Layer 2 & Layer 3 Switches

![Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-blue)
![Networking](https://img.shields.io/badge/Category-Networking-green)
![Protocol](https://img.shields.io/badge/Protocol-DHCP-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

> **⚠️ Important Note**
> This project includes a DHCP configuration on a switch for learning purposes in **Cisco Packet Tracer**. In real-world networking, a standard **Cisco Catalyst 2960 Layer 2 Switch** cannot function as a DHCP server because it does not support DHCP pool configuration. DHCP services are typically provided by a **router**, **Layer 3 switch**, or **dedicated DHCP server**. The Layer 3 switch project accurately demonstrates DHCP server functionality without requiring a router.
---

# 📌 Project Overview

This project demonstrates **Dynamic Host Configuration Protocol (DHCP)** configuration using **Cisco Packet Tracer** without a router. Two separate network implementations were created:

- **Project 1:** DHCP configuration using a **Cisco Layer 2 Switch**
- **Project 2:** DHCP configuration using a **Cisco Layer 3 Switch**

Both projects connect **four PCs** to a switch, where IP addresses are assigned automatically through DHCP. The network uses the **default VLAN 1**, and **excluded IP addresses** are configured to reserve static IP addresses for devices such as printers, routers, or servers.

This project highlights how DHCP can simplify network management by automatically assigning IP addresses to client devices while reducing manual configuration.

---

# 🎯 Project Objectives

- Configure DHCP using Cisco switches.
- Automatically assign IP addresses to connected PCs.
- Demonstrate DHCP functionality on both Layer 2 and Layer 3 switches.
- Reserve specific IP addresses using excluded addresses.
- Enable communication between devices within the same VLAN.

---

# 🖥️ Network Topology

## Project 1 – Layer 2 Switch

```text
          Layer 2 Switch
        ┌────┬────┬────┬────┐
       PC1  PC2  PC3  PC4
```

## Project 2 – Layer 3 Switch

```text
          Layer 3 Switch
        ┌────┬────┬────┬────┐
       PC1  PC2  PC3  PC4
```

Both projects use:

- 1 Cisco Switch
- 4 PCs
- Default VLAN 1
- DHCP for automatic IP assignment

---

# ⚙️ Technologies Used

- Cisco Packet Tracer
- Cisco Layer 2 Switch
- Cisco Layer 3 Switch
- DHCP (Dynamic Host Configuration Protocol)
- IPv4 Addressing
- VLAN 1
- Cisco IOS CLI

---

# 📖 Project Description

This project demonstrates DHCP configuration without using a dedicated router.

Two separate network topologies were created:

### Layer 2 Switch Project

A Layer 2 switch is configured to provide DHCP services to four connected PCs. All devices belong to the default VLAN 1 and automatically receive IP addresses from the configured DHCP pool.

### Layer 3 Switch Project

A Layer 3 switch is configured with DHCP services, allowing connected PCs to automatically receive IP addresses without requiring an external router.

In both projects:

- PCs obtain IP addresses automatically.
- No manual IP configuration is required.
- Excluded addresses are reserved for static devices such as printers or routers.
- Devices communicate within the same local network.

---

# ✨ Key Features

- Automatic IP address assignment
- DHCP configuration using Cisco switches
- Layer 2 and Layer 3 implementation
- Default VLAN 1 configuration
- Excluded IP address configuration
- Reduced manual network configuration
- Efficient IP address management

---

# 🎯 Purpose of the Project

The purpose of this project is to demonstrate how DHCP can automatically assign IP addresses to client devices using Cisco switches.

This approach simplifies network administration by eliminating manual IP configuration, reducing configuration errors, preventing IP address conflicts, and making it easier to connect new devices to the network.

---

# 👥 Target Users

This project is suitable for:

- Networking Students
- CCNA Beginners
- Cisco Packet Tracer Learners
- Network Support Engineers
- System Administrators
- Anyone learning DHCP configuration

---

# 🔄 DHCP Workflow

1. A PC is connected to the switch.
2. The PC sends a DHCP Discover message.
3. The switch receives the request.
4. The DHCP service selects an available IP address.
5. The switch sends a DHCP Offer.
6. The PC requests the offered IP address.
7. The switch sends a DHCP Acknowledgment.
8. The PC receives its IP configuration automatically.

---

# 🧪 Testing

The following tests were performed:

- Configured all PCs to obtain IP addresses automatically.
- Verified that each PC received an IP address from the DHCP pool.
- Confirmed that excluded IP addresses were not assigned.
- Tested communication between PCs using the `ping` command.
- Verified successful connectivity within VLAN 1.

---

# 📈 Project Outcome

- Successfully configured DHCP on both Layer 2 and Layer 3 switch projects.
- Four PCs automatically received IP addresses.
- Excluded addresses were reserved for static devices.
- Verified successful communication between connected PCs.
- Demonstrated dynamic IP assignment without manual configuration.

---

# 📚 Learning Outcomes

After completing this project, you will understand:

- DHCP Fundamentals
- DHCP Pool Configuration
- Excluded IP Address Configuration
- VLAN 1 Configuration
- Dynamic IP Address Allocation
- Cisco IOS CLI Commands
- Basic Network Troubleshooting
- Layer 2 and Layer 3 Switching Concepts

---

# 🛠️ Software Used

- Cisco Packet Tracer 8.x
- Cisco IOS CLI

---

# 👨‍💻 Author

**Ashfaq Sheriff**

- GitHub: https://github.com/ashfaqsheriffibrahim-ops
