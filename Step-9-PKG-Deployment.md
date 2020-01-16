## Configuring the PKG for MDM deployment

The following instructions are specific to SimpleMDM. MDMs that support enrollment profiles with package payloads should allow the configuration of the following options.

- Uploading PKG

Upload the PKG to the MDM

![PKG Upload](./images/simple_mdm_pkg1.png?raw=true)

- PKG Settings

Ensure the PKG is configured for "Device Level Installation". By setting the PKG to "Device Level Installation" the PKG will install as soon as a device enrolls into MDM.

![Device Level](./images/simple_device_level_install.png?raw=true)

- PKG Scoping

Scope the PKG to auto deploy to the machines you wish to configure for zero-touch configuration.