.
# Core Notes: Virtualization, Cloud, and Containers
## 1. VM Types by Operating System (OS)
 * **Windows VMs:** Used for Windows-specific apps, compatibility testing, and Virtual Desktop Infrastructure (VDI).
 * **Linux VMs:** Used for open-source apps, server deployments, containers (Docker/Kubernetes), and network appliances (firewalls/VPNs). Common distros: Ubuntu, RHEL, Debian, CentOS, SUSE, Kali.
 * **macOS VMs:** Used by developers for Apple ecosystem testing (iOS, macOS, watchOS).
## 2. VM Types by Resource Allocation
 * **General-Purpose:** Balanced CPU/Memory. *Use case:* Web hosting, small databases, CMS.
 * **Compute-Optimized:** High CPU ratio. *Use case:* Batch processing, video rendering, gaming servers.
 * **Memory-Optimized:** High Memory ratio. *Use case:* In-memory/relational databases, big data analytics.
 * **Storage-Optimized:** High read/write storage throughput. *Use case:* NoSQL, data warehousing.
 * **GPU-Optimized:** Dedicated graphics hardware. *Use case:* Machine learning, 3D rendering.
 * **Burstable:** Baseline performance with the ability to spike higher for variable workloads.
## 3. Azure Cloud Pricing Models
 * **Pay-as-you-go:** Hourly billing based on consumption. No commitment. (Best for unpredictable workloads).
 * **Reserved Instances (RIs):** Up to 72% discount for a 1–3 year commitment. (Best for steady workloads).
 * **Spot Instances:** Deeply discounted spare capacity that can be terminated by the provider on short notice. (Best for fault-tolerant tasks).
 * **Hybrid Benefit:** Reuses on-premises Windows/SQL Server licenses to lower cloud costs.
 * **Dev/Test Pricing:** Discounted rates and free monthly credits for Visual Studio subscribers.
## 4. Virtual Machines vs. Containers

+---------------------------------------+     +---------------------------------------+
|          VIRTUAL MACHINES             |     |              CONTAINERS               |
+---------------------------------------+     +---------------------------------------+
| App A | App B | App C                 |     | App A | App B | App C                 |
| OS A  | OS B  | OS C  (Guest OS)      |     | Binaries / Libraries                  |
+---------------------------------------+     +---------------------------------------+
| Hypervisor (Hardware Virtualization)  |     | Container Engine (Docker/Podman)      |
+---------------------------------------+     +---------------------------------------+
| Host Operating System                 |     | Host Operating System                 |
+---------------------------------------+     +---------------------------------------+
| Physical Infrastructure (CPU/RAM/STG) |     | Physical Infrastructure (CPU/RAM/STG) |
+---------------------------------------+     +---------------------------------------+


 * **Virtual Machine (VM):** Virtualizes hardware using a **Hypervisor**. Each VM runs a complete, independent guest operating system.
   * *Tools:* VMware, VirtualBox, Hyper-V.
 * **Container:** Virtualizes the OS. Shares the host machine's operating system kernel, making it lightweight and portable.
   * *Tools:* Docker, Podman.
   * *Orchestration Tool:* Kubernetes (automates scaling and deployment).
## 5. Networking & Security Use Cases
 * **Network Simulation:** Building virtual subnets, routers, and switches to test configurations safely.
 * **Infrastructure Testing:** Testing software updates and patches in an isolated environment before production.
 * **Tool Isolation:** Running defensive tools like firewalls and Intrusion Detection Systems (IDS) safely in a sandbox.
 * **Honeypots:** Deploying intentionally vulnerable virtual targets to attract and analyze attacker behavior.
 * **Penetration Testing:** Running offensive tools (e.g., Kali Linux) inside a VM to prevent damage to the host system.
 * 