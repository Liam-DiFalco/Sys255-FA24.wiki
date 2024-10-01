<html><body>
<!--StartFragment--><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:3pt;" id="docs-internal-guid-44da06a4-7fff-f49a-64a6-d3a4289054f1"><span style="font-size:26pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Lab02 - AD DS and DNS</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">
💡 Any sizable environment needs a Domain Name Server (DNS) so that you don't need to manually associate IP addresses with hostnames.  In Windows environments, you will often find that the DNS Server and a directory lookup service called Active Directory are combined on one platform.  We will configure such a system on a Windows Server 2019 virtual machine that provides Domain Name and Active Directory Services for the 10.0.5.0/24 network.
--


</div><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#cccccc;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:517px;height:245px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfM8Mo0O3ZI5NKPo_RkrqdujICdmU0QxTWkQaUFCDtNekHfx92GcxcUKATtKJa2vZpLMfnVoHHWh8Ekj6stbSOveZUZYBQyTla9yYEBW5ZJOBj9SEXq3OnFyfN6s8NV4gLQdckKFvmLBChTEdfihARCdko?key=TX1a9Jiz0CnGxRWA06kPjw" width="517" height="245" style="margin-left:0px;margin-top:0px;" /></span></span></p><h6 dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#b7b7b7;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Deliverable 2.&nbsp; On AD01, select the two new users you have added and provide a screenshot.</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#cccccc;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><br /></span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#cccccc;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:484px;height:447px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdGQJ3PWdW-ckAQBxolGVYnp8H6ATyQPcvzfwNEyTP-n_9cHHNJZNomLLNQ1Im-wvwvyvrSemgFsLoKiOaGI5gZA5Uf20qXyPQAfU_rRy1Dy5KHnQkROLeVLpuRHs7E-GJpwC-iqHrrCEHYmQBVAIeocMw?key=TX1a9Jiz0CnGxRWA06kPjw" width="484" height="447" style="margin-left:0px;margin-top:0px;" /></span></span></h6><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">After the WKS01 has joined your Domain, we need to make sure we login to the system using our newly minted regular domain user credentials (and </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:italic;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">not</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> the -adm account).&nbsp; Make sure you are signing into your Domain and </span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">not</span><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> the local workstation.</span></p><br /><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:#cccccc;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:311px;height:210px;"><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdwUHqVYltIKlijs3KyHVjGMn5JjJbMWxT0Q_DD2pTEkIT4NxqAxrqcfmCLpDMYT4Gje9WUDKdGhdhl5Ef--0Zy135t9r7xz_-eCMTguN3CzOoogubyj9_Q1IGLS1XtRMnxM7qjvuH82tIQ4wt98oRjew?key=TX1a9Jiz0CnGxRWA06kPjw" width="311" height="210" style="margin-left:0px;margin-top:0px;" /></span></span></p><!--EndFragment-->
</body>
</html>Lab02 - AD DS and DNS

💡 Any sizable environment needs a Domain Name Server (DNS) so that you don't need to manually associate IP addresses with hostnames.  In Windows environments, you will often find that the DNS Server and a directory lookup service called Active Directory are combined on one platform.  We will configure such a system on a Windows Server 2019 virtual machine that provides Domain Name and Active Directory Services for the 10.0.5.0/24 network.

Pre-requisites:
You should have completed lab01, and WKS01 should be able to ping champlain.edu via the default gateway(fw01) at 10.0.5.2. If not, then best focus on this before moving forward.


Server 2019
Find and edit the virtual machine properties for ad01 by adjusting the network adapter as so:


Server 2019 has already been installed for you.  Start the VM and configure it as shown in the following instructions. Read -> Plan -> Do. 


Use default settings with the following exceptions
Product Key -> Do this later
Administrator Password
💣 Make sure that the Administrator password you provide for ad01's local administrator is a strong password, and that you remember it, otherwise you will need to change it later or do a reinstallation.  

This local password will later end up being the Domain Administrator's password! 

Host and Network Configuration
If it is not already running, find and invoke server manager from the start menu


💡 Ignore prompts for installation of the server admin center, this is something that will be explored in subsequent courses.


The Local Server Manager is probably the easiest way to begin the configuration changes


Another way to change Ethernet adapter options for IPv4 properties is via the network icon on the bottom-right in the task bar. 


Set the following:
IP Address:  10.0.5.5
Netmask: 255.255.255.0
Gateway 10.0.5.2 (Make sure fw01 is running).
DNS 10.0.5.2
Discoverable option.  If this dialog shows up, select Yes for those systems on your LAN.

Time should be set to UTC-5:00 Eastern Time (US & Canada)
Computer name:  ad01-yourname (make sure you get this right). 


🕒 This reboot may take some time, this might be a good time to update your Tech Journal. 


After reboot, your Local Server Settings Screen should look like this:

Check Networking
Using a command or powershell prompt, double check that your hostname has been set and that you have external connectivity as shown below.


Installing the ADDS Role
Open Server Manager.  From the Manage menu, Select Add Roles and Features

The following screenshots will show only those screens where non-default configuration is required.

Select Active Directory Domain Services->Add Features.  Pick Active Directory Domain Services:
 

Choose the restart destination server option, and select yes on the confirmation dialog.  


