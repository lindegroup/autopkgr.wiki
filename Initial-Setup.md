## Requirements

AutoPkgr requires macOS 11 or higher. If you plan on integrating with Munki, Jamf Pro, SimpleMDM, or other tools, additional requirements may apply. (See the [Integrations](#integrations) section for details.)

AutoPkgr on macOS no longer requires AutoPkg to be installed first. However, you can get the latest AutoPkg release [here](https://github.com/autopkg/autopkg/releases/latest).

If you plan to use AutoPkgr's scheduling and notification features, we recommend choosing a Mac that is always on and remotely accessible.

## Installing AutoPkgr

1. Download the [latest release of AutoPkgr](https://github.com/lindegroup/autopkgr/releases/latest).
1. Drag the AutoPkgr app to your Applications folder, and launch it.

## Using AutoPkgr to install Git and update AutoPkg

1.  Launch the AutoPkgr app.
1.  On first launch, you'll see the configuration window:

<img width="769" height="622" alt="Screenshot 2026-06-04 at 2 50 50 PM" src="https://github.com/user-attachments/assets/6f27fc01-e2ac-4421-b276-5c8c1a562c47" />

1. If you see a blank window instead, you must manually install AutoPkg. Download the latest installer from the [AutoPkg releases page](https://github.com/autopkg/autopkg/releases) and install the package.
1.  Click the button to __Update AutoPkg__ if the current version is not already installed.
1.  Click the button to __Install Git__ if it's not already installed.
1.  If you go to another tab before installing AutoPkg and Git, you will see a message to install them.

<img width="769" height="622" alt="Screenshot 2026-06-04 at 2 51 42 PM" src="https://github.com/user-attachments/assets/629d08e6-c8cd-466b-9889-b1619a3e2638" />

__NOTE__: AutoPkgr installs the latest release of Git packaged from [timcharper/git_osx_installer](https://github.com/timcharper/git_osx_installer/releases/latest). However, you can instead choose to install a newer version of Git using an alternate method (e.g. [Homebrew](http://brew.sh/)). AutoPkgr will use your pre-installed Git, if one is present.

## Run a test recipe

1. Switch to the __Repos & Recipes__ tab and check the first repo in the list, autopkg/recipes.

1. Right-click on __GoogleChrome.pkg__ and choose __Run This Recipe Only__.

    When the run finishes, you may see an error about "Missing trust info." This is normal, and you can dismiss it for now.

1. Switch to the __Integration__ tab and click the __Open In Finder__ button corresponding to the AutoPkg Cache folder.

1. Browse into your Google Chrome recipe cache and find the newly created pkg file. Voila!
