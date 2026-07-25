# PDBS Production Lab Infrastructure (Azure Fundamentals Lab)

<----------------headline>

# Overview

This repo documents a hands-on Azure infrastructure build for a fictional retail company, **PDBS**. The goal was to stand up a small but realistic production footprint entirely from the CLI which includes a resource group, a mix of Linux and Windows compute, a highly available client VM, and two working web servers (Nginx on Linux, IIS on Windows) reachable from the internet.

Everything below is documented the way I actually ran it, using `az cli` end to end instead of clicking through the Portal, with the reasoning behind each step and the network/security decision it maps to.

<-----------------------headline>

## Environment

| | |
|---|---|
| **Resource Group** | `pdbs-prod-lab01` |
| **Region** | `eastus` |
| **Shell** | Linux (bash) |
| **Tooling** | Azure CLI (`az`) |

## Architecture at a glance

```
pdbs-prod-lab01 (East US)
│
├── vm-linux-web-01        Ubuntu 22.04 LTS      → Nginx (port 80)
├── vm-win-db-01            Windows Server 2022   → IIS (port 80), RDP (3389)
└── vm-win11-ha-cluster      Windows 11 Pro         → deployed across Availability Zones 1, 2, 3
```

## Table of contents

1. [Mission 1 — Create the Resource Group](#mission-1--create-the-resource-group)
2. [Mission 2 — Deploy the VM fleet](#mission-2--deploy-the-vm-fleet)
3. [Mission 3 — Make the Windows 11 VM highly available](#mission-3--make-the-windows-11-vm-highly-available)
4. [Mission 4 — Install and expose the web server roles](#mission-4--install-and-expose-the-web-server-roles)
5. [Verification](#verification)
6. [Lessons learned](#lessons-learned)
7. [Cleanup](#cleanup)

---

## Mission 1 — Create the Resource Group

**Why it matters:** every resource in Azure has to belong to a resource group. It's the metadata boundary that drives billing, access control (RBAC), and lifecycle management

### Step 1 — Check for existing resource groups

Before creating anything new, confirm what's already there so you don't duplicate a group or step on an existing naming convention.

```bash
az group list --output table
```

`![Step 1 - az group list output](screenshots/01-group-list.png)`

### Step 2 — Create the resource group

```bash
az group create \
  --name pdbs-prod-lab01 \
  --location eastus
```

This is the container every VM, NIC, and NSG in this lab will live inside.

`![Step 2 - Resource group created](screenshots/02-group-create.png)`

---

## Mission 2 — Deploy the VM fleet

**Why it matters:** PDBS's stack needs three different operating system profiles; a lightweight Linux web node, a Windows Server node for enterprise workloads (IIS/SQL-style services), and a Windows 11 client for admin/jumpbox access. Mixing OS types on purpose forces you to handle both SSH-key and password-based auth in the same resource group.

### Step 1 — Deploy the Linux web VM

Linux nodes use SSH key auth instead of a password preventing password leak.

```bash
az vm create \
  --resource-group pdbs-prod-lab01 \
  --name vm-linux-web-01 \
  --image Ubuntu2204 \
  --admin-username azureuser \
  --generate-ssh-keys
```

`![Step 1 - Linux VM deployed](screenshots/03-vm-linux-create.png)`

### Step 2 — Deploy the Windows Server VM

This node is standing in for an enterprise workload which is the kind of box that would run IIS or SQL Server in a real PDBS environment.

```bash
az vm create \
  --resource-group pdbs-prod-lab01 \
  --name vm-win-db-01 \
  --image Win2022Datacenter \
  --admin-username azureuser \
  --admin-password "<your-secure-password>" \
  --public-ip-sku Standard
```

Open RDP (3389) so the box is reachable for administration:

```bash
az vm open-port \
  --resource-group pdbs-prod-lab01 \
  --name vm-win-db-01 \
  --port 3389
```

`![Step 2 - Windows Server VM deployed](screenshots/04-vm-winserver-create.png)`

### Step 3 — Deploy the Windows 11 client VM

This one plays the role of a jumpbox / admin workstation which is useful for scenarios that need a full desktop OS rather than Server Core, or as an Azure Virtual Desktop (AVD) endpoint later.

```bash
az vm create \
  --resource-group pdbs-prod-lab01 \
  --name vm-win11-cl01 \
  --image MicrosoftWindowsDesktop:windows-11:win11-24h2-pro:latest \
  --admin-username azureuser \
  --admin-password "<your-secure-password>" \
  --license-type Windows_Client
```

`--license-type Windows_Client` matters here because it is what lets you apply existing Windows 11 licensing (Hybrid Benefit-style) instead of paying for a second license inside the VM cost.

`![Step 3 - Windows 11 client VM deployed](screenshots/05-vm-win11-create.png)`

---

## Mission 3 — Make the Windows 11 VM highly available

**Why it matters:** a single VM in a single datacenter is a single point of failure. Spreading a deployment across Availability Zones means it can survive a power, cooling, or networking failure in one physical datacenter without going down and this is what backs the 99.99% SLA tier in Azure.

### Step 1 — Recreate the VM with zonal redundancy

```bash
az vmss create \
  --resource-group pdbs-prod-lab01 \
  --name vm-win11-ha-cluster \
  --image MicrosoftWindowsDesktop:windows-11:win11-24h2-pro:latest \
  --admin-username azureuser \
  --admin-password "<your-secure-password>" \
  --zones 1 2 3 \
  --instance-count 3 \
  --vm-sku Standard_D2s_v4

```

`--zones 1 2 3` is the whole trick here which tells Azure to place the instance(s) across three physically separate datacenters within East US rather than one.

`![Step 1 - HA VM created across zones](screenshots/06-vm-ha-create.png)`

### Step 2 — Confirm the deployment

```bash
az vmss show \
  -g pdbs-prod-lab01 \
  -n vm-win11-ha-cluster \
  --query "virtualMachineProfile.networkProfile"
```

`-d` pulls the "instance view" detail, and filtering on `networkProfile` is a quick sanity check that the NIC and zone placement came back the way they were requested.

`![Step 2 - Deployment verification](screenshots/07-vm-ha-verify.png)`

---

## Mission 4 — Install and expose the web server roles

**Why it matters:** raw compute isn't useful until it's running something. This step turns the Linux VM into a working Nginx server and the Windows Server VM into an IIS server, then opens the network path so both are reachable from outside Azure.

### Step 1 — Install Nginx on the Linux VM (remote, no SSH needed)

Rather than SSH-ing in manually, `az vm run-command invoke` pushes and executes a script directly against the VM through the Azure control plane — useful for automation and for VMs that don't have SSH exposed.

```bash
az vm run-command invoke \
  --resource-group pdbs-prod-lab01 \
  --name vm-linux-web-01 \
  --command-id RunShellScript \
  --scripts "sudo apt-get update && sudo apt-get install nginx -y && sudo systemctl status nginx"
```

`![Step 1 - Nginx installed via run-command](screenshots/08-nginx-install.png)`

### Step 2 — Install IIS on the Windows Server VM (remote, no RDP needed)

Same idea, but for Windows: `RunPowerShellScript` drops a PowerShell payload straight onto the box.

```bash
az vm run-command invoke \
  --resource-group pdbs-prod-lab01 \
  --name vm-win-db-01 \
  --command-id RunPowerShellScript \
  --scripts "Install-WindowsFeature -Name Web-Server -IncludeManagementTools"
```

`![Step 2 - IIS installed via run-command](screenshots/09-iis-install.png)`

### Step 3 — Open port 80 on the Linux NSG

Both web servers are useless from the outside until the Network Security Group allows inbound HTTP. This is the step that actually exposes the box to the internet, so it deserves its own explicit rule rather than a blanket "allow all."

```bash
az network nsg rule create \
  --resource-group pdbs-prod-lab01 \
  --nsg-name vm-linux-web-01NSG \
  --name allow-http \
  --priority 100 \
  --destination-port-ranges 80 \
  --access Allow \
  --protocol Tcp
```

`![Step 3 - NSG rule for port 80](screenshots/10-nsg-allow-http.png)`

### Step 4 — Verify public access to the Linux web server

```bash
curl http://$(az vm show -d -g pdbs-prod-lab01 -n vm-linux-web-01 --query publicIps -o tsv)
```
```bash
az vm show -d -g pdbs-prod-lab01 -n vm-linux-web-01 --query publicIps -o tsv
```

`![Step 4 - curl confirms Nginx is live](screenshots/11-curl-verify.png)`
`![Step 4 - curl confirms Nginx is live](screenshots/12-publicIp-verify-nginx-live.png)`
---

## Verification

| Component | Check | Expected result |
|---|---|---|
| Resource group | `az group list --output table` | `pdbs-prod-lab01` present in `eastus` |
| Linux web VM | `curl http://<public-ip>` | Nginx welcome page returned |
| Windows Server VM | RDP to public IP, browse `localhost` | IIS default page renders |
| HA VM | `az vm show -d ... --query "networkProfile"` | NIC attached, zone confirmed |

## Issues faced / Lessons learned

1. SSH keys beat passwords for anything Linux-facing giving us one less credential to manage or leak.
2. `az vm run-command invoke` removes the need to open SSH/RDP just to run a one-time install script, which is a smaller attack surface than leaving both ports open by default.

3. Quota exceeded (DSv5 family)

Error: QuotaExceeded... standardDSv5Family Cores quota... Current Limit: 0
Cause: The default VM size Azure picks when you don't specify --size pulled from a family I had zero quota for.
Fix: Always pass --size explicitly. Check what you actually have with az vm list-usage --location <region> --output table before creating anything.

4. SKU not available (capacity)

Error: ```SkuNotAvailable... Standard_B2s ...``` currently not available in location
Cause: Quota and capacity are two different things. You can have quota approved but Azure can still be out of physical stock for that size in that region right now.
Fix: Try a different size, a different zone, or a different region. Check live availability with az vm list-skus --location <region> --size <size> --output table and look at the Restrictions column.

`![Error 6](screenshots/15-unavailable-zone.png)`

5. Windows computer name too long

Error: Windows computer name cannot be more than 15 characters long
Cause: --name doubles as the Windows hostname by default, and Windows hostnames cap at 15 characters. Azure resource names can be longer.
Fix: Use --computer-name to set a short hostname separately, and keep --name as long/descriptive as you want for the Azure resource.

`![Error 6](screenshots/13-error-computer-name.png)`

6. Single VM vs scale set

Error: ```unrecognized arguments: 2 3``` when passing multiple zones to ```az vm create```
Cause: A single VM can only live in one zone. Spreading across multiple zones for real HA needs multiple VM instances, which means a Virtual Machine Scale Set (az vmss create), not a single VM.
Lesson: Decide upfront whether you want one VM or a scale set — the commands and flags are different, and mixing them up wastes a lot of retries.

`![Error 6](screenshots/14-unrecognized-argument-error.png)`


## Cleanup

Everything in this lab lives inside one resource group, so teardown is a single command:

```bash
az group delete --name pdbs-prod-lab01 --yes --no-wait
```

---

*Lab based on the "Azure Infrastructure Fundamentals" track. Commands and screenshots reflect an actual run-through, not copy-pasted documentation.*
