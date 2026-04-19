# Milestone 1
<img width="697" height="548" alt="image" src="https://github.com/user-attachments/assets/48e08980-b2d1-4751-9335-ade2fcea8a6d" />

## fw01-final
---
#### Hardware 
It is important to add 2 network adapters, one that maps to the WAN, and one that maps to the LAN. 
Answer no to setting up VLANs and DHCP for now. This should be repeated for both the WAN and LAN.

<img width="867" height="50" alt="image" src="https://github.com/user-attachments/assets/5d9ed116-fb8e-4e87-b541-9a0c111fac28" />

---
#### Assigning Interfaces
Assign the interfaces as shown in the screenshot above. The WAN is typically the first interface (em0) and the LAN is usually the (em1).


<img width="886" height="158" alt="image" src="https://github.com/user-attachments/assets/e606d415-ec55-455b-a1a6-f2afbc08946e" />

---
#### Configuring IP Addresses
Configure the IP addresses as needed (according to network diagram) and visit the pfsense webpage on a workstation upon completion.
User: admin
Password: pfsense

<img width="1440" height="165" alt="image" src="https://github.com/user-attachments/assets/bda740d7-ad70-4634-9d47-d15cb31c2b3a" />

---
#### Connectivity and Configuration
Also, ping google.com to test outward network connection:
<img width="1157" height="204" alt="image" src="https://github.com/user-attachments/assets/336f10d3-95e5-4445-b3ff-effc82f8125f" />

On the pfsense webpage, configure the hostname and domain.
<img width="695" height="216" alt="image" src="https://github.com/user-attachments/assets/ac5fd984-1706-4f18-a720-31f0d84e6d7e" />

Also, configure the IP address given by the SYS-265 professor.
<img width="640" height="173" alt="image" src="https://github.com/user-attachments/assets/50f21453-81b6-4313-9b1b-d533a7932cfe" />


Verify LAN IP address:


<img width="665" height="141" alt="image" src="https://github.com/user-attachments/assets/133b1126-45d9-452c-adc9-e643ba73568b" />


---
## wks01-final & wks02-final

---
#### Configuration
Change the hostnames on each machine once logged in. Then set the network as follows:
<img width="448" height="528" alt="image" src="https://github.com/user-attachments/assets/217fa70c-9b6f-4c63-80a6-bb3c5e060357" />

Prior to domain joining them, make sure they are pointing to the firewall. They are standalone machines until they are domain joined.

The same configuration is on wks02-final, but with a .101 IP address. Names are changed, and the only thing that will be changed after this is the domain and DNS server.

---
#### Domain/DNS Configuration
After DC 1 and 2 are configured, go back and change the DNS servers to the DC IP addresses. Also, be sure that wks is domain joined after domain creation. After this, the setup is complete.

<img width="408" height="469" alt="image" src="https://github.com/user-attachments/assets/b88935da-d3f0-446f-884c-69fad6cda212" />

---
## dc01-final & dc02-final

Set up the corresponding IP address with each referring to the Network Diagram.


Use sconfig to set the network settings, hostname, and verify timezone.

Then, exit to command line and execute the following commands:

```
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

Install-ADDSForest -DomainName final.local
```

<img width="940" height="107" alt="image" src="https://github.com/user-attachments/assets/47ee09ed-91c5-4c12-9a97-ae2074628b46" />


<img width="787" height="432" alt="image" src="https://github.com/user-attachments/assets/6d81fa27-d1b1-4121-a953-e991ecaa68ba" />

**On dc02-final, simply setup networking and join the domain**

Using the command below, promote the dc to a Domain Controller.

```
Install-ADDSDomainController `
  -InstallDns `
  -Credential (Get-Credential "final\Administrator") `
  -DomainName "final.local" `
  -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "YourPassword123!" -Force)

```


## mgmt01-final

First, cable and setup the networking in coordination with the networking diagram.

Next, add the DC servers in server manager.

Now, Install ADDS roles and DNS managing features that are required to manage the DNS on the DC on the mgmt server.

<img width="1178" height="233" alt="image" src="https://github.com/user-attachments/assets/5730d546-92e5-43e1-9b81-5099693c07f6" />

Now, make sure the PTR and AAAA records are correct on both DCs.

<img width="228" height="184" alt="image" src="https://github.com/user-attachments/assets/e0e8f3f8-ee14-430a-8a86-0114b2fc2991" />

<img width="634" height="309" alt="image" src="https://github.com/user-attachments/assets/0f1498e9-f151-4501-b69c-ffbf69dd9298" />

