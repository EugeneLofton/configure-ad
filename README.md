# configure-ad
<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>On-premises Active Directory Deployed in the Cloud (Azure)</h1>
This tutorial outlines the implementation of on-premises Active Directory within Azure Virtual Machines.<br />



<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used </h2>

- Windows Server 2022
- Windows 10 (21H2)


<h2>Deployment and Configuration Steps</h2>

<p>
</p>
<p>
In this lab, we will create two virtual machines within the same Virtual Network (VNet). The first VM will serve as the Domain Controller (DC), while the second will function as the client machine.

The Domain Controller will be configured with a static IP address because it will provide Active Directory Domain Services (AD DS) and DNS services to the client machine. The client VM will then be joined to the domain and configured to use the Domain Controller as its DNS server.

This setup will create a basic Active Directory environment where the client machine can communicate with and authenticate through the Domain Controller.
</p>
<br />

<p>
<img src="https://i.imgur.com/d22FHIm.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
The DC-1 virtual machine must be configured with a static private IP address because it will provide network services to the client machine.

Next, we will verify network connectivity between Client-1 and DC-1 by attempting to ping DC-1 from Client-1. Initially, the ping may fail because inbound ICMP traffic is blocked by the Windows Firewall on DC-1.

To resolve this, we will configure the firewall on DC-1 to allow ICMPv4 echo requests. Once this rule is enabled, we can successfully ping DC-1 from Client-1, confirming that the two virtual machines can communicate with each other.
</p>
<br />

<p>
<img src="https://i.imgur.com/HvZBWzc.png" height="60%" width="60%" alt="Disk Sanitization Steps"/>
</p>
<img src="https://i.imgur.com/1lrrGPw.png" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<p>
Next, we will log back into DC-1 and install the Active Directory Domain Services (AD DS) role. After installing the necessary components, we will promote DC-1 to a Domain Controller.

During the promotion process, create a new forest using “mydomain.com” as the domain name. Once the configuration is complete, restart DC-1 to apply the changes.

After the restart, log back into DC-1 using the domain account mydomain.com\labuser. If the installation and configuration were completed correctly, you should now be able to open and use Active Directory Users and Computers (ADUC) as shown below.
</p>
<img src="https://i.imgur.com/cGjvRke.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
</p>
Now that Active Directory is configured, we can begin organizing users with Organizational Units (OUs). OUs help keep users and other directory objects organized and make it easier to apply administrative policies.

We will create two OUs: _EMPLOYEES and _ADMINS.

To create an OU, right-click the domain name, select New → Organizational Unit, enter the OU name, and click OK. Repeat these steps to create both OUs.

Next, select the _ADMINS OU, right-click inside it, and choose New → User. Enter the required information to create the new account. For this example, we will create an administrator account for Jane Doe with the username Jane_admin.

Finally, add Jane's account to the Domain Admins security group. This will give her the administrative permissions required to manage resources within the domain. 
</p>
<img src="https://i.imgur.com/hL7g5Y5.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
</p>
<img src="https://i.imgur.com/kcgvzdE.png" height="50%" width="50%" alt="Disk Sanitization Steps"/>
From this point forward, we will use Jane_admin as the administrator account for the lab.

Next, we will join Client-1 to the mydomain.com domain. Before joining the domain, we need to configure Client-1 to use DC-1 as its DNS server.

From the Microsoft Azure portal, open the network settings for Client-1 and change its DNS configuration to the private IP address of DC-1. This ensures that Client-1 can locate and communicate with the Domain Controller and access the domain's DNS services.

After updating the DNS settings, restart Client-1 from the Azure portal. Once the machine has restarted, verify its DNS configuration and confirm that Client-1 is using DC-1's private IP address as its DNS server, as shown in the image below.
</p>
<img src="https://i.imgur.com/jbrGTXW.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
</p>
<img src="https://i.imgur.com/kvcm2cY.jpg" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
</p>
<p>
We now need to join Client-1 to the mydomain.com domain. To begin, open System Settings and navigate to About. On the right side, select “Rename this PC (advanced)” to open the System Properties window.

From there, select “Change” under the Computer Name tab and choose the Domain option. Enter mydomain.com as the domain name and provide the appropriate domain credentials when prompted.

After the credentials are verified, restart Client-1 to apply the changes. Once the restart is complete, Client-1 will be successfully joined to the mydomain.com domain and will be able to authenticate with DC-1.
</p>
<br />
<p>
  <p>
<img src="https://i.imgur.com/Ze0Em5e.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Great! Client-1 is now successfully joined to the domain. The next step is to configure Remote Desktop so that non-administrative domain users can remotely access Client-1.

First, log into Client-1 using an administrator account and open System Properties. Navigate to Remote Desktop and enable Remote Desktop access. Then, add Domain Users to the list of users who are permitted to connect through Remote Desktop.

Once these settings have been configured, you can sign out of the administrator account and log into Client-1 using a standard domain user account. This verifies that non-administrative users can successfully connect to the machine through Remote Desktop.
</p>
<br />

<p>
  <p>
<img src="https://i.imgur.com/SApOKiE.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Finally, we will verify that standard domain users can successfully connect to Client-1 through Remote Desktop. To efficiently test this configuration, we will use a PowerShell script to create a large number of user accounts within the domain.

Open PowerShell and run the provided script to generate the test users. Once the accounts have been created, select one of the newly created users and use its domain credentials to connect to Client-1 through Remote Desktop.

Successfully logging in confirms that non-administrative domain users have the appropriate permissions to access Client-1 remotely.
</p>
<br />
<img src="https://i.imgur.com/EzWG8ug.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<p>
<p>
  <p>
<img src="https://i.imgur.com/Gkpe68K.png" height="60%" width="60%" alt="Disk Sanitization Steps"/>
</p>
<img src="https://i.imgur.com/n3gMwQV.png" height="60%" width="60%" alt="Disk Sanitization Steps"/>
<p>
As you can see the Powershell script created a user with the username "bab.hubo" We were able to login to Client-1 with his credentials as a normal user. 
</p>
