## Requirements

First, identify a Mac you'd like to install AutoPkgr on.

AutoPkgr requires Mac OS X 10.8 or higher. If you plan on integrating with Munki, Jamf Pro, or other tools, additional requirements may apply. (See the [Integrations](#integrations) section for details.)

If you plan to use AutoPkgr's scheduling and notification features, we recommend choosing a Mac that is always on and remotely accessible.

## Installing AutoPkgr

1. Download the [latest release of AutoPkgr](https://github.com/lindegroup/autopkgr/releases/latest).
1. Drag the AutoPkgr app to your Applications folder, and launch it.

## Using AutoPkgr to install AutoPkg and Git

1.  Launch the AutoPkgr app.
1.  On first launch, you'll see the configuration window:
    ![Install](https://github.com/lindegroup/autopkgr/raw/master/doc-images/config_tab1.png)
1.  Click the button to __Install AutoPkg__ if it's not already installed.
1.  Click the button to __Install Git__ if it's not already installed.

__NOTE__: AutoPkgr installs the latest release of Git packaged from [timcharper/git_osx_installer](https://github.com/timcharper/git_osx_installer/releases/latest). However, you can instead choose to install a newer version of Git using an alternate method (e.g. [Homebrew](http://brew.sh/)). AutoPkgr will use your pre-installed Git, if one is present.

## Run a test recipe

1. Switch to the __Repos & Recipes__ tab and check the first repo in the list, autopkg/recipes.

1. Right-click on __GoogleChrome.pkg__ and choose __Run This Recipe Only__.

    When the run finishes, you may see an error about "Missing trust info." This is normal, and you can dismiss it for now.

1. Switch to the __Folders & Integration__ tab and click the __Open In Finder__ button corresponding to the AutoPkg Cache folder.

1. Browse into your Google Chrome recipe cache and find the newly created pkg file. Voila!
