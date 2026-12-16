# App suspension

An App that does not work at the moment, e.g. because an external service has changed, can be suspended until it is fixed. While an App is suspended, it cannot be added to Workflows, but it stays in all Workflows that already contain it.

A suspension is temporary. To take an App out of use for good, see [App deprecation](app_deprecation.md).

## What a suspended App means for your Workflows

- **Existing Workflows** keep the App, and scheduled runs continue. The App is marked with a `Suspended` label. It may fail until it is fixed.
- **New Workflows**: the App is still listed in the App Browser with a `Suspended` label, but without the `Install` button. The App details show a message and, if available, a note with the reason.
- **Sharing**: a Workflow that contains a suspended App cannot be shared publicly until the suspension has ended. [Archiving a Workflow with a DOI](publish_workflow.md) is still possible.
- **Public Workflows** that contain a suspended App are marked as `Suspended`. You can still add them to your Dashboard, but the suspended App may fail.

Once the suspension has ended, the label disappears and the App can be added to Workflows again.

## Suspend your own App

If you are the developer of an App and notice that it is broken, you can suspend it yourself:

1. Go to `My Apps` and open the App.
2. Click `Suspend App`.
3. Optionally, write a note. It is visible to all users, so use it to explain what is wrong.
4. Click `Suspend`.

You can still add your suspended App to your own Workflows, e.g. to test a fix.

!> Only Apps with an approved version can be suspended. Deprecated Apps and [translator Apps](translator.md) cannot.

## End a suspension

- **With a fix**: submit a new version of your App after it has been suspended. The suspension is lifted when you [approve this version](create_app.md).
- **Without a new version**, e.g. because the external service works again: open the App in `My Apps` and click `Lift suspension`.

## If MoveApps has suspended your App

The MoveApps team can also suspend an App that no longer works. You then receive an e-mail that explains the problem.

You cannot lift such a suspension yourself. Submit a fixed version and approve it, and the suspension is lifted. If the problem was outside MoveApps and is already solved, reply to the e-mail or write to support@moveapps.org.
