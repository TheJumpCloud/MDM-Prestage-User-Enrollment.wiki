## Step 10 - Creating a Privacy Preference Policy

Create the below "Privacy Preference" profile. This will allow the osascript to run which prompts users to input a secure password. Or download the [JAMF profile](https://github.com/TheJumpCloud/MDM-Prestage-User-Enrollment/blob/master/tcc-bash.mobileconfig) if deploying over JAMF Pro.

**Identifier type:** path

**Identifier:**/bin/bash

**Code requirement:** identifier "com.apple.bash" and anchor apple

**Static code validation:** No

Apple Event Targets

**Identifier Type:** bundle ID

**Identifier:** com.apple.systemevents

**Code Requirement:** identifier "com.apple.systemevents" and anchor apple

**Access:** Allow

![Privacy P](./images/privacy_preference.png?raw=true)