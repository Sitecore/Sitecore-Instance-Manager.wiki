[← Troubleshooting](Troubleshooting)

# Known Issue - Automatic upgrade to SIM 1.6 is not supported 

**Description:**
Build target platform for ```SIM.Tool``` project was changed from 'x86' to 'AnyCPU(msil)'. Due to this modification, the application cannot be upgraded automatically using ClickOnce deployment technology.

The following error may appear:
```
ERROR DETAILS
	Following errors were detected during this operation.
	* [1/21/2020 1:31:18 PM] System.Deployment.Application.DeploymentException (SubscriptionState)
		- The deployment identity does not match the subscription.
		- Source: System.Deployment
		- Stack trace:
			at System.Deployment.Application.SubscriptionStore.CheckUpdateInManifest(SubscriptionState subState, Uri updateCodebaseUri, AssemblyManifest deployment, Version currentVersion, Boolean& bUpdateInPKTGroup)

```

**Solution:**
1. Uninstall the previous version of SIM from your system using ```Control Panel -> Uninstall or change a program``` dialog
2. Install SIM 1.6 using the [link](http://dl.sitecore.net/updater/sim/v2/index.html)