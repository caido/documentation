---
description: "Step-by-step instructions for inviting members to an existing team in the Caido Dashboard."
---

# Inviting Team Members

After a team is created, Admins can invite more people from the `Users` page of the [Caido Dashboard](https://dashboard.caido.io). Use this guide to add a manager as an Admin, invite the rest of the team, and assign seats.

To create a team first, see [Creating a Team](/dashboard/guides/create_team).

## Before You Start

Only an **Admin** can invite members, change team settings, and assign seats.

Each team member can be assigned one of two roles:

- **Admin**: Has full control over a team including its members, billing information, access tokens, and settings.
- **Member**: Has access to team instances and workspaces. Can also create access tokens.

If you are onboarding as a manager and you are not an Admin yet, ask a current Admin to invite you with the **Admin** role. After you accept that invitation, you can invite the rest of the team yourself.

## Switch to the Team Account

1. Visit [https://dashboard.caido.io](https://dashboard.caido.io) and sign in.
2. Open the account menu in the top bar.
3. Under `Switch to`, select the team. The team entry is marked with a `Team` label.

<img alt="Switch to a team account." src="/_images/team_account_selection.png" center/>

The sidebar then shows team pages such as `Users`, `Billing`, and `Workspaces`.

## Invite a Member

1. Open the `Users` page.
2. Click on the `Invite users` button.

<img alt="Team Users page with the Invite users button." src="/_images/team_users_invite.png" center/>

3. In the `Invite team members` dialog, stay on `Manual entry`.
4. Enter the email address of the person you want to add.
5. Select **Admin** or **Member** from the `Role` drop-down menu.
6. Click on `Add`.
7. Turn on `Assign a billable seat` to assign a seat automatically when you send the invitation.
8. Click on `Send invitations`.

<img alt="Invite team members dialog on the Manual entry tab." src="/_images/team_invite_manual.png" center/>

Pending invitations appear on the `Users` page with an `Invited` status.

### Invite Members from a CSV File

To invite several people at once, open `Import CSV` in the same dialog. Upload a CSV file, or download the template first. The template includes `email`, `role`, and seat columns.

<img alt="Invite team members dialog on the Import CSV tab." src="/_images/team_invite_csv.png" center/>

Caido sends an invitation email to each invited address. The invited person must sign in or create an account with the same email address the invitation was sent to.

<img alt="Team invitation email." src="/_images/team_invitation_email.png" center/>

## Accept an Invitation

The invited person can accept the invitation from the email, or from the `Invitations` page in the Dashboard.

1. Open the invitation email and follow the link, or visit [https://dashboard.caido.io](https://dashboard.caido.io) and open `Invitations`.
2. Sign in or create an account with the invited email address.
3. Click on `Accept`.

<img alt="Invitations page with a pending team invitation and the Accept button." src="/_images/team_invitations_accept.png" center/>

::: warning
If the signed-in account uses a different email address, the invitation cannot be accepted.
:::

After the invitation is accepted, the new member appears on the `Users` page with an `Active` status.

## Assign a Seat

Team members need a seat before they can access workspace instances.

If you assigned a seat when you sent the invitation, the seat is assigned automatically.

If you skipped seat assignment during the invitation, wait until the member is `Active`, then assign a seat from the `Users` page.

For the full seat assignment steps, see [Licensing](/dashboard/guides/licensing).
