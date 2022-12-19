# What is the topic about?

Kerberos Authentication protocol is used to authenticate user on the active directory. 

With Kerberos, users never directly authenticate themselves to the various services they need to use, such as file servers. Instead, the Kerberos Key Distribution Center (KDC) functions as a trusted third-party authentication service. Every domain controller in an Active Directory domain runs a KDC service.

Specifically, when a user authenticates, the KDC issues a ticket granting ticket (TGT), which includes a unique session key and a timestamp that specifies how long that session is valid (normally 8 or 10 hours). When the user needs access to resources, they don’t have to re-authenticate; their client machine simply sends the TGT along to prove that the user has already been recently authenticated.

Importantly, before sending a TGT, the KDC encrypts it using the password hash for a special account, the KRBTGT account. That password hash is shared among all the DCs in the Active Directory domain so that they can read the TGTs they receive as users request access to various resources.



# How to attack/abuse? 

In a Golden Ticket attack, hackers bypass the KDC and create TGTs themselves to get access to various resources. To forge a TGT, hackers need four key pieces of information:

* FQDN of the domain
* SID of the domain
* KRBTGT password hash
* existing Username 

How a Golden Ticket Attack Works using Mimikatz
https://youtu.be/v0xKYSkyI6Q


# What tools can be used?

impacket, 


# How to defend against?

* Change the KRBTGT password regularly [[HowTo](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/ad-forest-recovery-resetting-the-krbtgt-password)]
* look at the account which can access the KRBTGT password hash
* logging active directory activities and create trigger for suspicious activity

### Sources:
https://blog.quest.com/golden-ticket-attacks-how-they-work-and-how-to-defend-against-them/
https://en.hackndo.com/kerberos-silver-golden-tickets/
https://dmcxblue.gitbook.io/red-team-notes-2-0/red-team-techniques/credential-access/t1558-steal-or-forge-kerberos-tickets/golden-ticket


