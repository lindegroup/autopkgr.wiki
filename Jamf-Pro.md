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
1. Enter your Jamf Pro URL, API username, and API password. Do not click __Connect__, as this is deprecated and is not required for JamfUploader. If you click it and receive an authentication error, please feel free to ignore it. You _**do not**_ need to enable basic authentication in Jamf Pro in order to use AutoPkgr with JamfUpoader.
1. For Jamf Cloud, add the CDP distribution point. If using a local distribution point, enter the read/write password for each distribution point.
1. Click __Save and Close__.
You'll also want to make sure you have a few `.jamf` recipes selected. AutoPkgr will automatically add the "official" [grahampugh-recipes](https://github.com/autopkg/grahampugh-recipes) repo so you'll have a few to choose from right away.

When a `.jamf` recipe runs, the package is uploaded to your distribution points. Due to the fact that JamfUploader is so modular, a `.jamf` recipe _may also do many other things_ such as update or create a Category, Dock Item, Computer Extension Attribute, Patch Management Software Title (update only), Patch Policy, Script, Smart Computer Group, Static Computer Group, and much more! The functionality depends entirely on the recipe you use, and which JamfUploader processors the recipe contains. 

For more information about JamfUploader processors, please review the [JamfUploader Wiki](https://github.com/grahampugh/jamf-upload/wiki).

### Added

- AutoPkgr 1.6 adds integration for the great [JamfUploader](https://github.com/grahampugh/jamf-upload) by [@grahampugh](https://https://github.com/grahampugh).
- AutoPkgr 1.6 adds new notification templates for JamfUploader processors with Slack, Teams, Google Chat, and email! If your recipe uses one of the following processors, AutoPkgr will notify you with the `summary_result` of each.
  - jamfcategoryuploader
  - jamfcomputergroupuploader
  - jamfdockitemuploader
  - jamfextensionattributeuploader
  - jamfpackageuploader
  - jamfpatchuploader
  - jamfpolicyuploader
  - jamfscriptuploader


