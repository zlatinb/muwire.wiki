Windows installers, MacOS bundles and Linux AppImages can be built using the [muwire-pkg](https://github.com/zlatinb/muwire-pkg) project.  This document describes how to package MuWire for your Linux distribution of choice.

# Disabling updates
Since your distribution most likely has a package manager that manages updates, you want to disable the in-app update functionality.  Pass the following switch to the java runtime (not as an argument to MuWire):

`-DdisableUpdates=true`

# Customizing the setup wizard

The first time MuWire runs it will launch a setup wizard.  You can customize the default values of this wizard or disable it completely.

To disable the setup wizard, `touch $HOME/.MuWire/MuWire.properties`

To customize the wizard, you need to create a file with default wizard properties, then pass the following switch to the java virtual machine:

`-Dwizard.defaults=/absolute/path/to/wizard_defaults.properties`

The following property defaults can be customized in this manner:
```
# default location for downloaded files
downloadLocation=/some/absolute/path

# default location where to store incomplete files
incompleteLocation=/another/absolute/path

# I2P tunnel length and quantity
tunnelLength=3
tunnelQuantity=4

## Settings for external router

# Host where the I2P or I2Pd router is running
i2cpHost=127.0.0.1

# I2CP port of the router
i2cpPort=7654

## Settings for embedded router

# incoming and outgoing bandwidth in KB
inBw=512
outBw=256

# TCP & UDP router port
i2npTcpPort=<random integer>
i2npUdpPort=<random integer>
``` 

# Embedded or external router?

If the I2P or I2Pd router is already packaged for your distribution, you should go with an external router.  To my knowledge Debian and Arch do that.

Otherwise you can opt to use MuWire's embedded router.  Packaging that is a more involved process, to be documented shortly.