# Connect Google Workspace

This page is for the Google Workspace administrator of a company that uses Granite Manager. It connects the company's Gmail mailboxes to Granite Manager so that incoming email shows up in the CRM **Emails** tab, and email your people send from Granite Manager shows up in their Gmail **Sent** folder.

No DNS records and no Gmail routing rules are needed for incoming email. It replaces Parts 2 and 3 of [Inbound Email Setup](/inbound-email-setup) for companies on Google Workspace.

You do it once, in two steps:

1. Install the Granite Manager app from the Google Workspace Marketplace (in Google).
2. Click **Connect Google Workspace** in Granite Manager.

## Before you start

- You need a **super administrator** account in your Google Workspace. Google requires a super administrator to install an app for the whole organization, and Granite Manager checks for it when you connect.
- You need an **admin** account in Granite Manager. Only admins see the company email settings.
- Sending email from Granite Manager is a separate setup. The DNS records in [Inbound Email Setup, Part 1](/inbound-email-setup) are still needed for sending.

## What Granite Manager can and cannot do

Google shows you the permissions before you install. There are three:

| Permission (scope name) | What Granite Manager uses it for |
| --- | --- |
| `gmail.readonly` — read email | Read new incoming email in each mailbox and copy it, with attachments, into the CRM. |
| `gmail.insert` — add email to a mailbox | When someone sends an email from Granite Manager, put a copy of it into their own Gmail **Sent** folder (within a minute or two), so Gmail shows everything they sent. It can only add; it cannot read, change, or delete anything. |
| `admin.directory.user.readonly` — read the list of users | Get the list of mailboxes in your organization. |

Apart from those Sent copies, your Gmail stays untouched. Granite Manager does not send from Gmail, delete, move, label, or mark messages as read. People keep using Gmail exactly as before.

Google's screen describes each permission in its own words. The three scope names above are the ones to look for; there should be no others for mailbox data.

## Step 1: Install the app from the Google Workspace Marketplace

1. Sign in to the [Google Admin console](https://admin.google.com) as a super administrator.

2. Go to **Menu** > **Apps** > **Google Workspace Marketplace apps** > **Apps list**.

3. Click **Install app**.

4. Find **Granite Manager** in the Marketplace and click it.

5. Click **Admin install**, then **Continue**.

6. Review the data access requirements and the developer's terms and policies.

7. Select **Everyone at your organization**, then click **Finish**.

> **Install for everyone.** If you pick **Certain groups or organizational units**, the app is installed only for those people, and mailboxes outside them cannot be synced.

> **Give it a few minutes.** Google says changes "can take up to 24 hours but typically happen more quickly". If Step 2 says the access is not ready yet, wait and try again.

Source: [Install Marketplace apps for your organization (Google Workspace Help)](https://knowledge.workspace.google.com/admin/apps/install-marketplace-apps-for-your-organization)

## Step 2: Connect in Granite Manager

1. Sign in to Granite Manager as an admin.

2. Open the company email settings.

3. Click **Connect Google Workspace**.

4. Sign in with Google using the same super administrator account. This sign-in only confirms who you are (your email address). It does not ask for access to your own mailbox.

5. Granite Manager checks that you are a super administrator, checks that the app from Step 1 is installed, and links your Google Workspace to your company.

If the check fails, the usual reasons are:

- The account you signed in with is not a super administrator.
- The app is not installed yet, or was installed only for some groups.
- The install was a few minutes ago and Google has not finished applying it.

## What you see after connecting

The company email settings show:

- **Connected mailboxes** — how many mailboxes are syncing.
- **Mailboxes needing attention** — each mailbox that is not syncing, with the reason.
- **Last sync** — when Granite Manager last received mail.
- **Disconnect** — stops the sync.

New mail then appears in the CRM **Emails** tab, usually within a few seconds of arriving in Gmail.

## What is and is not synced

| Synced | Not synced |
| --- | --- |
| New email delivered to every active mailbox after you connect | Email that arrived before you connected (no history import) |
| Attachments | Spam |
| Archived email (mail that skips the Inbox) | Trash |
| Email sent to an alias of a mailbox | Drafts |
| | Email that was only sent from the mailbox |

Suspended Google accounts are not synced.

## If you used the old routing rule before

Companies that set up incoming email earlier have a Gmail routing rule that copies mail to Amazon SES (Parts 2 and 3 of [Inbound Email Setup](/inbound-email-setup)).

- You do not have to remove it before connecting. Both can run at the same time. If the same email arrives both ways, Granite Manager keeps one copy.
- After you connect, send a test email to one of your mailboxes and check that it appears in the CRM **Emails** tab, and that the settings screen shows a recent **Last sync**.
- Once that works, delete the old rule. It is where you created it in Part 3: in the Google Admin console go to **Apps** > **Google Workspace** > **Gmail** > **Routing** and delete the rule named `Amazon SES - Granite Manager`. Then, under **Hosts**, delete the route `Amazon SES - {Your Company}`.
- Keep the DNS records from Part 1. They are used for sending.

## Disconnect

Click **Disconnect** in the company email settings in Granite Manager.

- The sync stops. No new email is copied from Gmail.
- Emails already in the CRM stay there.
- Your Gmail is not changed.
- You can connect again later. Mail that arrived while disconnected is not imported.

Disconnecting in Granite Manager does not remove the app from your Google Workspace. To also remove Google's permission, uninstall the app (next section).

## Uninstall the app or revoke its access in Google

You can remove the access from Google's side at any time.

**Uninstall the app**

1. In the Google Admin console, go to **Apps** > **Google Workspace Marketplace apps** > **Apps list**.
2. In the **Domain Installed Apps** list, click **Granite Manager**.
3. On the left, click **Uninstall App**.
4. Click **Uninstall** to confirm.

**Revoke access without uninstalling**

1. Open the app from the same **Domain Installed Apps** list.
2. In the **Data Access** section, click **Revoke access**.

Either way, Granite Manager can no longer read mail from your mailboxes, so the sync stops. Google says the change can take up to 24 hours but is typically quicker. Emails already in the CRM stay there.

In the same **Data Access** section you can see the exact permissions the app has. If a future version of the app ever asks for an additional permission, the status there changes to **Partially granted**, and you decide whether to click **Grant access**.

Sources: [Uninstall a Marketplace app for your organization](https://knowledge.workspace.google.com/admin/apps/uninstall-a-marketplace-app-for-your-organization), [Manage data access for admin-installed Marketplace apps](https://knowledge.workspace.google.com/admin/apps/manage-data-access-for-admin-installed-marketplace-apps)

## Common questions

**Do employees have to do anything?** No. The administrator installs and connects once. Nobody else signs in or approves anything.

**Can employees tell?** Only one thing: email they send from Granite Manager now also appears in their Gmail **Sent** folder. Nothing else changes in Gmail. No labels, no read marks, no forwarding.

**We installed the app before it asked for `gmail.insert`.** Incoming email keeps syncing. To get the Sent copies, open the app in **Domain Installed Apps**: its **Data Access** section shows **Partially granted**. Click **Grant access**. Until you do, email sent from Granite Manager is still delivered, it just does not appear in Gmail Sent.

**Does it read old email?** No. Only email that arrives after you connect.

**We do not use Google Workspace.** Use [Inbound Email Setup](/inbound-email-setup).
