In order for AutoPkg runs to happen automatically, use AutoPkgr to set a schedule.

1.  Switch to the __Schedule__ tab.

<img width="769" height="622" alt="Screenshot 2026-06-04 at 3 07 53 PM" src="https://github.com/user-attachments/assets/780b5bf0-fb37-4c33-a97b-ad7825682b90" />


1.  Set the schedule for automatically running recipes. Many people like to set this for once per day.

    ⚠️ &nbsp; Selecting "Update all repos before each AutoPkg run" exposes you to some risk, and isn't generally recommended unless you unconditionally trust the contributors to the repos you subscribe to.

## Configuring notifications

1.  Switch to the __Notifications__ tab.

<img width="769" height="622" alt="Screenshot 2026-06-04 at 3 07 51 PM" src="https://github.com/user-attachments/assets/dee3b064-85d7-42c1-b0af-31eaa0caf0b3" />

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
