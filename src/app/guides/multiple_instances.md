---
description: "A step-by-step guide to running multiple Caido instances and connecting to them from the CLI or desktop application."
---

# Running Multiple Instances

Use this guide to run more than one Caido instance at the same time, then open each instance from the CLI or from the desktop application.

::: warning NOTE
Ensure any additional instances are using unique ports and data storage locations.
:::

## Running instances with Caido CLI

To run multiple instances of Caido simultaneously, launch the Caido CLI with the `--listen <address:port>` and `--data-path <location>` arguments.

<img alt="Launching an additional instance via the CLI." src="/_images/multiple_instances_cli.png" center/>

Then, [import the CA certificate](/app/guides/ca_certificate_importing.md) of the new instance, configure your proxy settings to account for the new listening address, and navigate to the listening address in your browser to access the additional user interface.

<img alt="Using the Caido desktop application and browser user interface." src="/_images/multiple_instances.png" center/>

## Running instances with Caido Desktop

Caido Desktop can connect to several instances at the same time. Each connection opens in its own window, so you can keep a local instance and a remote instance available together.

::: info
Connecting to several instances at once from the desktop application is available in Caido `0.59.0` and later.
:::

### Creating an Additional Local Instance

1. Open Instance Manager. The window heading is `Instances`.

2. **Click** on the <code><Icon icon="fas fa-plus" /> New instance</code> button.

3. Select the `Local` tab, name the instance, and set a `Listening port` that is not already in use.

<img alt="Create Instance form with the Local tab selected, a name, and a unique listening port." src="/_images/multiple_instances_desktop_create.png" center/>

4. **Click** on <code><Icon icon="fas fa-angle-right" /> Advanced</code>, select the `Data path` checkbox, and enter a directory that no other instance uses.

5. **Click** on the `Create` button.

<img alt="Create Instance form with Advanced expanded, Data path enabled, and the Create button." src="/_images/multiple_instances_desktop_create_advanced.png" center/>

To add a remote instance instead, follow [Creating Remote Instances from the Desktop Application](/app/tutorials/remote.md#creating-remote-instances-from-the-desktop-application).

### Opening Several Instances

1. In Instance Manager, **click** on the `Start` button for each local instance you want to open. For a remote instance, **click** on the `Connect` button.

2. Each instance opens in its own window. Return to Instance Manager and start or connect to the next instance.

<img alt="Instance Manager listing two local instances, one Running and one Stopped." src="/_images/multiple_instances_desktop.png" center/>

<img alt="Two Caido Desktop instance windows open at the same time." src="/_images/multiple_instances_windows.png" center/>

If a local instance is already `Running` and its window is closed, **click** on the <code><Icon icon="fas fa-ellipsis-vertical" /></code> button attached to that instance and select `Connect`. The `Stop` button shuts the instance down.

For each new local instance, [import its CA certificate](/app/guides/ca_certificate_importing.md) and point the client at that instance's [listening address and port](/app/guides/listening_address.md).

::: warning NOTE
If you start a local instance on a port that is already in use, Caido shows `Port is already in use`. Edit the instance and choose another port.
:::

### Reopening Instance Manager

After an instance window opens, Instance Manager is hidden. Open it again to start or connect to another instance.

On macOS, **click** on the Caido menu bar icon and select `Open Instance Manager`. You can also **click** on `Open window` or `Start` next to an instance in that menu. If every Caido window is closed, **click** on the Dock icon to reopen Instance Manager.

<img alt="macOS Caido menu bar menu showing Open Instance Manager and the Instances submenu." src="/_images/multiple_instances_macos_menu.png" center/>

On Windows and Linux, launch Caido again while it is already running. Instance Manager opens, and the instance windows that are already connected stay open.
