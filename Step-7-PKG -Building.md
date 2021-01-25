## Create a PKG

The following steps are used to create and sign the deployment .pkg file. The files referenced in previous steps are added to the package project. In the example below the .pkg file is built with [WhiteBox Packages](http://s.sudre.free.fr/Software/Packages/about.html).

Open WhiteBox Packages to create a new project folder. Create a distribution style project.

![project style](./images/whitebox_project.png?raw=true)

Name, optionally change the directory and create the project

![project name](./images/whitebox_name.png)

Click the package name in the left column and optionally change the default identifier and version number.

![project package settings](./images/whitebox_package_settings.png)

Within the Payload tab, copy the modified com.jumpcloud.prestage.plist daemon into the LaunchDaemons directory. Copy the jumpcloud_bootstrap_template.sh file into /var/tmp/. To create the /var/ and /tmp/ directories, click the root "/" directory and select "new folder". The payload should look similar to the example below:

![project payload](./images/whitebox_payload.png)

Within the scripts tab, drag the modified postinstall.sh file into the Post-installation script field box.

![project scripts](./images/whitebox_scripts.png)

Open Preferences and select the building tab.

![project preferences](./images/whitebox_prefs.png)

Click the project title in the left column and select the menu option Project > Set Certificate

![project sign](./images/whitebox_sign.png)

***Note*** M1 Macs require that packages be built to support the "arm64" host architecture. Update the package to support this architecture by changing the "hostArchitecture" field under package options like below. Unless specifically deploying to M1 systems, specify "x86_64, arm64" like the screenshot below.

![hostArchitecture](./images/hostArchitectures.png)

Build the project under the Build menu > Build.

![project build](./images/whitebox_build.png)

Need packaging help? See: [WhiteBox Packages documentation](http://s.sudre.free.fr/Software/documentation/Packages/en_2017/index.html)

Need signing help? See [Package signing](https://developer.apple.com/developer-id/)
