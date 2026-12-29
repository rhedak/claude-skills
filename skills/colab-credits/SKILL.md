---
name: colab-credits
description: Check the user's remaining Google Colab compute units (credits), the current burn rate in CU/hour, active sessions, and optionally the monthly renewal date of their Colab Pro, Google AI Pro or Ultra subscription, using Claude in Chrome in their signed-in browser. Use when the user asks how many Colab credits or compute units they have left, what is using them, or when they renew or expire.
---

# Check Google Colab compute units

Read the user's Colab compute-unit (CU) balance, live burn rate and active sessions from the signed-in
browser, without interrupting running notebooks.

## Rules

- **Read-only.** Never buy compute units, change a plan, or disconnect or terminate a runtime unless the
  user asks you to.
- **No credentials.** If Google asks you to sign in or approve access, stop and ask the user to do it in
  their own browser.

## Step 1: Balance, burn rate and sessions

1. Open a Colab notebook in a new tab (`https://colab.research.google.com/`), or use an existing one.
   Use Claude in Chrome (`mcp__claude-in-chrome__*`, loaded with one `ToolSearch`).
2. Open the **Resources** panel: click the RAM/Disk meter, or the runtime dropdown arrow in the top-right
   toolbar, then **View resources**.
3. Report these, quoted from the panel:
   - the plan line (for example "You are subscribed to Google AI Pro.")
   - the available balance ("Available: N compute units")
   - the usage rate ("Usage rate: approximately R per hour")
   - the active sessions ("You have K active sessions.")
4. If K is above zero and the user wants to know which notebooks are using units, click **Manage sessions**
   to list them. Do not terminate anything.
5. Estimate the remaining runtime when it helps: `hours_left = available_cu / burn_rate_cu_per_hour`.
   Typical rates: standard L4 about 1.7 CU/hr, L4 High-RAM about 2.7 CU/hr, A100 about 5.4 to 7.5 CU/hr.
   Rates vary with the runtime and demand.

## Step 2 (optional): renewal date

The Resources panel does not show a reset or renewal date. To find it:

1. Open `https://one.google.com/` (Google AI Pro or Ultra) or `https://myaccount.google.com/subscriptions`
   (standalone Colab Pro).
2. Read the next monthly billing or renewal date for that plan. Do not change any billing or plan settings.
3. Explain the expiry rule: new monthly compute units arrive on the renewal date, and unused units expire on a
   rolling 90-day basis from when each grant was issued. Pay-as-you-go top-ups also expire after 90 days.

## Output

- **Plan:** the plan
- **Available:** N compute units
- **Burn rate:** R CU/hr, with K active session(s)
- **Estimated time left:** only if a runtime is currently using units
- **Next renewal:** the date, if step 2 was done, with the 90-day note

Close any tab you opened.
