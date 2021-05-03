## Routing
* sconfig
* 
## Configuration
* Add DFS Replication server role to both DFS1 and DFS2. Open the DFS Management Console under file & storage services on MGMT01.
* Create a new DFS Namespace on MGMT01, making it a namespace server.
* Name the namespace “dfsshare”, editing the share permissions to allow all users read & write to a local path of C:\DFSRoots\dfshare for a domain-based namespace
* Create a new folder in your DFS Namespace called SYS265, and add Folder Targets from DFS1 and DFS2.
* add both DFS1 & DFS2 to the DFS Replication Group:
* On the Tools menu, select Active Directory Administration Center. Active Directory Administration Center appears.
* Right-click the appropriate domain or OU, select New, and then select Group.
* In the Create Group window, in the Group section, specify the following settings:
* In Group name, type the name of the security group, for example: Roaming User Profiles Users and Computers.
* In Group scope, select Security, and then select Global.
* In the Members section, select Add. The Select Users, Contacts, Computers, Service Accounts or Groups dialog box appears.
* If you want to include computer accounts in the security group, select Object Types, select the Computers check box and then select OK.
* Type the names of the users, groups, and/or computers to which you want to deploy Roaming User Profiles, select OK, and then select OK again.
* Open Server Manager on a computer with Group Policy Management installed.
* From the Tools menu select Group Policy Management. Group Policy Management appears.
* Right-click the domain or OU in which you want to setup Roaming User Profiles, then select Create a GPO in this domain, and Link it here.
* In the New GPO dialog box, type a name for the GPO (for example, Roaming User Profile Settings), and then select OK.
* Right-click the newly created GPO and then clear the Link Enabled checkbox. This prevents the GPO from being applied until you finish configuring it.
* Select the GPO. In the Security Filtering section of the Scope tab, select Authenticated Users, and then select Remove to prevent the GPO from being applied to everyone.
* In the Security Filtering section, select Add.
* In the Select User, Computer, or Group dialog box, type the name of the security group you created in Step 1 (for example, Roaming User Profiles Users and Computers), and then select OK.
* Select the Delegation tab, select Add, type Authenticated Users, select OK, and then select OK again to accept the default Read permissions.
* Open Server Manager on a computer with Group Policy Management installed.
* From the Tools menu, select Group Policy Management. Group Policy Management will appear.
* In Group Policy Management, right-click the GPO you created in Step 3 (for example, Roaming User Profiles Settings), and then select Edit.
* In the Group Policy Management Editor window, navigate to Computer Configuration, then Policies, then Administrative Templates, then System, and then User Profiles.
* Right-click Set roaming profile path for all users logging onto this computer and then select Edit.
* In the Properties dialog box, select Enabled
* In the Users logging onto this computer should use this roaming profile path box, enter the path to the file share where you want to store the user's roaming user profile, followed by %username% (which is automatically replaced with the user name the first time the user signs in). For example:

* \\fs1.corp.contoso.com\User Profiles$\%username%

* To specify a mandatory roaming user profile, which is a preconfigured profile to which users cannot make permanent changes (changes are reset when the user signs out), specify the path to the NTuser.man file that you created previously, for example, \\fs1.corp.contoso.com\User Profiles$\default. 

