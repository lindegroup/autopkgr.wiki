⚠️ &nbsp; _LANrev integration is still in beta. We welcome [your feedback](https://github.com/lindegroup/autopkgr/issues/new)._

⚠️ &nbsp; If you previously used Tom Burgin's [AbsoluteManageExport](https://github.com/tburgin/AbsoluteManageExport) processor and .absolute recipes, please see the [LANrevImporter documentation](https://github.com/jbaker10/LANrevImporter/wiki/Switching-from-AbsoluteManageExport-to-LANrevImporter) for information about how to transition to LANrevImporter.

:bulb: &nbsp; _Notes and requirements for LANrev integration:_

- _LANrev version 6.5 or newer is required._
- _The LANrev Admin app should be installed in your Applications folder._
- _Launch LANrev Admin and connect the app to your LANrev server._
- _In order to run `.lanrev` recipes, your Mac needs to be logged in and the LANrev Admin app needs to be running._

To configure AutoPkgr to add updates directly into your LANrev server, follow these steps:

1. Click on the __Folders & Integration__ tab.
1. Click on the __Install LANrevImporter__ button. Enter your password when prompted.
1. Click on the __Configure LANrevImporter...__ button. Select the __Enable External SD Package Upload__ option if desired.

    ![LANrev Settings](https://github.com/lindegroup/autopkgr/raw/master/doc-images/integration_lanrev.png)

1. Click __Save and Close__.

You'll also want to make sure you have a few `.lanrev` recipes selected. There is no official repository for LANrev recipes yet, but if you add the [seansgm-recipes](https://github.com/autopkg/seansgm-recipes) repository, you'll see a few to get you started.
