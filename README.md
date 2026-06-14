\# Azure-to-OnPrem-S2S-VPN: Enterprise Hybrid Cloud Infrastructure

<p align="center">
  <img src="images/0-network-topology-used-in-exercise.png" alt="Topology" width="800">
</p>



A production-grade implementation of a secure, cross-premises hybrid cloud infrastructure utilizing a \*\*Site-to-Site (S2S) IPsec/IKEv2 VPN Tunnel\*\*. This architecture seamlessly bridges an isolated Microsoft Azure Virtual Network (`Azure-VNet-1`) with a simulated on-premises corporate enterprise network (`HQ-Network`), ensuring encrypted, line-of-sight data plane communication over the public internet.



This repository serves as a technical blueprint demonstrating advanced hybrid networking capabilities, routing infrastructure management, policy-based traffic governance, and cryptographic handshake mechanisms essential for modern Cloud and Network Engineers.



\---



\## 🛠️ Architectural Overview



The architecture simulates a resilient enterprise environment where cloud native workloads securely access on-premises legacy data systems. High-availability stateful tunnels are anchored by Virtual Network Gateways (VNG) executing mutual cryptographic negotiations via dedicated infrastructure edge subnets.



+------------------------------------------+               +------------------------------------------+

|            AZURE CLOUD VNET              |               |          ON-PREMISES HQ NETWORK          |

|                                          |               |                                          |

|  Address Space: 10.0.0.0/16              |               |  Address Space: 172.16.0.0/16            |

|                                          |               |                                          |

|  +------------------------------------+  |               |  +------------------------------------+  |

|  | Subnet-1 (Internal Data Plane)     |  |               |  | Subnet-1 (Internal Data Plane)     |  |

|  | VM Address: 10.0.0.4               |  |               |  | VM Address: 192.168.0.4            |  |

|  +------------------------------------+  |               |  +------------------------------------+  |

|                    ^                     |               |                    ^                     |

|                    | Local Routing       |               |                    | Local Routing       |

|                    v                     |               |                    v                     |

|  +------------------------------------+  |               |  +------------------------------------+  |

|  | GatewaySubnet (10.0.255.0/27)      |  |               |  | GatewaySubnet (172.16.255.0/27)    |  |

|  | \[VNG-Azure-VNet-1]                 |  |               |  | \[VNG-HQ-Network]                   |  |

|  | PIP: 20.83.88.173                  |  |               |  | PIP: 20.252.76.182                 |  |

|  +------------------------------------+  |               |  +------------------------------------+  |

+--------------------|---------------------+               +--------------------|---------------------+

|                                                          |

|                 ==============                           |

+================>||   WAN    ||<==========================+

|| INTERNET ||

==============

|

Secure IPsec/IKEv2 Tunnel

\[Pre-Shared Key (PSK)]



\### Key Infrastructure Components

\* \*\*Azure-VNet-1:\*\* Cloud landing zone provisioned with an enterprise supernet block of `10.0.0.0/16`.

\* \*\*HQ-Network:\*\* Isolated routing space acting as the corporate on-premises footprint, mapped to `172.16.0.0/16`.

\* \*\*GatewaySubnets (`/27` Blocks):\*\* Critically isolated, non-delegated subnets reserved strictly for hosting high-throughput dynamic routing engines and processing infrastructure-level peering paths.



\---



\## 📋 Comprehensive Network Topology \& IP Allocations



| Location / Object | Resource Name | Purpose | Subnet Allocation | Assigned IP / Public IP |

| :--- | :--- | :--- | :--- | :--- |

| \*\*Azure Core\*\* | `Azure-VNet-1` | Cloud Landing Supernet | `10.0.0.0/16` | N/A |

| \*\*Azure Gate\*\* | `GatewaySubnet` | Gateway Engine Host | `10.0.255.0/27` | Dynamic Router Mesh |

| \*\*Azure Endpoint\*\*| `Azure-VM` | Core Cloud Workload Instance | `10.0.0.0/24` | `10.0.0.4` |

| \*\*Azure Edge\*\* | `VNG-Azure-VNet-1` | Route Aggregating VNG (VpnGw1)| N/A | Public IP: `20.83.88.173` |

| \*\*Azure Pointer\*\* | `HQ-LNGW` | Logical Remote Pointer to HQ | On-Prem Scope | Target: `20.252.76.182` (Routes: `192.168.0.0/16`) |

| \*\*HQ Core\*\* | `HQ-Network` | On-Premises Simulation Space | `172.16.0.0/16` | N/A |

| \*\*HQ Gate\*\* | `GatewaySubnet` | On-Premises Gateway Host | `172.16.255.0/27` | Dynamic Router Mesh |

| \*\*HQ Endpoint\*\* | `HQ-VM` | On-Premises Workload Instance | `192.168.0.0/24` | `192.168.0.4` |

| \*\*HQ Edge\*\* | `VNG-HQ-Network` | Route Aggregating VNG (VpnGw1)| N/A | Public IP: `20.252.76.182` |

| \*\*HQ Pointer\*\* | `Azure-LNGW` | Logical Remote Pointer to Cloud | Cloud Scope | Target: `20.83.88.173` (Routes: `10.0.0.0/16`) |



