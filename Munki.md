:bulb: &nbsp; _Note: Requires the [Munki tools](https://github.com/munki/munki) to be installed on the Mac running AutoPkgr._

To configure AutoPkgr to add updates directly into your Munki repository, follow these steps:

1. Click on the __Integrations__ tab.
1. If Munki tools are not already installed, click on the __Install Munki tools__ button. Enter your password if prompted.
1. Click on the __Configure Munki tools...__ button, click __Choose__, and browse to your munki_repo (which can be on a mounted volume).

    ![Munki repo](https://github.com/lindegroup/autopkgr/raw/master/doc-images/integration_munki.png)

1. Click __Save and Close__.

You'll also want to make sure you have `.munki` recipes selected for each app you want to import. Once the new versions of apps appear in your Munki repo, you can add them to the appropriate catalogs and manifests to deploy them.

Once you have your `.munki` recipes selected, make sure to add MakeCatalogs.munki to your recipe list. MakeCatalogs is a special recipe that rebuilds your Munki catalogs after any items are imported.

Since the introduction of [recipe trust information](https://github.com/autopkg/autopkg/wiki/Autopkg-and-recipe-parent-trust-info) in AutoPkg 1.0, we recommend that you create an override of MakeCatalogs instead of running the recipe itself. To do this, follow these steps:

1. Filter the recipe list for `MakeCatalogs`.
1. Right-click on the recipe shown, and choose __Create Override__.

    ![MakeCatalogs Override](https://github.com/lindegroup/autopkgr/raw/master/doc-images/makecatalogs_override.png)

1. That's it! You only need to create that override once. AutoPkgr will automatically add the MakeCatalogs.munki recipe to the end of your recipe list and keep it there. You do not have to check the box to include the MakeCatalogs.munki in your schedule. It will be included automatically.
