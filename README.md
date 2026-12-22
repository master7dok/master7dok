# Mykhailo Babiuk

**Network Infrastructure Engineer** · Kraków, Poland · [LinkedIn](https://www.linkedin.com/in/mykhailo-babiuk/)

I've worked on Valeo's network engineering team since June 2023. I support enterprise LAN and Wi-Fi networks across **48 sites in 10 European countries** and build Python tools for network inventory and troubleshooting.

## From an access point to a switch port

I built an interactive map so engineers can trace an access point to its switch port, check link speed and status, and see whether an uplink has a backup.

The map combines inventory from **Cisco Catalyst Center** and **Aruba Central** REST APIs with CDP and LLDP data collected over SSH. I used Python, Netmiko and Paramiko to collect data in parallel, cutting topology refresh time **from hours to minutes**. The D3.js view also exports PDF and SVG diagrams for site documentation.

## Hands-on network engineering labs

I'm building a [network engineering learning platform](https://github.com/master7dok/Senior-Network-Engineer-Training-Project) — a personal learning project for practicing network troubleshooting and automation in a lab environment, separate from my work at Valeo. It is available in English, Polish and Ukrainian. The five labs below run offline with Python 3.11 or later. Each includes sample data, a script and tests.

| Engineering question | Explore the lab |
| --- | --- |
| Do two uplinks actually lead to different switches? | [CDP/LLDP topology and redundancy](https://github.com/master7dok/Senior-Network-Engineer-Training-Project/tree/main/labs/catc-topology-graph-builder) |
| Did the Wi-Fi connection fail during authentication, key exchange or DHCP? | [802.1X and RADIUS session timeline](https://github.com/master7dok/Senior-Network-Engineer-Training-Project/tree/main/labs/wifi-radius-session-correlator) |
| Why does a client keep switching between the same two access points? | [Wi-Fi roaming analysis](https://github.com/master7dok/Senior-Network-Engineer-Training-Project/tree/main/labs/wifi-client-roaming-analyzer) |
| How can we count physical switches consistently across Cisco and Aruba stacks? | [Inventory normalization](https://github.com/master7dok/Senior-Network-Engineer-Training-Project/tree/main/labs/catc-aruba-central-normalizer) |
| What could block a Catalyst upgrade before the maintenance window starts? | [Cisco IOS XE upgrade checks](https://github.com/master7dok/Senior-Network-Engineer-Training-Project/tree/main/labs/cisco-iosxe-upgrade-readiness) |

## Network operations at Valeo

- **Wireless.** I manage 2,000+ Cisco and HPE Aruba access points serving 6,000+ active devices daily. I use Wi-Fi surveys to investigate interference and coverage gaps in factories, warehouses and R&D offices.
- **Access control.** I configure and troubleshoot Cisco ISE policies for 802.1X and MAC Authentication Bypass (MAB) across corporate IT and industrial OT networks.
- **Switching and upgrades.** I coordinated a Cisco IOS upgrade across all 48 sites with five service partners and local IT teams, from scheduling maintenance windows to checking connectivity after each change.

I'm open to opportunities in **network infrastructure and automation**. [Get in touch on LinkedIn](https://www.linkedin.com/in/mykhailo-babiuk/).