🕒 Again, this installation and promotion process can sometimes be lengthy. Find something else to do in the meantime, such as updating your tech journal.  A systems administrator should always have something else to do when waiting for a process to complete.

Promotion
After installation, we need to configure our server to be the primary domain controller for our domain (yourname.local).  Select the link to Promote this server to a domain controller.  Make absolutely sure you have set the hostname before moving forward with promoting this system.


We are going to create a new forest.  Name this forest yourname.local, where yourname is your first name.


Enter a DSRM password.  This password is used to recover the directory in case of error.  You would use it in production if things went terribly wrong.
DNS Error
Because we gave our environment a .local top level domain(TLD), an error is indicated during installation.  Valid top level domains are domains like .com, .gov, .edu, .net.  Because this is an internal domain, we will leave it as is.  The naming of local domains is the subject of many debates among systems administrators.


Installation will take a few minutes and a reboot.  When you log back in, you will be logging in as the Domain Administrator (with credentials in Active Directory) as opposed to the Local Administrator (credentials stored locally within Windows OS credentials & not in AD domain credentials).


💡 Pro Tip: This frequently trips up newer admins, the difference between the 2 admin accounts since they both have “Administrator” as their account name. 

Please note this difference: Domain Admins have power over everything within an AD domain, whereas Local Admins have power over everything within a singular installed OS and not within AD. 


DNS
After installation and a lengthy reboot, you will find that your ad01 server's network configuration has changed somewhat.  Your DNS server now points to 127.0.0.1 (which is the local loopback adapter for ad01, i.e. it’s pointing back to itself), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS Server.

Adding a DNS Record
The following commands run from ad01 show that we cannot access fw01 by name and only by IP address.  We are going to create a DNS record on our server such that anyone using ad01 as a DNS server (including itself) can resolve the domain name fw01.yourname.local to 10.0.5.2.


DNS Manager
Find and invoke DNS Manager from the Server Manager/DNS/AD01 context menu

[Forward Lookup Zone](https://en.wikipedia.org/wiki/DNS_zone) - yourname.local
Find and expand the forward lookup zone for your new domain


You should have an entry for ad01.yourname.  This allows you to ping ad01 by hostname and/or domain name.  We are going to add an entry for fw01


From the DNS Manager, select New Host (A or AAAA name):


Add a reference to fw01, go ahead and check "Create associated (PTR) record"

When your host is added, the capability to resolve a host by its hostname is enabled.  The reverse is not true.  We cannot get a hostname by IP address until we create a reverse lookup zone.


[Reverse DNS](https://en.wikipedia.org/wiki/DNS_zone)
Add a reverse primary lookup for all IP addresses in the 10.0.5.0/24 Network by selecting the New Zone options from the right-click context menu as shown below.  Use the defaults, and add a Network ID for 10.0.5.




Create a new PTR record from the A record of fw01-yourname and ad01-yourname by unchecking, applying checking the update PTR record check box, and re-applying fw01's properties.


The reverse dns entry for fw01 and ad01 should now be in the 5.0.10 reverse lookup zone.  You may need to refresh the view:



Create Named Domain Users on ad01
It is very easy to become confused between local accounts on either WKS1 and AD01 and domain accounts that are available on every system in the domain.  We are going to create a named domain administrator account as well as a named non-privileged user account.  


💡 Shared accounts like "Administrator" defeat the principle of accountability, and should be avoided after installation and configuration at all cost!





On AD01, find the Active Directory Users and Computers option.
Under the Domain's user folder, add a new User.


This user (first.lastname-adm) will be a Domain Administrator and will have a distinct suffix (ADM) to show this.


Uncheck user must change password at next login.

Add this user to the Domain Admins Group






Create a non-privileged account (Skip the addition to Domain Admins) for user first.lastname

From this point forward you will login using your AD first.lastname or first.lastname-adm accounts depending on the privileges you need, and not the local accounts.



Preparing wks01 to join yourname.local
Set wks01's DNS to 10.0.5.5 (ad01's address), since our DNS has those 2 new A and PTR records created earlier.

💣 This is important: Anytime you have a new system that needs to join the domain, it needs to refer to the domain’s DNS server.  This concept may trip you up in follow on assessments if you neglect this …




Now that you are using your new DNS server, we can attempt to ping by hostname.  The following screen shows that you should be able to do a reverse lookup to fw01's PTR record using nslookup.  You can also ping by fully qualified hostname.  You cannot ping by the unqualified "fw01" hostname because we are not a domain joined system yet nor do we have a DNS suffix configured for yourname.local on wks01.


Let’s ping the domain itself.

Joining WKS01 to your new domain
If you haven't changed the hostname from the random assigned hostname, do so now.  Call it wks01-yourname.


If everything went well, you will be prompted for an administrator password.  Use the one you just created on AD01.  You should have been successfully welcomed to the yourname domain.


Restart wks01 now.



Deliverable 1:  On AD01, find the Active Directory Users and Computers App, and provide a screenshot showing that WKS01 has been successfully added to the domain.

💡 Though you may be tempted, do not add entries to "Computers" manually.  AD will add them automatically when a successful join has been made.



Deliverable 2.  On AD01, select the two new users you have added and provide a screenshot.


After the WKS01 has joined your Domain, we need to make sure we login to the system using our newly minted regular domain user credentials (and not the -adm account).  Make sure you are signing into your Domain and not the local workstation.