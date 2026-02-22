# Affilka - API Integration Playbook

## Platform: Affilka
## Type: Self-Service (no need to contact the AP)

---

## Prerequisites
- Login credentials (username + password) for the partner's Affilka dashboard

---

## Step-by-Step Guide

### Step 1: Login and Go to My Account

1. Login to the Affilka dashboard
2. In the sidebar, click **"My account"** to expand the menu

![Step 1 - Dashboard](Screen%20Shots%20Images/Screenshot%202026-02-19%20at%2016.26.20.png)

---

### Step 2: Go to Account Info and Copy the Token

1. Click **"Account info"** under My account
2. Find the field **"Statistic token"**
3. Copy the token value

![Step 2 - Statistic Token](Screen%20Shots%20Images/Screenshot%202026-02-19%20at%2016.27.22.png)

---

### Step 3: Send the Token

Send the **Statistic token** to the data/AI team. They will use it to pull the data via API.

---

## WARNINGS

- **DO NOT press "Expire"** next to the token — this will invalidate it and you'll need to generate a new one
- The token is the same for all reports on this account
- Every Affilka account has the same structure — token is always in My account > Account info

---

## Checklist for New Account

- [ ] Login to Affilka dashboard
- [ ] Go to My account > Account info
- [ ] Copy the Statistic token
- [ ] Send token to data team
- [ ] Confirm data is flowing
