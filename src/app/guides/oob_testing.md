---
description: "A step-by-step guide to copying an OOB hostname, sending it in a request, and reviewing the recorded interactions."
---

# Testing with Out-of-Band Interactions

<ProContainer>
<b>OOB</b> is only available to users with Individual or Team tier subscriptions.
</ProContainer>

Out-of-band testing records callbacks that a target makes to a hostname from the `OOB Server` panel. Caido keeps those interactions in the current project, next to your other traffic.

## Opening the OOB Server Panel

**Click** <code><Icon icon="fas fa-satellite-dish" /> OOB</code> in the bottom bar.

<img alt="The OOB button in the bottom bar." src="/_images/oob_bottom_bar.png" center/>

You can also open the [Command Palette](/app/guides/command_palette_guide.md) and run `Toggle OOB Panel`.

`Toggle OOB Panel` has no default keybinding. To assign one, follow [Creating Shortcuts](/app/guides/shortcuts.md).

## Copying a Hostname

The `OOB Server` panel shows one hostname for the current project. **Click** the copy button beside the hostname.

<img alt="The OOB Server panel waiting for interactions." src="/_images/oob_panel.png" center/>

Use the hostname, or any subdomain of it, anywhere the target might call out. A request parameter, a header, and a webhook field are common places. Paste it into a request in [Replay](/app/guides/replay_requests.md) and send that request.

## Reviewing Interactions

After the target contacts the hostname, the interaction appears in the table. Each row lists the protocol, the source address, and a short summary. Select a row to view the recorded request.

<img alt="DNS and HTTP interactions in the OOB Server panel." src="/_images/oob_interactions.png" center/>

## Starting a New Hostname

**Click** `+ New hostname` to replace the current hostname and start a fresh interaction list.

## Clearing Interactions

**Click** the <code><Icon icon="fas fa-trash" /></code> button, then **click** `Yes, clear` in the `Clear all interactions?` dialog.

<img alt="The Clear all interactions confirmation dialog." src="/_images/oob_clear_interactions.png" center/>

::: warning
Clearing interactions permanently deletes every interaction recorded for the project. This action cannot be undone.
:::
