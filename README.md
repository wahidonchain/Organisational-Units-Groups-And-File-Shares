<p align="center">
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/headers/active-directory-1.jpg" alt="Active Directory"/>
</p>

<h1>Active Directory Inside VirtualBox 💿 - Organisational Units, Groups and File Shares</h1>
This is where the domain starts behaving like one belonging to an actual organisation. Departmental OUs get built, users get sorted into them, a security group is created, and a network share is set up with permissions tied to that group. The lab finishes by logging in as two different users to prove the permissions actually do what they are supposed to — one who has access and one who does not. <br /> (Link Back to Main Project Contents Page is at the Bottom of this Repo)

<h2>What OUs Actually Are</h2>

Organisational Units are containers in Active Directory used to organise and administer objects — users, computers, and other OUs. They are the smallest administrative unit in AD, which matters for two reasons:

- A user or group can be given administrative privileges over an OU, so you can delegate control of one department without handing over the whole domain
- Group Policy Objects can be applied to an OU to affect everything inside it

They should not be confused with containers. Containers look similar in the console but cannot have Group Policy applied to them, which is exactly why the default Users container is a poor place to leave real accounts.

<h2>Environments and Technologies Used</h2>

- Lenovo IdeaPad 5 Pro 16" AMD Ryzen 7, 16GB RAM
- Oracle VirtualBox
- Windows Server 2022 domain controller
- Windows 11 workstation joined to the domain (from [Part 4 - Connecting Windows 11 to the Domain](https://github.com/wahidonchain/Connecting-Windows-11-To-The-Domain))
- Active Directory Users and Computers
- File and Storage Services
- NTFS permissions

<h2>Operating Systems Used</h2>

- Local Windows 11 Home
- Windows Server 2022 Evaluation (Virtual Machine)
- Windows 11 (Virtual Machine, domain-joined workstation)

<h2>List of Prerequisites</h2>

- A working domain with a joined workstation from Part 4
- Domain users created in Part 3
- Domain administrator access

<h2>Installation, Setup, Resource Setup, Executing Functions</h2>

1. Inside AD Users and Computers, the schema is the page holding all the containers and OUs. This is the structure everything else gets built into.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__1.-SEE-STEPS---inside-AD-Users-and-Computers%2C-we-have-the-Schema---page-that-contains-all-the-containers-%26-OUs-etc.jpg" alt="The schema view inside AD Users and Computers"/>
</p>
<br />

2. Creating OUs for each department, which is how most organisations lay out their domain — mirroring the org chart rather than inventing a separate structure.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__2.-Create-OUs-for-each-department---commonly-done-inside-AD-by-organisations.jpg" alt="Creating departmental organisational units"/>
</p>
<br />

3. First one is Engineering.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__3.-Create-one-called-Enginereing---click-ok.jpg" alt="Creating the Engineering OU"/>
</p>
<br />

4. Then Management and IT.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__4.-went-on-to-create-another-2-OUs---management-and-IT.jpg" alt="Creating the Management and IT OUs"/>
</p>
<br />

5. Dragging Jim and John into Engineering.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__5.-Drag-Jim-%26-John-in-as-members-of-the-Engineering-OU.jpg" alt="Moving users into the Engineering OU"/>
</p>
<br />

6. Jack and Jane into Management.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__6.-now-add-jack-and-jane-into-Management-OU.jpg" alt="Moving users into the Management OU"/>
</p>
<br />

7. The admin user into IT.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__7.-Next-drag-admin-user-into-IT-group.jpg" alt="Moving the admin user into the IT OU"/>
</p>
<br />

8. Sub-OUs can be created inside OUs and users dropped into those too. Useful for larger departments where policies need to differ between teams within the same function.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__8.-can-create-sub-OUs-inside-OUs-and-drop-users-into-them-also.jpg" alt="Creating sub-OUs within an existing OU"/>
</p>
<br />

9. Creating a Security group inside Engineering. Security groups are the ones that can be used to assign permissions — distribution groups cannot, which is the distinction that trips people up.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__9.-creating-Group-inside-Engineering---Security-since-we%27ll-be-using-this-to-set-permissions-etc.jpg" alt="Creating a security group inside the Engineering OU"/>
</p>
<br />

10. Adding members to the new group.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__10.-proceeding-to-add-members-into-this-new-Engineering-group.jpg" alt="Adding members to the Engineering group"/>
</p>
<br />

11. Jane and John added, plus Jack from Management. Group membership is not restricted to the OU the group sits in — which is worth understanding, because it means OU structure and permission structure are two separate things.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__11.-We-have-successfully-added-jane-and-john---also-added-Jack-from-Management-as-we-can-add-from-other-OUs.jpg" alt="Group membership spanning multiple OUs"/>
</p>
<br />

12. Setting up a shared folder to apply permissions to — File and Storage Services, Shares, Tasks, New Share.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__12.-Set-up-a-shared-folder-so-we-can-set-some-permissions---go-to-File-%26-Storage---Shares---Tasks---New-Share.jpg" alt="Creating a new share in File and Storage Services"/>
</p>
<br />

13. Specifying the share values — profile, location, name, and the remaining settings left on defaults.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__13.-Specify-Share-Values---profile%2C-location%2C-name%2C-other-settings-%28default%29.jpg" alt="Specifying share name and location"/>
</p>
<br />

14. Customising permissions and disabling inheritance. Inheritance means the folder picks up permissions from its parent — which on a new share includes broad access that defeats the point of the exercise.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__14.-next---CUSTOMISE-PERMISSIONS---disable-inheritance.jpg" alt="Disabling permission inheritance on the share"/>
</p>
<br />

15. With inheritance disabled, the Users principal gets removed — leaving it would have granted access to everyone in the domain, which is exactly what this share is meant to prevent.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__15.-Inheritance-disabled---Users-Principals-removed-because-that-would-have-given-permission-to-everyone.jpg" alt="Removing the Users principal from the permission list"/>
</p>
<br />

16. Adding the EngineeringShare group as a principal instead.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__16.-Add---select-a-principal---choose-desired-group-%28engineeringshare%29---.jpg" alt="Adding the Engineering group as a security principal"/>
</p>
<br />

17. Granting read, execute, list contents and write. Deliberately not full control — that would let members change permissions themselves, which is not something a departmental group needs.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__17.-Give-them-read%2C-execute%2C-list-contents-and-write-permissions.jpg" alt="Granting specific permissions to the group"/>
</p>
<br />

18. The group now shows in the permissions list.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__18.-EngineeringShare-group-now-added-to-permissions.jpg" alt="EngineeringShare group added to the permission list"/>
</p>
<br />

19. The share created with its permissions already set at creation.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__19.-Can-see-a-share-folder-now-created-with-permissions-set-at-creation-stage.jpg" alt="Completed share with permissions applied"/>
</p>
<br />

20. Over on the Windows 11 workstation, logged in as John Doe who is a member of EngineeringShare — typing the network path brings the folder up.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__20.-Now-in-our-Windows-11-VM%2C-logged-in-as-John-Doe-%28member-of-EngineeringShare%29---Type-this-path---folder-shows-up.jpg" alt="Accessing the share from the workstation as a group member"/>
</p>
<br />

21. Creating and editing a text document inside it, confirming write access is working as configured.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__21.-Created-a-text-doc---edited-the-text-doc---example-of-write-access-inside-network-drive_folder.jpg" alt="Testing write access inside the network share"/>
</p>
<br />

22. Mapping the share to a drive letter so it appears in This PC — right click, Map network drive, then credentials.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__22.-we-can-map-this-network-folder-to-a-drive-and-have-it-show-up-in-This-PC---right-click-and-choose-map-network-drive---fill-credentials.jpg" alt="Mapping the network share to a drive letter"/>
</p>
<br />

23. The share now mapped on the workstation.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__23.-Network-folder-now-mapped-to-our-Windows-11-VM-PC.jpg" alt="Mapped network drive visible in This PC"/>
</p>
<br />

24. Logging in as jimdoe instead, to test the other side of the permission model.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__24.-logging-in-as-jimdoe-to-demonstrate-permission-configs.jpg" alt="Logging in as a different domain user"/>
</p>
<br />

25. Access denied. Jim is in the Engineering OU but not in the EngineeringShare group — and it is group membership that governs the permission, not which OU the account happens to sit in. That distinction is the whole point of the exercise.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__25.-Can%27t-access-EngineeringShareFolder-due-to-Jim-Doe-not-being-in-the-EngineeringShare-group.jpg" alt="Access denied for a user outside the security group"/>
</p>
<br />

<h2>What Went Wrong</h2>

This lab was the messiest of the section for environment problems rather than configuration ones. Several errors came up across the domain controller and VirtualBox itself, plus a failed NVIDIA driver install on the host that interfered with the VMs.

<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__0.-DC-Error-now%2C-not-aborting-but-loading-to-this-.jpg" alt="Domain controller error during startup"/>
</p>
<br />
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__0.-VM-ERROR.jpg" alt="Virtual machine error"/>
</p>
<br />
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__0.-VBox-Error.jpg" alt="VirtualBox error"/>
</p>
<br />
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__5.-OUs-%26-GROUPS__0.-NVIDIA-App-update%2C-driver-install-fail-.jpg" alt="NVIDIA driver install failure on the host"/>
</p>
<br />

Worth noting because it is realistic — lab work rarely runs cleanly end to end, and a fair amount of the time goes on getting the environment stable rather than on the task itself.

<h2>Outcome</h2>

A domain organised into departmental OUs with users distributed across them, a security group controlling access to a network share, custom NTFS permissions with inheritance disabled, and the access model verified from the client side by two users with different outcomes.

<p>
LINK BACK TO THE MAIN PROJECT CONTENTS PAGE - https://github.com/wahidonchain/AD-Inside-Virtualbox
</p>
