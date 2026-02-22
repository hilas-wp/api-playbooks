# Leon - API Integration Playbook

## Platform: Leon (R2D)
## Type: Self-Service (no need to contact the AP)

---

## Prerequisites
- Login credentials (username + password) for the partner's Leon/R2D dashboard

---

## Step-by-Step Guide

### Step 1: Go to Statistics Retrieval API

1. In the sidebar, click **"Tracking links"** to expand the menu
2. Click **"Statistics retrieval API"**

---

### Step 2: Copy the Statistics Retrieval Link

1. You will see a text box with the **"Statistics retrieval link"**
2. You will see two red buttons — click **only the "Copy" button** (the one on the left). Do NOT click the other button next to it
3. The link format will be:
   ```
   https://affiliates-api.r2d.partners/affiliate_statistics/reports?token=XXXXX&start=YYYY-MM-DD&end=YYYY-MM-DD&merchant=1
   ```

![Step 1 & 2 - Statistics Retrieval API](Screen%20Shots%20Images/Screenshot%202026-02-22%20at%2012.54.09.png)

---

### Step 3: Send the Link

Send the copied API link to the data/AI team. They will use it to pull the data automatically.

---

## WARNINGS

- **DO NOT press "Reset API token"** — this will invalidate the current token and generate a new one, breaking any existing connections
- The `start` and `end` dates in the URL can be changed to pull different date ranges

---

## Checklist for New Account

- [ ] Login to Leon/R2D dashboard
- [ ] Go to Tracking links > Statistics retrieval API
- [ ] Copy the Statistics retrieval link
- [ ] Send link to data team
- [ ] Confirm data is flowing
