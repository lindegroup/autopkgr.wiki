:bulb: &nbsp; _Note: Requires the [Munki tools](https://github.com/munki/munki) to be installed on the Mac running AutoPkgr._

## Installing the SimpleMDM Munki repo plugin
1. Install AutoPkg and Git from the **Install** tab.
1. Install Munki from the **Integrations** tab.
1. Install the **SimpleMDM plugin** from the **Integrations** tab.
1. If you would like to store the key in the configuration file that was installed with the plugin at `/usr/local/simplemdm/munki-plugin/config.plist`, you can save it with AutoPkgr. Please Note: When saving the key with AutoPkgr, AutoPkgr automatically sets the permissions on this file so that it is restricted to the user account that configured the key. 
1. Select **Configure SimpleMDM plugin**, select **Save key**, enter your SimpleMDM API key into the `SimpleMDM API key` field and select **Save and Close**. 
1. Alternatively, you can edit this file manually. When editing [manually](https://github.com/SimpleMDM/munki-plugin#configuration-file), please ensure the permissions on this file are restricted,  while allowing AutoPkg/AutoPkgr to access the repo plugin. 
1. For more information about the SimpleMDM Munki repo plugin, please review the [README](https://github.com/SimpleMDM/munki-plugin/blob/main/README.md).

## Configuring munkiimport and manifestutil
Before using either of these tools, they must be configured by running `/usr/local/munki/munkiimport --configure` or `/usr/local/munki/manifestutil --configure`. Keep all settings default except the following:
1. Set repo url to `""` or some other blank value, as it is unused.
1. Set the repo plugin to `SimpleMDMRepo`

## Configuring AutoPkg
Before using AutoPkg or AutoPkgr, you must configure the `MUNKI_REPO` key in the AutoPkg preferences by running `defaults write com.github.autopkg MUNKI_REPO ""`. Keep all settings default except the following:
* Set repo url to `""` or some other blank value, as it is unused.

## Using AutoPkg Recipe Overrides with AutoPkgr + SimpleMDM
Any .munki recipe is supported. You can use a text editor to add the following keys to your .munki recipe overrides for ease of use and automated runs to SimpleMDM. Be sure to include extract_icon if you’d like the icon uploaded to SimpleMDM, where available. This allows you to use AutoPkgr to schedule recipe runs with greater ease of use in the **Schedule** tab, or run recipe overrides by selecting **Run Recipes** or **Run Selected Recipe Only**:
                `<key>MUNKI_REPO</key>`
 		`<string>""</string>`
 		`<key>MUNKI_REPO_PLUGIN</key>`
 		`<string>SimpleMDMRepo</string>`
 		`<key>extract_icon</key>`
 		`<true/>`

## Using AutoPkg with SimpleMDM
Alternatively, you can run a recipe override of your favorite recipe via the autopkg command line tool, e.g. GoogleChrome.munki recipe. Please Note: Running MakeCatalogs.munki is not necessary. See “Using Makecatalogs” below for more information.
`/usr/local/bin/autopkg run -v GoogleChrome-override.munki`

For scheduled recipe runs with AutoPkgr, it is recommended to add the keys to your recipe overrides. However, if you choose not to add the suggested keys to your override, you can still run them manually via AutoPkg with the following keys:
`/usr/local/bin/autopkg run -v GoogleChrome-override.munki -k MUNKI_REPO_PLUGIN="SimpleMDMRepo" -k MUNKI_REPO="" -k extract_icon=True`

## Using Makecatalogs
MakeCatalogs is a special recipe that rebuilds your Munki catalogs after any items are imported. Running MakeCatalogs.munki is not necessary with SimpleMDM.

Attention Munki Users: AutoPkgr will once again automatically add the MakeCatalogs.munki recipe to the end of your recipe list and keep it there. You do not have to check the box to include the MakeCatalogs.munki in your schedule. It will be included automatically. Since the introduction of recipe trust information in AutoPkg 1.0, we recommend that you create an override of MakeCatalogs.munki, instead of running the recipe itself. To do this, follow these steps:
1. Filter the recipe list for `MakeCatalogs`.
1. Right-click on the recipe shown, and choose **Create Override**.
1. That's it! You only need to create that override once. AutoPkgr will automatically add the MakeCatalogs.munki recipe to the end of your recipe list and keep it there. You do not have to check the box to include the MakeCatalogs.munki in your schedule. It will be included automatically.