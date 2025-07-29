# Software

The OpenCHAMI project contains a collection of software built to discover, manage, and provision nodes. This sections contains a brief introduction and user guide to quickly get you started with each tool or service.

- **[[Software#Magellan|Magellan]]** - Redfish-based tool for automatic node discovery and firmware management
- **[[Software#State Management Database (SMD)|State Management Database (SMD)]]** - Compute Node Inventory Daemon with support for ad-hoc group
- **[[Software#Boot Script Service|Boot Script Service|]]** - Automatic boot script generation for diskless/diskful HPC Compute Nodes
- **[[Software#Image Builder|Image Builder]]** - Tooling for creating SquashFS filesystems for remote booting HPC Nodes
- **[[Software#Cloud-Init Server|Cloud-Init Server]]** - Automatic generation of cloud-init payloads with optional machine identity and optional transport layer security through WireGuard
- **[[Software#CoreSMD|CoreSMD]]** - CoreDHCP plugin for autmatically updating the DHCP configuration based on information from the rest of OpenCHAMI

### Third Party Open Source

- **[Step-CA](https://smallstep.com/certificates/)** - ACME certificate authority designed to be run as a microservice
- **[Haproxy](https://www.haproxy.org/)** - Reverse proxy for allowing all microservices to be accessible through a single http(s) host
- **[Ory Hydra](https://github.com/ory/hydra)** - OIDC provider to use site identity for authorization within OpenCHAMI
- **[Postgresql](https://www.postgresql.org/)** - Database persistence for services that need it

## Magellan
We can use CLI tools like `magellan` for dynamic discovery using Redfish. 
Some of the features include:
- Scanning IPv4 addresses for Redfish devices
- Attempts to read inventory 
- Write to flat files
- Manages BMC secret credentials securely
The repository can be found [here](https://github.com/OpenCHAMI/magellan).
## State Management Database (SMD)
This is a fork from the original service inherited from CSM to manage inventory. Some features have been modified for SMD to work with OpenCHAMI, such as the inclusion of JWT verification for authorization and optionally enabling the internal discovery feature.  

The OpenCHAMI version of SMD can be found [here](https://github.com/OpenCHAMI/smd).
## Boot Script Service
Like SMD, this service is a fork inherited from CSM for managing boot scripts. 
## Image Builder
This is a simple 
## Cloud-Init Server

## CoreSMD