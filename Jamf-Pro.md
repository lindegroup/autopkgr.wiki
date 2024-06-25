To configure AutoPkgr to into Jamf Pro with [JamfUploader](https://github.com/grahampugh/jamf-upload), follow these steps:

1. Create a static computer group in Jamf Pro called __Testing__. Add one or more test computers to the group.
1. Create an account in Jamf Pro with __Create__, __Read__, and __Update__ access to the following objects:
    - __Jamf Pro Server Objects:__
    - __Categories__
    - __Dock Items__
    - __Computer Extension Attributes__
    - __File Share Distribution Points__ (only needs Read access)
    - __Packages__
    - __Patch Management Software Titles__
    - __Patch Policies__
    - __Policies__
    - __Scripts__
    - __Smart Computer Groups__
    - __Static Computer Groups__
    - __Jamf Pro Server Settings:__
    - __Cloud Distribution Point (only needs "Read")__

1. Open AutoPkgr and go to the __Integrations__ tab.
1. Click the __Install JamfUploader__ button. 
1. Click on __Configure JamfUploader__.
1. Enter your Jamf Pro URL, API username, and API password. 
1. For Jamf Cloud, add the CDP distribution point. If using a local distribution point, enter the read/write password for each distribution point.
1. Click __Save and Close__. AutoPkgr 1.6.1 removes the Connect button from the integration as it is deprecated and no longer necessary. Simply select Save and Close to save your URL, credentials, and CDP to start autopkg-ing with JamfUploader!
1. **Friendly PSA for AutoPkgr and Jamf Pro v11.5 and above:** You do not need to enable basic authentication in Jamf Pro in order for AutoPkgr to work with JamfUploader. In the JamfUploader Integration pane, just click **Save and Close**. JamfUploader still works with AutoPkgr in Jamf Pro v11.5 and above. This has been tested and still works as expected.
1. If you have SSO configured with an IdP in Jamf Pro, and you are prompted to redirect to an IdP-suggested redirect URL, simply select **Ignore**. Even if you have SSO configured in Jamf Pro, all you need is your base Jamf Pro URL, e.g. `https://*.jamfcloud.com`. 

You'll also want to make sure you have a few `.jamf` recipes selected. AutoPkgr will automatically add the "official" [grahampugh-recipes](https://github.com/autopkg/grahampugh-recipes) repo so you'll have a few to choose from right away.

When a `.jamf` recipe runs, the package is uploaded to your distribution points. Due to the fact that JamfUploader is so modular, a `.jamf` recipe _may also do many other things_ such as update or create a Category, Dock Item, Computer Extension Attribute, Patch Management Software Title (update only), Patch Policy, Script, Smart Computer Group, Static Computer Group, and much more! The functionality depends entirely on the recipe you use, and which JamfUploader processors the recipe contains. 

For more information about JamfUploader processors, please review the [JamfUploader Wiki](https://github.com/grahampugh/jamf-upload/wiki).

### Templates

- AutoPkgr has new notification templates for JamfUploader processors with Slack, Teams, Google Chat, and email! If your recipe uses one of the following processors, AutoPkgr will notify you with the `summary_result` of each.
  - jamfcategoryuploader
  - jamfcomputergroupuploader
  - jamfdockitemuploader
  - jamfextensionattributeuploader
  - jamfpackageuploader
  - jamfpatchuploader
  - jamfpolicyuploader
  - jamfscriptuploader


