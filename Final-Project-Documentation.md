# Milestone 1
<img width="697" height="548" alt="image" src="https://github.com/user-attachments/assets/48e08980-b2d1-4751-9335-ade2fcea8a6d" />

## fw01-final

It is important to add 2 network adapters, one that maps to the WAN, and one that maps to the LAN. Answer no to setting up VLANs and DHCP for now.

<img width="867" height="50" alt="image" src="https://github.com/user-attachments/assets/5d9ed116-fb8e-4e87-b541-9a0c111fac28" />


Assign the interfaces as shown in the screenshot above.


<img width="886" height="158" alt="image" src="https://github.com/user-attachments/assets/e606d415-ec55-455b-a1a6-f2afbc08946e" />


Configure the IP addresses as needed and visit the pfsense webpage on a workstation upon completion.

<img width="1440" height="165" alt="image" src="https://github.com/user-attachments/assets/bda740d7-ad70-4634-9d47-d15cb31c2b3a" />


Also, ping google.com to test outward network connection:
<img width="1157" height="204" alt="image" src="https://github.com/user-attachments/assets/336f10d3-95e5-4445-b3ff-effc82f8125f" />

On the pfsense webpage, configure the hostname and domain.
<img width="695" height="216" alt="image" src="https://github.com/user-attachments/assets/ac5fd984-1706-4f18-a720-31f0d84e6d7e" />

Also, configure the IP address given by the SYS-265 professor.
<img width="640" height="173" alt="image" src="https://github.com/user-attachments/assets/50f21453-81b6-4313-9b1b-d533a7932cfe" />


Verify LAN IP address:
<img width="665" height="141" alt="image" src="https://github.com/user-attachments/assets/133b1126-45d9-452c-adc9-e643ba73568b" />



## wks01-final & wks02-final

Change the hostnames on each machine once logged in. Then set the network as follows:
<img width="448" height="528" alt="image" src="https://github.com/user-attachments/assets/217fa70c-9b6f-4c63-80a6-bb3c5e060357" />

Prior to domain joining them, make sure they are pointing to the firewall. They are standalone machines until they are domain joined.

The same configuration is on wks02-final, but with a .101 IP address. Names are changed, and the only thing that will be changed after this is the domain and DNS server.

After DC 1 and 2 are configured, go back and change the DNS servers to the DC IP addresses. Also, be sure that wks is domain joined after domain creation. After this, the setup is complete.

<img width="408" height="469" alt="image" src="https://github.com/user-attachments/assets/b88935da-d3f0-446f-884c-69fad6cda212" />


## dc01-final & dc02-final

Set up the corresponding IP address with each referring to the Network Diagram.


Use sconfig to set the network settings, hostname, and verify timezone.

Then, exit to command line and execute the following commands:

Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

Install-ADDSForest -DomainName final.local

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

Upon creating our new user row, we can assign this box a hostname and configure network settings.

The tool used for this network configuration is **nmtui**, a graphical interface that can be launched by typing:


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

Using yum:
sudo yum install dhcp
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

Using yum:

sudo yum install dhcp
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