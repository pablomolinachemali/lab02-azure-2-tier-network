# Lab 02 · Building a Secure 2-Tier Web Application in Azure

**Azure Virtual Network - Subnets - Linux Virtual Machines - Network Security Groups**

### Watch me build this lab!
🎬 [Watch the video walkthrough on Loom](https://www.loom.com/share/1f158e01ee7149438cac5809e58c48a1)

I built the Azure network for a two-tier web application using two Ubuntu virtual machines. I placed the web VM on a subnet with a public entry point and the database VM on a separate subnet with only a private IP. I used the web VM as the place to test connectivity to the back end.

The project focuses on **network segmentation and access control**. The database tier is represented by a Linux VM. HTTP and SSH are network rules in this design. The connectivity exercise uses SSH and ping.

## Architecture

```mermaid
flowchart TD
    client["Workstation on the internet"]
    subgraph vnet["vnet-lab02 · 10.0.0.0/16"]
        subgraph front["Web subnet · 10.0.1.0/24"]
            web["vm-web-01 · Standard public IP + private IP"]
        end
        subgraph back["Database subnet · 10.0.2.0/24"]
            db["vm-db-01 · private IP only"]
        end
    end
    client -->|"SSH 22 to web public IP"| web
    web -->|"Ping to DB private IP"| db
```

The arrows trace the lab’s connectivity test. The web tier also has an inbound HTTP rule on TCP 80. A browser test would additionally require a running HTTP service.

## Deployment settings

| Resource | Lab configuration |
|---|---|
| Resource group | `rg-lab02-[yourname]` |
| Virtual network | `vnet-lab02` · `10.0.0.0/16` |
| Web subnet | `snet-web` · `10.0.1.0/24` |
| Database subnet | `snet-db` · `10.0.2.0/24` |
| Web VM | `vm-web-01` · public and private IPv4 addresses |
| Database VM | `vm-db-01` · private IPv4 address only |
| Region, image and size specified in the lab | East US · Ubuntu Server 20.04 LTS · `Standard_B1s` |
| SSH credentials | Username `azureuser` · key pair `key-lab02` |

For a new deployment, use a supported Ubuntu image such as 24.04 LTS. Check size availability and quota for both VMs in your selected region. Keep both tiers in the same VNet if you substitute a region.

## How to reproduce the lab

You need an Azure subscription with permission to create VMs and network resources, plus a terminal with OpenSSH.

1. **Create the network.** In the Azure portal, open **Virtual networks → Create**. Create the resource group and VNet using the settings above. Under **IP addresses**, replace the proposed default subnet with `snet-web`, add `snet-db`, and deploy.
2. **Deploy the web VM.** Open **Virtual machines → Create**. Select the lab group, region, image and size. Set the username to `azureuser`, generate `key-lab02`, and select `snet-web`. Create a Standard public IPv4 address. Configure the web VM’s network security group (NSG) to allow inbound TCP 80 and TCP 22. For a new deployment, restrict SSH to your workstation’s public IPv4 address with a `/32` prefix. Download the PEM private key and keep it outside the repository.
3. **Deploy the database VM.** Use the same group, region and VNet. Select **Use existing key stored in Azure → key-lab02**, choose `snet-db`, and set **Public IP → None**. The original exercise selected inbound SSH on this VM. For a new deployment, leave public inbound ports set to **None** and define any private SSH exception explicitly.
4. **Check private connectivity.** In the Azure portal, record the public IP of `vm-web-01` and the actual private IP of `vm-db-01`. Run the two terminal commands below before applying additional restrictions.
5. **Configure the database NSG.** On `vm-db-01`, open **Networking**, follow the link to its NSG, and select **Inbound security rules → Add**. The original lab rule is documented below, followed by the changes needed to enforce host-only access.

### Connectivity check

On the **workstation**, replacing the key path and example web IP:

```bash
chmod 600 ~/Downloads/key-lab02.pem
ssh -i ~/Downloads/key-lab02.pem azureuser@203.0.113.10
```

Inside the **web VM**, replacing the example with the database VM’s assigned private IP:

```bash
ping -c 4 10.0.2.4
```

**Expected result:** echo replies from the database VM. A reply confirms private IP connectivity for ICMP. It does not establish that a database service is listening or that Azure denies traffic from another VM.

## Security finding · What the NSG actually permits

The lab’s `Allow-Web-Subnet` rule uses priority **100**, source **10.0.1.0/24**, source and destination ports **Any**, destination **Any**, protocol **Any**, and action **Allow**. Every VM in the web subnet matches that source. Other VNet sources can also match Azure’s default `AllowVnetInBound` rule at priority **65000**. Removing the database VM’s public IP eliminates its direct public endpoint, while restricting private traffic requires an explicit deny rule.

### Optional hardening and verification

To enforce the original *web VM only* objective, reserve the web VM’s current private IP as static on its NIC. Replace the broad database allow rule with the two inbound rules below. Remove any separate broad SSH allow created by the VM wizard. These are follow-up changes to the original lab.

| Priority | Rule | Source | Destination | Protocol / port | Action |
|---:|---|---|---|---|---|
| 100 | `Allow-Web-SSH` | Web VM private IP/32 | DB VM | TCP 22 | Allow |
| 200 | `Deny-Other-Inbound` | Any | DB VM | Any | Deny |

On an NSG dedicated to the DB NIC, select **Any** for destination and source port for both rules. The NIC association scopes the rules to that VM. Once applied, the original ping test should time out because the exception permits TCP 22.

Use **Network Watcher → IP flow verify** with the DB VM selected, direction **Inbound**, protocol **TCP**, local IP set to the DB private IP and remote port **50000**. Compare the decisions for these proposed connections:

| Remote source | Local port | Expected rule decision |
|---|---:|---|
| Web VM’s private IP | 22 | Allow · `Allow-Web-SSH` |
| Another private IP in `snet-web` | 22 | Deny · `Deny-Other-Inbound` |
| Web VM’s private IP | 5432 | Deny · `Deny-Other-Inbound` |

## Troubleshooting and cleanup

- **SSH to the web VM times out.** Confirm the VM is running, verify its current public IP, and compare the TCP 22 rule’s source with your workstation’s current public IPv4 address.
- **Ping fails before hardening.** Confirm both VMs are running in the intended subnets of `vnet-lab02`. Check the destination private IP and whether the effective NSG rules or guest firewall block ICMP.
- **An unexpected source passes the rule check.** Inspect the DB NIC’s effective security rules. Check for a broad allow rule with a lower priority number than the custom deny.
- **Clean up.** Review the contents of `rg-lab02-[yourname]`. Once you have saved any evidence and confirmed that the group contains only lab resources, delete the resource group and verify that it disappears.

## 👩🏾‍💻 Author

**Pablo Molina Chemali**

- GitHub: [github.com/pablomolinachemali](https://github.com/pablomolinachemali)
  
## References

- [Microsoft Learn · Azure network security groups and default rules](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [Microsoft Learn · Network Watcher IP flow verify](https://learn.microsoft.com/en-us/azure/network-watcher/ip-flow-verify-overview)
- [Canonical · Ubuntu security maintenance schedule](https://ubuntu.com/security/esm)


