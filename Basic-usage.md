## Basic usage

1.  Launch the AutoPkgr app.

1.  On first launch, you'll see the configuration window.

1.  Click the button to __Install AutoPkg__ if it's not already installed.

1.  Click the button to __Install Git__ if it's not already installed.

1.  Switch to the __Repos & Recipes__ tab.

1.  Select the repositories you'd like to subscribe to. We recommend adding the "default" repo to get you started.

    You can also add repositories manually using the "Add a repo URL manually" field.

1.  Select any recipes you wish to include in scheduled recipe runs.

    You can search for recipes using the "Search for a recipe on GitHub" field.

1.  Switch to the __Schedule__ tab.

1.  Set the schedule for automatically running recipes. Many people like to set this for once per day.

    :warning: &nbsp; Selecting "Update all repos before each AutoPkg run" exposes you to some risk, and isn't generally recommended unless you unconditionally trust the contributors to the repos you subscribe to.

1.  Switch to the __Notifications__ tab.

1.  Configure email, Slack, Teams, Google Chat, or HipChat notifications as desired.

That's it! AutoPkgr will now check for the latest app updates you specified, and when an update is available you'll receive a notification.