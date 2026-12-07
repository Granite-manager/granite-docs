# Inbound Email Setup

> **On Google Workspace?** Use [Connect Google Workspace](/google-workspace-connect) for incoming email instead of Parts 2 and 3 below. It needs no Gmail hosts or routing rules. Part 1 (DNS records) is still needed for sending. If you already created the routing rule in Part 3, you can delete it once Gmail sync is confirmed working; that page explains how.

This page stays the setup for companies that receive email through Amazon SES.

Please follow these exact steps to add the required DNS verification records to the domain registrar and configure the master email routing rules inside Google Admin.

Copy the values from your Amazon SES domain identity (Easy DKIM, custom MAIL FROM, and DMARC). Detection of DNS changes may take up to 72 hours.

If your registrar auto-appends the root domain, enter only the host portion (for example `mail` instead of `mail.example.com`). Do not add a trailing period unless your provider requires it.

## Part 1: Add DNS Records to the Domain Registrar

Log into the company account where the domain was purchased (e.g., GoDaddy, Namecheap, Squarespace) and open the DNS Management / Zone Editor to add these records:

### DKIM Record 1

- Type: CNAME
- Name/Host: `[Paste DKIM Name 1 String]`
- Value/Target: `[Paste DKIM Value 1 String]`

### DKIM Record 2

- Type: CNAME
- Name/Host: `[Paste DKIM Name 2 String]`
- Value/Target: `[Paste DKIM Value 2 String]`

### DKIM Record 3

- Type: CNAME
- Name/Host: `[Paste DKIM Name 3 String]`
- Value/Target: `[Paste DKIM Value 3 String]`

### MAIL FROM MX Record

- Type: MX
- Name/Host: `[Paste MAIL FROM MX Name]`
- Priority: `10`
- Value/Target: `[Paste MAIL FROM MX Value]`

<p class="stats-warning" style="color:#dc2626;background:#fef2f2;border:1px solid #dc2626;border-radius:6px;padding:0.875rem 1rem;font-weight:600;line-height:1.5;">
No Priority field? Put both in Value: <code style="color:#b91c1c;font-weight:700;">10 feedback-smtp.us-east-2.amazonses.com</code>
</p>

### MAIL FROM TXT (SPF) Record

- Type: TXT
- Name/Host: `[Paste MAIL FROM TXT Name]`
- Value/Target: `[Paste MAIL FROM TXT Value]`

### DMARC TXT Record

- Type: TXT
- Name/Host: `[Paste DMARC Name]`
- Value/Target: `[Paste DMARC Value]`

## Part 2: Create SMTP Route Host in Google Admin

Before configuring the routing rule, create the destination route that Amazon SES messages will be delivered through:

1. Log into the [Google Admin Console](https://admin.google.com) using an Administrator account.

2. In the left navigation menu, go to **Apps** > **Google Workspace** > **Gmail**.

3. Scroll down and click on **Hosts**.

4. Click **Add Route**.

5. Configure the host with the following settings:

   - **Name:** `Amazon SES - {Your Company}`
   - **Specify email server:** `inbound-smtp.us-east-2.amazonaws.com`
   - **Port:** `25`
   - Check **Require mail to be transmitted over a secure TLS connection**
   - Check **Require CA signed certificate**
   - Check **Validate certificate**
   - Check **Validate hostname**

   <img src="/inbound-email-host-settings.png" alt="Amazon SES SMTP route host configuration with name, server, port, and TLS settings" width="415">

6. Click **SAVE**.

> **Do not confuse this with MAIL FROM.** Google Admin hosts use **`inbound-smtp.us-east-2.amazonaws.com`** (receiving). The DNS MAIL FROM MX record uses **`feedback-smtp.<region>.amazonses.com`** from SES (sending identity).

## Part 3: Configure Domain-Wide Routing in Google Admin

To route the email traffic streams directly to the database while keeping normal inbox delivery intact:

1. Log into the [Google Admin Console](https://admin.google.com) using an Administrator account.

2. In the left navigation menu, go to **Apps** > **Google Workspace** > **Gmail**.

3. Scroll down to the bottom of the page and click on **Routing**.

4. Click **Configure** (or **Add Another Rule** if rules already exist).

5. In the Edit setting window, configure the settings as follows:

   **Name:** `Amazon SES - Granite Manager`

   **1. Email messages to affect:**
   - Check **Inbound**
   - Check **Internal - Receiving**

   **2. For the above types of messages, do the following:**
   - Set the dropdown to **Modify message**.
   - Under *Select all account types this action should apply to*, check **Active user accounts** and check **All inactive and unrecognized accounts**.

   <img src="/inbound-email-routing-screenshot.png" alt="Routing rule configuration showing Inbound and Internal - Receiving checkboxes" width="415">

   **Also deliver to** section (scroll down further):
   - Check the box for **Add more recipients**.
   - Click the **ADD** button next to the list.
   - Click **Advanced** (switch from Basic to Advanced view).
   - Select your target email inbound path or route (e.g., *Use route: Amazon SES - {Your Company}*).
   - Ensure **Do not deliver spam to this recipient** and **Suppress bounces from this recipient** are checked.

   <img src="/inbound-email-deliver-to.png" alt="Also deliver to section with Amazon SES route and delivery options" width="412">

6. Click **SAVE** at the bottom right of the rule panel, then click **Save** on the main Gmail settings page to apply the changes domain-wide.
