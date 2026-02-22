# ReferOn - API Integration Playbook

## Platform: ReferOn
## Type: Self-Service (no need to contact the AP)

---

## Prerequisites
- Login credentials (username + password) for the partner's ReferOn dashboard

---

## Step-by-Step Guide

### Step 1: Go to Reports > General

From the sidebar, click **Reports** > **General**.

![Step 1 - Reports General](Screen%20Shots%20Images/Screenshot%202026-02-19%20at%2017.13.58.png)

---

### Step 2: Select All Fields

1. Click **"All groups"** (top left) to see all grouping options
2. Click the **columns selector** (shows 14/38) on the right side
3. Select **all 38 fields** so it shows **38/38**
4. Set the **date range** as needed
5. Click **"Generate report"** (top right, green button)

![Step 2 - Fields and Generate](Screen%20Shots%20Images/Screenshot%202026-02-19%20at%2017.13.58.png)

---

### Step 3: Create a Preset

1. Click **"Create preset"** (top left, under the grouping tabs)
2. In the dialog, enter a **descriptive name** using this format:
   - `PPC_PartnerName` (for PPC accounts)
   - `Social_PartnerName` (for Social accounts)
   - Example: `PPC_AffRica`, `Social_BigClash`
3. Click **"Create preset"** (the blue button)
4. Also click the **save icon** (small button on the right side of "Create preset") to confirm

![Step 3 - Create Preset](Screen%20Shots%20Images/Screenshot%202026-02-19%20at%2017.20.40.png)

---

### Step 4: Enable API Access

1. Find your new preset name in the tabs at the top
2. Click the **three dots menu** (⋮) next to the preset name
3. A dialog called **"Accesses"** will open
4. Toggle **"API availability"** to **ON**

![Step 4 - API Availability OFF](Screen%20Shots%20Images/Screenshot%202026-02-19%20at%2017.50.41.png)

---

### Step 5: Copy the API Link

1. Once API availability is ON, you'll see:
   - **Regenerate** button
   - **Copy link** button
2. Click **"Copy link"**
3. The link format will be:
   ```
   https://ro-affiliate.DOMAIN.com/statistic-service/report-preset/export?id=XXXXX&token=XXXXX&from=YYYY-MM-DD&to=YYYY-MM-DD&download=true
   ```
4. Click **"Save changes"**

![Step 5 - Copy Link](Screen%20Shots%20Images/Screenshot%202026-02-19%20at%2017.51.05.png)

---

### Step 6: Send the Link

Send the copied API link to the data/AI team. They will use it to pull the data automatically.

---

## Important Notes

- The preset name should clearly identify the **traffic type** (PPC/Social) and **partner name**
- The API link contains a **token** — do not share it publicly
- You can always **Regenerate** the token if needed
- **Restrict access** option (username/password) is available but optional
- The `from` and `to` dates in the URL can be changed to pull different date ranges

---

## Naming Convention

| Traffic Type | Format | Example |
|-------------|--------|---------|
| PPC | `PPC_PartnerName` | `PPC_AffRica` |
| Social | `Social_PartnerName` | `Social_AffRica` |

---

## Checklist for New Account

- [ ] Login to ReferOn dashboard
- [ ] Go to Reports > General
- [ ] Select All groups + all 38 fields
- [ ] Generate report to verify data exists
- [ ] Create preset with correct naming (PPC/Social_PartnerName)
- [ ] Enable API availability
- [ ] Copy API link
- [ ] Send link to data team
- [ ] Confirm data is flowing
