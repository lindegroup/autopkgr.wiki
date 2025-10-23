## Step 1: Check for simple errors

- __Blank screen on launch__

    If AutoPkgr launches and the window appears blank, check that you have installed [AutoPkg](https://github.com/autopkg/autopkg/releases/latest) first. AutoPkgr requires AutoPkg to be installed first on macOS 12.3 and higher.

- __Missing parent recipes__

    If the recipe you're trying to run has a ⚠️ icon next to it, the most likely problem is that its parent recipe is missing.

    ![Recipe missing parent](https://github.com/lindegroup/autopkgr/raw/master/doc-images/recipe_missing_parent.png)

    Right-click on the recipe to view the identifier of the parent recipe.

    ![View parent recipe identifier](https://github.com/lindegroup/autopkgr/raw/master/doc-images/recipe_view_parent.png)

    You don't need to add the parent recipe itself to your list, but you _do_ need to make sure that the repository that the parent recipe belongs to is checked in the repo list.

- __Missing yaml recipes__

    AutoPkg 2.3+ supports recipes in yaml format, but **AutoPkgr does not support or display yaml recipes**. We recommend creating plist-formatted overrides using the `autopkg make-override` command for any yaml recipes you wish to run. Those plist overrides will appear in AutoPkgr at next launch.

- __Missing or invalid recipe trust info__

    Since AutoPkg 1.0, you may be seeing warnings like this appear in your notifications:

    > WARNING: MakeCatalogs.munki is missing trust info and FAIL_RECIPES_WITHOUT_TRUST_INFO is not set. Proceeding...

    In order to prevent these errors, we recommend two things:

    - Create and use recipe overrides instead of the actual recipes themselves. See the [Creating/editing recipe overrides](#creatingediting-recipe-overrides) section for instructions on how to do this.
    - If these overrides were created before updating to AutoPkg 1.0, you'll need to use `autopkg update-trust-info` to add trust information to them. See [this page](https://github.com/autopkg/autopkg/wiki/Autopkg-and-recipe-parent-trust-info) on the AutoPkg wiki for details.

- __Out of date components__

    Quit and relaunch AutoPkgr to check for new versions of installed components, including AutoPkg, Git, and AutoPkgr itself. We recommend updating to the latest version of these tools as a first step when troubleshooting.

- __Temporarily broken recipes__

    Because software manufacturers frequently change their feeds, recipes that used to work sometimes stop working. Wait a day or so, then update your repos and try running the recipe again. Also see the troubleshooting steps [here](https://github.com/autopkg/autopkg/wiki/FAQ#this-recipe-used-to-work-but-now-it-doesnt-what-should-i-try).

- __AutoPkg is already running__

    If you get an error that says "A scheduled AutoPkg run may be running in the background," try running this command in the Terminal:

        ps ax | grep python | grep autopkg

    This should reveal the process information for active AutoPkg runs. If it's appropriate to do so, you can then terminate the process(es) by using `kill` or `killall`.

## Step 2: Is it really AutoPkgr?

If you've eliminated the simple errors above, but AutoPkgr still doesn't do what you expect, the next step is to run your recipes directly using `autopkg` in Terminal. The following command has been helpful for us when troubleshooting. (Triple-click to select the entire line for copying.)

```
/usr/local/bin/autopkg run --recipe-list ~/Library/Application\ Support/AutoPkgr/recipe_list.txt --report-plist /tmp/autopkg-report.xml
```

If the issue repeats itself there, it's likely that the problem is with an AutoPkg recipe or repository, not with AutoPkgr. See if you can see which recipe is failing based on the output of the command above. (Information on troubleshooting individual AutoPkg recipes is [available on the AutoPkg wiki](https://github.com/autopkg/autopkg/wiki/FAQ#this-recipe-used-to-work-but-now-it-doesnt-what-should-i-try).)

For problems with email notifications, try sending an email using the same SMTP settings in another email client app.

## Step 3: Check the logs

AutoPkgr outputs log information to the standard /var/log/system.log file.

If you've determined the issue is with AutoPkgr and not a specific recipe or repo, you may find it useful to enable AutoPkgr's verbose logging feature. To do that, click the AutoPkgr icon in the menu bar (![Menu bar icon](https://github.com/lindegroup/autopkgr/raw/master/doc-images/menulet.png)). Then select __Verbose Logs__.

If you enable Verbose Logs for AutoPkgr, you may also want to enable the __Verbose AutoPkg Run__ option. You can find this option in __Folders & Integration > Configure AutoPkg__.

Once you've set the verbosity as desired, you'll want to view the logs.

In OS X 10.9 through 10.11, it's as simple as entering "AutoPkgr" into the filter field of the Console app:

![Console in El Cap](https://github.com/lindegroup/autopkgr/raw/master/doc-images/console_logs.png)

In macOS 10.12, we recommend filtering for the "AutoPkgr" process:

![Console in Sierra](https://github.com/lindegroup/autopkgr/raw/master/doc-images/console_sierra1.png)

If you like, you can save this filter for future reference:

1. Click the __Save__ button.

    ![Save filter in Sierra](https://github.com/lindegroup/autopkgr/raw/master/doc-images/console_sierra2.png)

2. Type a name for the saved filter. Perhaps "AutoPkgr." Click __Save__.

    ![Save filter in Sierra](https://github.com/lindegroup/autopkgr/raw/master/doc-images/console_sierra3.png)

3. From now on, simply click on the __AutoPkgr__ saved search in the toolbar to see AutoPkgr's log events.

    ![Save filter in Sierra](https://github.com/lindegroup/autopkgr/raw/master/doc-images/console_sierra4.png)

If you prefer to view the log output in Terminal instead of Console, you could use this command in OS X 10.9 through 10.11:

    tail -f /var/log/system.log | grep "AutoPkgr"

Or this command in macOS 10.12 or higher:

    log stream --style syslog --process "AutoPkgr" --type log

Make sure to run the above commands _before_ you start AutoPkgr, because it will show you live output, not historical log entries.

## Step 4: Reach out for help

If you're still stuck, you may want to post a message (and relevant sections of the Console logs, after removing any sensitive information) to our [Google Group](https://groups.google.com/forum/#!forum/autopkgr-discuss). And if it's a reproducible bug, please do submit an [issue](https://github.com/lindegroup/autopkgr/issues) on GitHub. We do our best to investigate bug reports and release fixes.

We also welcome feature requests on GitHub! Some of our best features have come from community suggestions.
