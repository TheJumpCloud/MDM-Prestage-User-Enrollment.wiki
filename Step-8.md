# Step 8 - Configuring MDM PreStage Settings

- User Settings

In the MDM DEP Apple PreStage settings configure the MDM to not prompt the user to create an account by setting the value of "Prompt user to create" to **"No Account"**.

- Enrollment User

In the MDM DEP Apple PreStage settings enable the MDM to "Automatically create an administrator account" and specify the `Short name` of the username and the `Full name` of the first and last name of the **Enrollment User** configured in [Step 3](#step-3---configuring-the-jumpcloud-tenant-for-dep-zero-touch). Ensure that the password set for this account is also the same password specified for the **Enrollment User** account configured in [Step 3](#step-3---configuring-the-jumpcloud-tenant-for-dep-zero-touch)

Example:

![Simple Settings](./images/mdm_enrollment_user.png?raw=true)