<img width="530" height="252" alt="image" src="https://github.com/user-attachments/assets/a5ee20ab-e878-43cc-90aa-8bedb53a741d" />
Some PTR and AAAA records have been added in preparation for milestone 2.


# Milestone 2


## dhcp01 Network Configuration



The tool used for this network configuration is **nmtui**, a graphical interface that can be launched by typing: nmtui


Once executed, you will see three options. To change the hostname:

- Navigate to **Set system hostname**
- Enter the new hostname  
- In our case: **dhcp01-final**

Next:

- Select **Edit a Connection**
- Choose the first network interface listed

You are now in the **Edit Connection** menu. Configure the following:

- IPv4 Configuration → **Manual**
- Address → **172.16.1.10/24**
- Gateway → **172.16.1.2**
- DNS Servers → **172.16.1.12**
- Search Domain → **final.local**

## Step 1: Install DHCP

Using apt:
sudo apt install dhcp
systemctl enable dhcpd


---

## Step 2: Configure Firewall

Add DHCP service:
firewall-cmd --add-service=dhcp --permanent
firewall-cmd --reload
firewall-cmd --add-port=847/tcp --permanent --zone=public
firewall-cmd --add-port=647/tcp --permanent --zone=public
firewall-cmd --reload


---

## Step 3: Configure DHCP Failover
/etc/dhcp/dhcpd.conf


---

### Primary Server Configuration (dhcp01-final)

Edit the config file:
failover peer "failover-dhcp" {
primary;
address 172.16.1.10;
port 847;
peer address 172.16.1.11;
peer port 647;
max-response-delay 180;
mclt 1800;
split 128;
load balance max seconds 3;
}

### Shared Configuration (Both DHCP Servers)

