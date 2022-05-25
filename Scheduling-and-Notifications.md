In order for AutoPkg runs to happen automatically, use AutoPkgr to set a schedule.

1.  Switch to the __Schedule__ tab.

    ![Schedule](https://github.com/lindegroup/autopkgr/raw/master/doc-images/config_tab3.png)

1.  Set the schedule for automatically running recipes. Many people like to set this for once per day.

    ⚠️ &nbsp; Selecting "Update all repos before each AutoPkg run" exposes you to some risk, and isn't generally recommended unless you unconditionally trust the contributors to the repos you subscribe to.

## Configuring notifications

1.  Switch to the __Notifications__ tab.

    ![Notifications](https://github.com/lindegroup/autopkgr/raw/master/doc-images/config_tab4.png)

1.  Configure email, Slack, Teams, Google Chat, or HipChat notifications as desired.

__NOTE__: Don't forget to check Enable macOS notifications too. These pop-ups are often handy for troubleshooting.

<!-- Go into detail on each type of notification. -->

To avoid unwanted notifications, you can customize which AutoPkg events trigger a notification to be sent. To do this, go to the Notifications tab and click the __Customize...__ button next to __Choose which actions trigger notification.__

You can choose to be notified on all events, or you can select a subset of events you care about and ignore the rest.

When you're done, click __Close__.

<!--
### Customizing triggers

### Customizing templates
 -->
