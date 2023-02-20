## Configuring the JumpCloud Tenant For DEP Zero-Touch

**Configure JumpCloud Settings**

![Org Settings](https://user-images.githubusercontent.com/54448601/220204652-0e2bdb42-cd9a-44c1-9f52-a44879712f47.png)

To configure a JumpCloud tenant for zero-touch DEP integration you will first need to enable the setting for `Enable UID/GID management for users` in the JumpCloud "Settings"->"Security" pane.

Enabling this setting is required to properly configure the **Decryption User**.

The UID of this user is used to create the the **ENCRYPTED_KEY** variable.

**Configure JumpCloud Users**

- Enrollment User

The enrollment user account will have the same displayName and username as the first account pushed down to your system via your MDM.

Create an enrollment user account with a password. The username and password for this account are used again in [Step 8](Step-8-Configuring-MDM) when configuring the MDM account settings.

Example:

![Welcome User](./images/Welcome_User.png?raw=true)

This account is taken over during DEP enrollment and then disabled on the machine after DEP enrollment completes.

- Decryption User

The UID of the decryption user account will be used to populate the 'ENCRYPTED_KEY=""' variable in [Step 3](Step-3-JumpCloud-Bootstrap-Template). Create a JumpCloud account and set a secure password for this account.

Under this users "User Security Settings and Permissions" check the box for "Enable as Admin/Sudo on all system associations" and "Enforce UID/GID consistency for all systems" and enter in a numerical "Unix UID" and "Unix GID" value over 7 characters.

Take note of the value populated for the "Unix UID" as this will be used in [Step 3](Step-3-JumpCloud-Bootstrap-Template) to create the 'ENCRYPTED_KEY=""' variable.

Example:

![Decryption User](./images/IT_Service_UID.png?raw=true)

- Default Admin (Optional)

This account will be used in this workflow to bind a default admin account to each DEP enrolled system when the system is added to the DEP Post Enrollment System Group. If you already have a default admin account in your JumpCloud tenant you can simply use this account.

For this user ensure that the box "Enable as Admin/Sudo on all system associations" under this users "User Security Settings and Permissions" is checked.

Example:

![Default Admin](./images/Default_Admin.png?raw=true)

**Configure JumpCloud Groups**

- DEP Enrollment User Group

Create a JumpCloud User Group named "DEP Enrollment User Group" under the "Users" settings for this group add two users: the **Enrollment User** and the **Decryption User**.

Example:

![DEP E User Group](./images/DEP_Enrollment_User_Group.png?raw=true)

- DEP Enrollment System Group

Create a JumpCloud System Group named "DEP Enrollment System Group" under the "User Groups" settings for this group add the group "DEP Enrollment User Group"

Example:

![Dep E System Group](./images/DEP_Enrollment_System_Group_ID.png?raw=true)

After creating the group take note of the "DEP  Enrollment System Group" JumpCloud ID value.

To find the JumpCloud ID value for a JumpCloud system group navigate to the "GROUPS" section of the JumpCloud admin portal and select the system group to bring up the system group details. Within the URL of the selected command the systemGroupID will be the 24 character string between 'system/' and '/details'. The JumpCloud PowerShell command Get-JCGroup can also be used to find the systemGroupID. The systemGroupID is the 'id' value which will be displayed for each JumpCloud group when Get-JCGroup is called.

Example:

![Dep E System Group ID](./images/DEP_Enrollment_System_Group_ID.png?raw=true)

- DEP Post Enrollment User Group

Create a JumpCloud User Group named "DEP Post Enrollment User Group" under the "Users" settings for this group add one user: **Default Admin**.

![DEP Post Enrollment User Group](./images/DEP_Post_Enroll_User_Group.png?raw=true)

- DEP Post Enrollment System Group

Create a JumpCloud System Group named "DEP Post Enrollment System Group" under the "User Groups" settings for this group add the group "DEP Post Enrollment User Group"

![DEP Post Enrollment System Group](./images/DEP_Post_Enroll_System_Group.png?raw=true)

After creating the group take note of the "DEP Post Enrollment System Group" JumpCloud ID value.

To find the JumpCloud ID value for a JumpCloud system group navigate to the "GROUPS" section of the JumpCloud admin portal and select the system group to bring up the system group details. Within the URL of the selected command the systemGroupID will be the 24 character string between 'system/' and '/details'. The JumpCloud PowerShell command Get-JCGroup can also be used to find the systemGroupID. The systemGroupID is the 'id' value which will be displayed for each JumpCloud group when Get-JCGroup is called.

Example:

![DEP Post Enrollment System Group ID](./images/DEP_Post_Enroll_System_Group_ID.png?raw=true)