subnet 172.16.1.0 netmask 255.255.255.0 {
option routers 172.16.1.2;
option subnet-mask 255.255.255.0;
option domain-search "final.local";
option domain-name-servers 172.16.1.12, 172.16.1.13;
max-lease-time 12600;
default-lease-time 3600;

pool {
    failover peer "failover-dhcp";
    range 172.16.1.100 172.16.1.150;
}


---

## Final Step

Restart DHCP service:

systemctl restart dhcpd

## dhcp02 Network Configuration

sudo nmtui


Once executed, you will see three options. To change the hostname:

- Navigate to **Set system hostname**
- Enter the new hostname  
- In our case: **dhcp02-final**

Next:

- Select **Edit a Connection**
- Choose the first network interface listed

You are now in the **Edit Connection** menu. Configure the following:

- IPv4 Configuration → **Manual**
- Address → **172.16.1.11/24**
- Gateway → **172.16.1.2**
- DNS Servers → **172.16.1.12**
- Search Domain → **final.local**

---

## dhcp02 Redundancy Configuration

The DHCP02 configuration process is similar to DHCP01, with key differences in failover role assignment.

This server will be configured as the **secondary** failover peer.

---

## Step 1: Install DHCP

Using apt:

sudo apt install dhcp
systemctl enable dhcpd



---

## Step 2: Configure Firewall

Add DHCP service:
firewall-cmd --add-service=dhcp --permanent
firewall-cmd --reload
firewall-cmd --add-port=847/tcp --permanent --zone=public
firewall-cmd --add-port=647/tcp --permanent --zone=public
firewall-cmd --reload


---

## Step 3: Configure DHCP Failover

Edit the config file:
/etc/dhcp/dhcpd.conf

failover peer "failover-dhcp" {
secondary;
address 172.16.1.11;
port 647;
peer address 172.16.1.10;
peer port 847;
max-response-delay 180;
mclt 1800;
load balance max seconds 3;
}


---

## Final Step

Restart DHCP service:


systemctl restart dhcpd


# MGMT02 Configuration & Ansible Setup

## mgmt02 Netplan Configuration

Change the default password of `champuser` (or your default user). Then configure the Netplan file:


cd /etc/netplan
sudo vi 00-installer-config.yaml


Set:
- IP address
- Gateway
- Search domain
- DNS server

Apply and verify changes:


sudo netplan apply
ip addr
ip route show


---

## mgmt02 Hostname Configuration


sudo vi /etc/hostname


Change the hostname to:


mgmt02-final


Update hosts file:


sudo vi /etc/hosts


---

### For Cloud Ubuntu 20.04 Only


sudo vi /etc/cloud/cloud.cfg


Ensure:


preserve_hostname: true


Reboot:


sudo systemctl reboot


---

## DNS Configuration

Add forward and reverse lookup records for:

- **mgmt02-final → 172.16.1.60**

on:

- **dc01-final**  
- (Automatically replicates to dc02-final if redundancy is configured)

---

## mgmt02 Domain Joining

Install required packages:


sudo apt-get update
sudo apt install realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit


Discover domain:


realm discover final.local


Join domain:


sudo realm join final.local


---

## Installing Ansible & OpenSSH

### Install Ansible (mgmt02-final)


sudo apt install ansible sshpass python3-paramiko


---

## Install OpenSSH on Windows Servers (dc01 & dc02)

Run in PowerShell:


Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force


---

## Alternative OpenSSH Install (If PowerShell Method Fails)

Download latest release:  
https://github.com/PowerShell/Win32-OpenSSH/releases

Then:


Unblock-File .\Downloads\OpenSSH-Win64.zip
Expand-Archive .\Downloads\OpenSSH-Win64.zip -DestinationPath .
Copy-Item -Recurse .\OpenSSH-Win64\ 'C:'
icacls C:\OpenSSH-Win64\libcrypto.dll /grant Everyone:RX


Run installer:


.\install-sshd.ps1


Enable services:


sc.exe config sshd start= auto
sc.exe config ssh-agent start= auto
sc.exe start sshd
sc.exe start ssh-agent


Open firewall port:


New-NetFirewallRule -DisplayName "Allow SSH" -Direction Inbound -Protocol TCP -LocalPort 22 -Action Allow


---

## Passwordless SSH (Linux Machines)

Create `deployer` user on all Linux machines:


adduser deployer
passwd deployer
usermod -aG sudo deployer


(CentOS only)

usermod -aG wheel deployer


Allow sudo without password:


sudo vi /etc/sudoers.d/sys265


Add:


deployer ALL=(ALL) NOPASSWD: ALL


---

## SSH Key Setup (from mgmt02-final)


ssh-keygen
ssh-copy-id -i ~/.ssh/id_rsa.pub user@hostname
eval $(ssh-agent)
ssh-add -t 14400


Test SSH login:


ssh user@hostname


---

## First Ansible Setup


cd ~
mkdir -p ansible/roles
cd ansible


Create inventory:


echo util01-final >> inventory.txt
cat inventory.txt


Test:


ansible all -m ping -i inventory.txt


---

## Adding DHCP Servers to Ansible

Create deployer user on:

- dhcp01-final  
- dhcp02-final  

Then from mgmt02:


ssh-copy-id -i ~/.ssh/id_rsa.pub user@hostname


Test SSH connectivity.

Update inventory file to include both DHCP servers.

---

## Final Ansible Connectivity Test (Milestone 02)

Ensure connectivity between:

- util01-final  
- dc01-final  
- dc02-final  
- dhcp01-final  
- dhcp02-final  

---

## Deploying GitLab on util01

Install role:


ansible-galaxy role install juliovp01.gitlab-centos


Run playbook:


ansible-playbook -i inventory.txt gitlab.yml


Access:


http://172.16.1.15/


Reset password:


sudo gitlab-rake "gitlab:password:reset"


---

## Managing Windows Users with Ansible

Install module:


ansible-galaxy collection install microsoft.ad


Run playbook:


ansible-playbook -i inventory.txt windows_new_user.yaml -u deployer@final.local
 --ask-pass


---

## Ansible Vault

Create vault file:


domain_password: "your_password"


Encrypt:


ansible-vault encrypt vault.yml


---

## Add Linux Local User via Ansible

Run:


ansible-playbook -i inventory.txt linux_new_localuser.yaml


---

## Final Expansion (Milestone 03)

Add:

- dfs01-final  
- dfs02-final  
- docker01-final  

---

## OpenSSH on DFS Servers


Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'


Open firewall:


New-NetFirewallRule -DisplayName "Allow SSH" -Direction Inbound -Protocol TCP -LocalPort 22 -Action Allow


---

## Passwordless SSH for docker01

Repeat deployer setup and key copy:


ssh-copy-id -i ~/.ssh/id_rsa.pub user@hostname


---

## Final Connection Test

### Windows:


ansible windows -i inventory.txt -m win_ping -u deployer@final.local
 --ask-pass


### Linux:


ansible linux -m ping -i inventory.txt






# UTIL01 Configuration

## Network Configuration (nmtui)

Launch Network Manager TUI:


nmtui


Navigate:

- **Edit a connection → Edit**

Under **IPv4 Configuration**:

- Change from **Automatic → Manual**
- Select **Show**
- Configure the following:
  - Address
  - Gateway
  - DNS Servers
  - Search Domains

Save settings:

- Press **OK → Back**
- Select **Set system hostname**
- Set hostname to:


util01-final
Exit TUI:


clear


Restart network service:


systemctl restart network


---

## Change User Password

To change an existing user's password:


passwd username


---

## Disable Root SSH Access

Edit SSH configuration:


sudo vi /etc/ssh/sshd_config


Find:


#PermitRootLogin yes

Modify to:


PermitRootLogin no


Save and exit:

- `:w` → write  
- `:wq` → write and quit  

Restart SSH service:


systemctl restart sshd
systemctl start sshd


---

## Add util01-final to DNS

From **mgmt01-final VM**:

Navigate:

- Server Manager → DNS  
- Select **dc01-final → DNS Manager**

Steps:

- Forward Lookup Zones → **final.local**
- Right-click → **New Host (A or AAAA)**

Add:
- Hostname: `util01-final`
- IP Address
- Check **Create associated PTR record**

**Note:**  
Changes made on **dc01-final** will replicate to **dc02-final** automatically.

---

## Domain Joining

Install required packages:


sudo yum install realmd


Discover domain:


realm discover final.local


Install dependencies:


sudo yum update
sudo yum install epel-release
sudo yum install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit


Join domain:


realm join --user=your-domain-admin-username@final.local
 final.local




# DFS Configuration (DFS01-final & DFS02-final)

## Install File Server Role (DFS01 & DFS02)


<img width="660" height="487" alt="image" src="https://github.com/user-attachments/assets/a9843e6d-1f66-47e0-81ea-8a9f990b9358" />



Install the **File Server role** on both:

- dfs01-final  
- dfs02-final  

This enables basic file sharing capabilities required for DFS services.

---

## Verify Administrative Access

From **mgmt01-final (Server Manager)**:

- Open **Computer Management**
- Connect to **dfs01-final**
- Confirm remote management and file services access are working

---

## Install DFS Management Tools (mgmt01-final)

On **mgmt01-final**, install:

- DFS Management Tools
- Remote Server Administration Tools (RSAT) for File Services

This allows centralized DFS administration.

---

## Install DFS Roles on mgmt01-final

Using **Server Manager → Add Roles and Features**, install:

- DFS Namespace
- DFS Replication
- File and Storage Services tools

Also ensure **Group Policy Management Tools** are installed if not already present.

---

## Enable DFS Replication on DFS Servers

On both:

- dfs01-final  
- dfs02-final  

Install the:

- DFS Replication role service

This allows synchronization between both file servers.

---

## Confirm DFS Management Access

From **mgmt01-final**, verify that:

- DFS Management Console is available under **Tools**
- You can access File and Storage Services
- DFS Namespace and Replication tools are visible

---

# Creating DFS Namespace & Shared Folders

## Create DFS Namespace (mgmt01-final)

On **mgmt01-final**, open:

- Server Manager → Tools → DFS Management

Start the **New Namespace Wizard**.

Configure:

- Namespace Server: mgmt01-final  
- Namespace Type: Domain-based namespace  
- Local path: `C:\DFSRoots\dfshare`

Set permissions to allow:

- Read access for users  
- Write access for authenticated users  

---

## Add DFS Servers to Namespace

Add the following servers:

- dfs01-final  
- dfs02-final  

This creates a **replication group automatically**.

---

## Configure Replication Settings

During setup:

- Select **Full Mesh topology**
- Allow automatic replication between both DFS servers
- Confirm all configuration steps complete successfully

---

# Group Policy: Home Directories & Roaming Profiles

## Create Organizational Unit (OU)

On **Active Directory Users and Computers**:

- Create a new OU for workstation machines
- Move the following into the OU:
  - wks01-final  
  - wks02-final  

This OU will be used for Group Policy application.

---

## Create Group Policy Object (GPO)

On **Group Policy Management**:

- Right-click the WKS OU
- Select **Create a GPO in this domain**
- Name it appropriately (e.g., “DFS User Profile Policy”)

---

## Configure Home Folder Redirection

Edit the GPO:

Navigate to:

- User Configuration → Administrative Templates → System → User Profiles

Enable:

- Set user home folder

Set the path to the DFS share:


## Configure Home Folder Redirection

Edit the GPO:

Navigate to:

- User Configuration → Administrative Templates → System → User Profiles

Enable:

- Set user home folder

Set the path to the DFS share:

\\dfs-final\dfs\%USERNAME%

Notes:
- %USERNAME% automatically creates individual user folders
- Each user gets a unique directory on the DFS share