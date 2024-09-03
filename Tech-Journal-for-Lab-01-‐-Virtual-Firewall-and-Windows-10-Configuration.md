## Tech Journal for Lab 01 - Virtual Firewall and Windows 10 Configuration

### **Introduction**

This lab initiated the foundational setup of a small enterprise network within a virtualized environment using VMWare vSphere. The primary objectives were to configure a PfSense firewall to manage and route network traffic between isolated local networks and to establish a secure, internet-connected Windows 10 workstation. These configurations are critical as they form the core infrastructure for subsequent labs focusing on network security and management.
Detailed Configuration Process

**1. PfSense Firewall (fw01) Configuration**

The first task involved setting up the PfSense firewall, which serves as the gateway between the isolated student local area network (LAN) and the shared SYS255-WAN. The firewall was configured through the following steps:

    Interface Assignment:
        Initially, the network interfaces on the fw01 virtual machine were unconfigured, with default settings that did not align with the network architecture of the lab. The task was to reassign these interfaces appropriately—em0 to the WAN and em1 to the LAN. This was done by matching MAC addresses displayed in the VMWare vSphere interface with those recognized by PfSense, ensuring accurate network routing.

    IP Address Configuration:
        After assigning the interfaces, I configured static IP addresses for each. The WAN interface was assigned an IP from the predefined range given in the Network Assignments document. This IP address represents the external face of the network, providing a gateway for outbound traffic. The LAN interface, however, was configured with a standard IP (10.0.5.2) used by all students, ensuring a consistent internal network addressing scheme.

    Firewall Rules and Basic Security Setup:
        Though detailed firewall rules were not the focus of this lab, initial security configurations were made, including disabling unnecessary services and setting up DNS servers (8.8.8.8 and 1.1.1.1) for reliable name resolution.

**2. Windows 10 Workstation (wks01) Configuration**

The second part of the lab focused on preparing a Windows 10 virtual machine to operate within the newly configured network environment:

    Network Configuration:
        The workstation's network adapter was connected to the LAN segment of the fw01 firewall. This connection was verified by ensuring that the workstation could communicate with the firewall's LAN interface.

    System Personalization and Account Setup:
        The workstation was renamed to include my first name (wks01-[yourname]) to ensure uniqueness and easy identification within the network. A new local administrator account was also created, providing elevated privileges necessary for future administrative tasks and ensuring security by moving away from the default user account.

    Connectivity and Final Validation:
        After configuring the firewall and workstation, the final step was to validate connectivity. This involved testing the ability of the Windows 10 machine to access external websites, confirming that the firewall was correctly routing traffic between the LAN and the WAN. Additionally, security settings were checked to ensure that communication was occurring over HTTPS, with no unnecessary services running that could compromise the system.

### **Conclusion**

This lab was a critical first step in building a secure, functional network environment. The successful configuration of the PfSense firewall and Windows 10 workstation provides a solid foundation for future labs, where more advanced networking and security concepts will be explored. The lab emphasized the importance of meticulous configuration and validation to ensure network integrity and reliability.

