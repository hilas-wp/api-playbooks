# CellXpert - API Integration Playbook

## Platform: CellXpert
## Type: Requires Partner Action (need to contact the AP)

---

## Prerequisites
- Login credentials (username + password) for the partner's CellXpert dashboard
- Contact details for the partner's support/account manager

---

## Step-by-Step Guide

### Step 1: Contact the Partner

The **API settings** section does NOT appear by default in new accounts. You need to reach out to the partner and ask them to:

1. **Enable the API section** in the dashboard for your account
2. **Whitelist this IP address:** `72.145.10.86`

---

### Step 2: Verify API Settings Are Enabled

Once the partner confirms, login to the CellXpert dashboard and check:

1. In the sidebar, click **"API settings"**
2. Verify you see the **Access Key** section (key should already be generated)
3. Verify the IP **72.145.10.86** appears under **Whitelisted IPs**

If all is there — you're done!

![Step 2 - API Settings](Screen%20Shots%20Images/Screenshot%202026-02-22%20at%2012.14.04.png)

---

### Step 3: Download the API Documentation

1. Scroll down to the **Documentation** section
2. Click the **"Download"** button
3. A **JSON file** will download to your computer — this is the API documentation in Postman Collections format

---

### Step 4: Send to Data Team

Send the downloaded **JSON file** to the data/AI team. They will use it to set up the API connection.

---

## Template Message to Partner

> Hi,
>
> We would like to connect via API to pull reporting data.
> Could you please:
> 1. Enable the API settings section in our dashboard
> 2. Whitelist the following IP address: 72.145.10.86
>
> Thank you!

---

## Important Notes

- The **API settings** section will only appear after the partner enables it — don't look for it before that
- The IP to whitelist is always: **72.145.10.86**
- If you lose the access key, click **"Regenerate key"** — but this will revoke the previous key
- The API documentation is available via the **"Download"** button (Postman Collections format)

---

## Checklist for New Account

- [ ] Contact the partner to enable API section
- [ ] Ask partner to whitelist IP: 72.145.10.86
- [ ] Confirm API settings section appears in sidebar
- [ ] Verify whitelisted IP is correct
- [ ] Download the JSON file (Documentation section)
- [ ] Send JSON file to data team
- [ ] Confirm data is flowing
