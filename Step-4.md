# Step 4 - Selecting a User Experience

Configure the user experience that users will use to self identify their accounts during enrollment by setting the three variables at the end of the "General Settings" code block.

The three variables below are used to drive the user experience to their configured values.

```bash
SELF_ID="CE"
SELF_SECRET=false
SELF_PASSWD=false
```

The `SELF_ID` variable may be set to:

`SELF_ID="CE"` to prompt users to enter their company email (default setting)

`SELF_ID="PE"` to prompt users to enter their personal email. JumpCloud does not have a "personal email" attribute so in this case the JumpCloud user "description" field is used for this lookup. Populate the description field of all JumpCloud users enrolling into zero-touch with their personal email address to use this option.

`SELF_ID="LN"` to prompt users to enter their last name

The `SELF_SECRET` variable may be set to either `true` or `false`. If this variable is set to true, users will be prompted to enter a secret id during the enrollment workflow. If set to false, users will **not** be prompted to enter a secret id.

The `SELF_SECRET` variable dictates the user experience for active JumpCloud users. if set to `true`, existing users with JumpCloud passwords will be prompted to create a new password during the enrollment workflow. The default setting will not prompt existing JumpCloud users to enter a new password. Pending users without passwords in JumpCloud are always prompted to enter a password during the enrollment process.

By default the values are set to accept a user's company email address. Pending users will always be prompted to enter a password for their new account. Configuring the variables above give optionality for how users will activate their JumpCloud accounts through the DEPNotify registration window.

#### Example user experience without secret

The image below displays the default user experience, a user is prompted to enter their company email. The field referenced on the JumpCloud console is a user's email field. If a user enters an email of an existing or pending JumpCloud user the DEPNotify window will allow that user to authenticate as that user.

A SELF_ID variable set to "CE" and SELF_SECRET variable set to false should present the user with the following window during enrollment.

![pending_user_company_email](./images/pending_company_email.png?raw=true)

A SELF_ID variable set to "PE" and SELF_SECRET variable set to false should present the user with the following window during enrollment.

![pending_user_personal_email](./images/personal_email.png?raw=true)

There is no defined field for "personal email" in JumpCloud so the "description" field is used to lookup and locate a user by personal email. The "Description" field for users must be populated with a value for this workflow to succeed.

#### Example user experience with secret

The image below displays another user experience, a user is prompted for their company email and a secret word. The input fields "Company Email" is used to query the "EMAIL" attribute for existing JumpCloud users. The input field "Secret" is used to query the "employeeIdentifier" attribute. The "employeeIdentifier" field for users must be populated with a value for this workflow to succeed. The "employeeIdentifier" attribute is required to be unique per user. This user experience can be used to activate **Pending** or **Active** JumpCloud users.

Pending users are users who have not set a password. Active users are users who have already set a password. A "secret" is required for these workflows. This "secret" is a value that is populated for the JumpCloud "employeeIdentifier" field of the user by the admin and provided to employees prior to zero-touch DEP enrollment. The secret secures the enrollment and provides an additional factor of verification to activate or update the JumpCloud account.

The default configuration will prompt pending users to enter a new password, active users are not required to set a password.

![pending_or_active_user_company_email_and_secret](./images/company_secret.png?raw=true)

The user experience can be modified to accept a personal email address. The input fields "Personal Email" is used to query the "Description" attribute for existing JumpCloud users. The input field "Secret" is used to query the "employeeIdentifier" attribute. The "employeeIdentifier" field for users must be populated with a value for this workflow to succeed. The "employeeIdentifier" attribute is required to be unique per user.

![pending_or_active_user_personal_email_and_secret](./images/personal_email_secret.png?raw=true)

Alternatively the input fields "Last Name" can used to query the "lastname" attribute for existing JumpCloud users. The input field "Secret" is used to query the "employeeIdentifier" attribute. The "employeeIdentifier" field for users must be populated with a value for this workflow to succeed. The "employeeIdentifier" attribute is required to be unique per user.

![pending_or_active_user_last_name_and_secret](./images/lastname_secret.png?raw=true)