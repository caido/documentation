---
description: "A step-by-step guide to sending requests from other Caido interfaces to the Replay interface for manual request testing and modification."
---

# Sending HTTP Requests to Replay

::: tip <code><Icon icon="fas fa-video" /></code> Video Demonstration
---
<div class="video">
  <iframe src="https://www.youtube.com/embed/gDZlAnToWV4?si=2j5XR4H7s0jSoDxL&amp;start=41&amp;end=75&amp;rel=0" title="YouTube video player." frameborder="0"></iframe>
</div>
:::

You can send HTTP requests from other interfaces to the Replay interface in various ways:

- By **right-clicking** on a request row in a traffic table or within a request pane, hovering your mouse cursor over `Send to Replay`, and selecting the Collection to include it in.

<img alt="Send to Replay context menu option." src="/_images/send_to_replay.png" center>

- Or by selecting a request row or focusing a request pane and using the default keyboard shortcut `CTRL` + `R`.

Requests in the Replay interface are referred to as "sessions". Each session is listed as a tab that stores the associated request.

Replay sessions can also be created manually by **clicking** on the `+ New Session` button and entering a connection URL.

<img alt="Creating a new Replay session manually." src="/_images/replay_manual_session.png" center>

## Displaying HTTP Method Badges

You can display HTTP method badges next to each Replay session tab to quickly identify a request's method without opening it.

To enable them, **click** the `Options` menu in the Replay interface and toggle on `Display method badges`.

<img alt="Enabling Display method badges in the Replay Options menu." src="/_images/replay_badges_menu.png" center>

Once enabled, each session tab displays its corresponding HTTP method badge.

<img alt="Replay session tabs displaying HTTP method badges." src="/_images/replay_badges_ex.png" center>
