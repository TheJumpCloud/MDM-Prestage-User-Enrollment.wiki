## Editing the JumpCloud Bootstrap Template script

Open the [jumpcloud_bootstrap_template.sh file](https://github.com/TheJumpCloud/MDM-Prestage-User-Enrollment/blob/master/jumpcloud_bootstrap_template.sh) in your code editor of choice. [Visual Studio Code](https://code.visualstudio.com/) is a popular IDE used to edit .sh files.

Within the "General Settings" near the top of the `jumpcloud_bootstrap_template.sh` file, find the input section for org specific variables.

**Note** The jumpcloud_bootstrap_template.sh file needs to be saved with LN Ascii 10 \n new line endings vs CRLN Ascii
13 \r - this is a requirement of bash scripts, if editing the bootstrap file on a windows device, please be aware of this requirement and save the file with the correct line endings before building the package.

Example:

```SH
################################################################################
# General Settings - POPULATE THE BELOW VARIABLES                              #
################################################################################

### Bind user as admin or standard user ###
# Admin user: admin="true"
# Standard user: admin="false"
admin="false"

### Minimum password length ###
minlength=8

### JumpCloud Connect Key ###
YOUR_CONNECT_KEY=""

### Encrypted API Key ###
## Use below SCRIPT FUNCTION: EncryptKey to encrypt key
ENCRYPTED_KEY=""

### Username of the JumpCloud user whose UID is used for decryption ###
DECRYPT_USER=""

### JumpCloud System Group ID For DEP Enrollment ###
DEP_ENROLLMENT_GROUP_ID=""

### JumpCloud System Group ID For DEP POST Enrollment ###
DEP_POST_ENROLLMENT_GROUP_ID=""

### DEPNotify Welcome Window Title ###
WELCOME_TITLE=""

### DEPNotify Welcome Window Text use \n for line breaks ###
WELCOME_TEXT=""

### Boolean to delete the enrollment user set through MDM ###
DELETE_ENROLLMENT_USERS=true

### Username of the enrollment user account configured in the MDM.
### This account will be deleted if the above boolean is set to true.
ENROLLMENT_USER=""

### NTP server, set to time.apple.com by default, Ensure time is correct ###
NTP_SERVER="time.apple.com"

### Daemon Variable
DAEMON="com.jumpcloud.prestage.plist"

### User self identification parameter
# Update the SELF_ID variable with one of the below options to change the default option (Company Email)
# Company Email (default): SELF_ID="CE"
# lastname: SELF_ID="LN"
# personal email: SELF_ID="PE"
# NOTE for "personal email" the JumpCloud user field "description" is used
SELF_ID="CE"

### Include secret id (employee ID) ###
# Default setting is false
# Set to true to add "secret word" to user self identification screen
# This is recommended if "active" JumpCloud users will be enrolled
# NOTE for "secret word" the JumpCloud user field "employeeID" is used
# Ex: DELETE_ENROLLMENT_USERS=true
SELF_SECRET=false

### Password Update Settings ###
# This setting defines if active users will be forced to update their passwords
# Pending users will always be required to set a password during enrollment
# Default setting is false
# Update the SELF_ID SELF_PASSWD to modify this setting
# Ex: SELF_PASSWD=true
SELF_PASSWD=false

#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# END General Settings                                                         ~
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```

#### Variable Definitions

- `admin="false"`

This variable defines how users will be created through the zero-touch workflow. There are two possible values `admin="false"` (default) creates the user as a standard user. `admin="true"` creates users as admin users. This variable is a string as it is passed into a curl request as such during enrollment.

- `minlength=8`

This variable defines the minimum password length that a user can set during enrollment. Set this to match your [JumpCloud password complexity settings](https://support.jumpcloud.com/support/s/article/security-settings1).

- `YOUR_CONNECT_KEY=""`

Enter the connect key from your JumpCloud tenant. This can be found within the "Systems" tab by clicking the green plus and selecting Windows or Mac.

- `ENCRYPTED_KEY=""`

The `EncryptKey()` function must be used to create the **ENCRYPTED_KEY** variable. The `EncryptedKey()` function should be run on a MacOS system, to ensure the version of openssl is the same as target systems.

```SH
function EncryptKey() {
    # Usage: EncryptKey "API_KEY" "DECRYPT_USER_UID" "ORG_ID"
    local ENCRYPTION_KEY=${2}${3}
    local ENCRYPTED_KEY=$(echo "${1}" | /usr/bin/openssl enc -e -base64 -A -aes-128-ctr -md md5 -nopad -nosalt -k ${ENCRYPTION_KEY})
    echo "Encrypted key: ${ENCRYPTED_KEY}"
}
```

Three parameters are used to create this encrypted string.

1. JumpCloud API key

   - Need help finding your JumpCloud API key? See KB:[Obtaining Your API Key](https://support.jumpcloud.com/customer/en/portal/articles/2429680-jumpcloud-apis#configuration)
   - [MTP Administrators](https://support.jumpcloud.com/support/s/article/using-the-jumpcloud-multi-tenant-portal) should use an administrator API key tied to the JumpCloud org in which they are configuring the MDM-Prestage-User-Enrollment workflow. MTP Administrators and API keys can connect to any JumpCloud Organization under which the MTP administrator has control. To configure an administrator account and API key for an individual organization, navigate to the individual JumpCloud organization from the MTP dashboard and [create a new administrator account](https://support.jumpcloud.com/support/s/article/managing-jumpcloud-administrator-accounts1-2019-08-21-10-36-47) within that organization.

2. UID of **Decryption User** created in [Step 2](Step-2-Configure-JumpCloud))

   - To find the UID of the **Decryption User** expand the "User Security Settings and Permissions" and find this value under "Unix UID"

![UID Image](./images/Decryption_User_UID_Circled.png?raw=true)

3. JumpCloud Organization ID

   - The JumpCloud Organization ID can be found under the "Settings"-> "General" pane in the JumpCloud admin console.

![Organization ID Image](./images/Org_ID_Circled.png?raw=true)

Use the `EncryptKey()` function to generate the **ENCRYPTED_KEY** variable using these three parameters. The default version of openssl located at /usr/bin/openssl must be used to generate the encryption key. This is the same version of openssl that brand new macOS systems as of 10.15.5 are currently shipped with.

Usage: EncryptKey "API_KEY" "DECRYPT_USER_UID" "ORG_ID"

Example:

```SH
#!/bin/bash
function EncryptKey() {
    # Usage: EncryptKey "API_KEY" "DECRYPT_USER_UID" "ORG_ID"
    local ENCRYPTION_KEY=${2}${3}
    local ENCRYPTED_KEY=$(echo "${1}" | /usr/bin/openssl enc -e -base64 -A -aes-128-ctr -md md5 -nopad -nosalt -k ${ENCRYPTION_KEY})
    echo "Encrypted key: ${ENCRYPTED_KEY}"
}

EncryptKey c57c341a4a38f132019770f1689bbe7530bdfef3 8675309 59664bf31254e1cc14e82117
```

Running the code block above would return the following output:

`Encrypted key: 43H/pQGRJ5Uut5R3wagbPSS/I2cATai4dUCnqsimkFQ6OvqnFerp9l8=`

Copy the output string into the **ENCRYPTED_KEY** variable:

The `DecryptKey()` function can be used to validate that the encryption worked correctly.

Usage: DecryptKey "ENCRYPTED_KEY" "DECRYPT_USER_UID" "ORG_ID"

Example:

```SH
function DecryptKey() {
    # Usage: DecryptKey "ENCRYPTED_KEY" "DECRYPT_USER_UID" "ORG_ID"
    echo "${1}" | /usr/bin/openssl enc -d -base64 -aes-128-ctr -md md5 -nopad -A -nosalt -k "${2}${3}"
}

DecryptKey 43H/pQGRJ5Uut5R3wagbPSS/I2cATai4dUCnqsimkFQ6OvqnFerp9l8= 8675309 59664bf31254e1cc14e82117

c57c341a4a38f132019770f1689bbe7530bdfef3
```

- `DECRYPT_USER=""`

Enter the username (case sensitive) of the **Decryption User** created in [Step 2](Step-2-Configure-JumpCloud)

- `DEP_ENROLLMENT_GROUP_ID=""`

Enter the JumpCloud ID value of the **DEP Enrollment System Group**

- `DEP_POST_ENROLLMENT_GROUP_ID=""`

Enter the JumpCloud ID value of the **DEP Post Enrollment System Group**

- `WELCOME_TITLE=""`

Enter a welcome title that will launch when DEPNotify launches.

- `WELCOME_TEXT=""`

Enter welcome text that will load when DEPNotify launches.

Use \n for line breaks.

- `DELETE_ENROLLMENT_USERS=true`

A Boolean variable that by default is set to true. This variable controls if the `DECRYPT_USER` and `ENROLLMENT_USER` accounts are deleted from the system at the end of the flow. It is recommend to leave this variable set to True to ensure that these users are removed. Note, these users are removed from the device using a JumpCloud Command. During enrollment a command is created, triggered and removed after execution. For each system which undergoes enrollment a command titled: MDM Prestage User Enrollment: ${systemID} will trigger and delete the `DECRYPT_USER` and `ENROLLMENT_USER` accounts. This process is executed from a separate command rather than a the daemon to circumvent an issue with removing what the daemon thinks is the last secure token user on a device.

![Post Install User Delete Command](./images/post_enroll_userDelCmd.png?raw=true)

- `ENROLLMENT_USER=""`

The username of the MDM enrollment user pushed down to the machine.

Examples of populated variables are listed below:

```SH
################################################################################
# General Settings - POPULATE THE BELOW VARIABLES                              #
################################################################################

### Bind user as admin or standard user ###
# Admin user: admin="true"
# Standard user: admin="false"
admin="false"

### Minimum password length ###
minlength=8

### JumpCloud Connect Key ###
YOUR_CONNECT_KEY="b5a0d92cfe32096feb67e30528a5facd72fb4529"

### Encrypted API Key ###
## Use below SCRIPT FUNCTION: EncryptKey to encrypt key 503 UID used
ENCRYPTED_KEY="43H/pQGRJ5Uut5R3wagbPSS/I2cATai4dUCnqsimkFQ6OvqnFerp9l8="

### Username of the JumpCloud user whose UID is used for decryption ###
DECRYPT_USER="it.service"

### JumpCloud System Group ID For DEP Enrollment ###
DEP_ENROLLMENT_GROUP_ID="5d0a48cc1f247527b2f92266"

### JumpCloud System Group ID For DEP POST Enrollment ###
DEP_POST_ENROLLMENT_GROUP_ID="5d0a48fz45886d39c9dba975"

### DEPNotify Welcome Window Title ###
WELCOME_TITLE="Welcome to Azzipa.\n Where we make backwards pizzas."

### DEPNotify Welcome Window Text use \n for line breaks ###
WELCOME_TEXT="Sit back and relax as your computer configures itself for you. \n\n After configuration settings download you will be asked to activate your account and set a password!"

### Boolean to delete the enrollment user set through MDM ###
DELETE_ENROLLMENT_USERS=true

### Username of the enrollment user account configured in the MDM.
### This account will be deleted if the above boolean is set to true.
ENROLLMENT_USER="Welcome"

### NTP server, set to time.apple.com by default, Ensure time is correct ###
NTP_SERVER="time.apple.com"

### Daemon Variable
DAEMON="com.jumpcloud.prestage.plist"

### User self identification parameter
# Update the SELF_ID variable with one of the below options to change the default option (Company Email)
# Company Email (default): SELF_ID="CE"
# lastname: SELF_ID="LN"
# personal email: SELF_ID="PE"
# NOTE for "personal email" the JumpCloud user field "description" is used
SELF_ID="CE"

### Include secret id (employee ID) ###
# Default setting is false
# Set to true to add "secret word" to user self identification screen
# This is recommended if "active" JumpCloud users will be enrolled
# NOTE for "secret word" the JumpCloud user field "employeeID" is used
# Ex: DELETE_ENROLLMENT_USERS=true
SELF_SECRET=false

### Password Update Settings ###
# This setting defines if active users will be forced to update their passwords
# Pending users will always be required to set a password during enrollment
# Default setting is false
# Update the SELF_ID SELF_PASSWD to modify this setting
# Ex: SELF_PASSWD=true
SELF_PASSWD=false

#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# END General Settings                                                         ~
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```