\---



\## ⚙️ Engineering \& Implementation Lifecycle



\### Deployment Progress

<p align="center">

&#x20; <img src="images/1.jpeg" width="45%" />

&#x20; <img src="images/2.jpeg" width="45%" />

</p>



\### Phase 1: Base Virtual Network Design

1\. Provisioned `Azure-VNet-1` within target region scopes (`West US 2`) defining custom address segments (`10.0.0.0/16`).

2\. Configured a strict infrastructure-native `GatewaySubnet` bound explicitly to prefix block `10.0.0.255/27` to optimize internal system peering constraints.

3\. Designed the opposing environment `HQ-Network` anchored at address space `172.16.0.0/16` along with its respective edge `GatewaySubnet` (`172.16.255.0/27`) to eliminate cross-premises network overlapping.



\### Phase 2: Gateway Infrastructure Deployment

1\. Provisioned two Route-Based, Standard SKU \*\*Virtual Network Gateways\*\* (`Azure-VNetGW` and `HQ-VNetGW`) to handle policy-driven dynamic path selections.

2\. Allocated decoupled Standard SKU \*\*Public IP Addresses\*\* (`Azure-pip` and `HQ-pip`) to act as highly available deterministic entry endpoints.

3\. \*Note:\* Allowed roughly 25-30 minutes for backend compute scaling and active cluster synchronization across availability sectors.



\### Phase 3: Logical Boundary Mapping (Local Network Gateways)

1\. Instantiated `Azure-LNGW` within the cloud resource plane to map the remote network boundaries. Configured it to point directly to the HQ public entry point (`20.252.76.182`) with an explicit routing scope definition of `192.168.0.0/16`.

2\. Created `HQ-LNGW` symmetrically on the opposite end, mapping it to the Azure public interface (`20.83.88.173`) while passing the cloud subnet framework (`10.0.0.0/16`).



\### Phase 4: S2S Tunnel \& Cross-Connection Setup

1\. Formed the outbound cross-connection sequence policy `Azure-To-HQ` linking `Azure-VNetGW` to `Azure-LNGW`.

2\. Initialized reciprocal link definitions by establishing the `HQ-To-Azure` ingress tunnel structure.

3\. Selected \*\*Site-to-Site (IPsec)\*\* as the connection type, passed an alphanumeric \*\*Pre-Shared Key (PSK)\*\* for hashing validations, and enforced explicit negotiation over the \*\*IKEv2\*\* protocol stack to ensure multi-channel scaling.



\---



\## 🛡️ Traffic Verification \& Lab Validation

\### Connectivity Test Results

Ping Validation

<p align="center">
  <img src="images/9.jpeg" alt="Ping Validation" width="800">
</p>

To validate the integrity of the cryptographic pathing, end-to-end routing validation was verified directly inside the isolated virtual machine command planes.



\### 1. Inbound Host Address Mapping (`ipconfig`)

Local network interface cards confirm strict data-plane isolation with zero public exposure at the host level:

\* \*\*HQ Internal Workload Profile:\*\* `IPv4 Address: 10.0.0.4` | `Default Gateway: 10.0.0.1`

\* \*\*Azure Internal Workload Profile:\*\* `IPv4 Address: 192.168.0.4` | `Default Gateway: 192.168.0.1`



\### 2. Bi-Directional Cryptographic Ping Assertions

ICMP echo responses confirm zero percentage framework frame drops over the WAN transit plane, validating that the underlying route-tables are successfully encapsulating traffic:



```cmd

C:\\Users\\akram> ping 192.168.0.4



Pinging 192.168.0.4 with 32 bytes of data:

Reply from 192.168.0.4: bytes=32 time=12ms TTL=128

Reply from 192.168.0.4: bytes=32 time=2ms TTL=128

Reply from 192.168.0.4: bytes=32 time=6ms TTL=128

Reply from 192.168.0.4: bytes=32 time=2ms TTL=128



Ping statistics for 192.168.0.4:

&#x20;   Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

Approximate round trip times in milli-seconds:

&#x20;   Minimum = 2ms, Maximum = 12ms, Average = 5ms





C:\\Users\\akram> ping 10.0.0.4



Pinging 10.0.0.4 with 32 bytes of data:

Reply from 10.0.0.4: bytes=32 time=70ms TTL=128

Reply from 10.0.0.4: bytes=32 time=22ms TTL=128

Reply from 10.0.0.4: bytes=32 time=16ms TTL=128

Reply from 10.0.0.4: bytes=32 time=3ms TTL=128



Ping statistics for 10.0.0.4:

&#x20;   Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

Approximate round trip times in milli-seconds:

&#x20;   Minimum = 3ms, Maximum = 70ms, Average = 27ms



🚀Key Takeaways \& Best Practices

Data Plane Confidentiality: All transit data-frames navigating between premises are fully encrypted using standard IPsec cryptography, protecting sensitive assets from clear-text eavesdropping.



Dynamic Route Management: Utilizing Local Network Gateway objects automatically populates internal effective routing metrics, avoiding management overhead associated with static host routes.



Architectural Compliance: Adheres to enterprise cloud networking architecture frameworks by using decoupled, rightsized /27 perimeter spaces for infrastructure gateway provisioning.





