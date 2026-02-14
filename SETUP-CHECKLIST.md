# Vapi Voice AI Setup Checklist

Complete this checklist to get your Vapi + N8N voice automation running.

---

## ✅ Pre-Setup (Before Importing Workflows)

### 1. Accounts Created

- [ ] **Vapi account** created (https://vapi.ai)
- [ ] **N8N instance** running (self-hosted or cloud)
- [ ] **GoHighLevel CRM** account (or alternative CRM)
- [ ] **Twilio account** for SMS (optional)
- [ ] **Google Sheets** created for lead list (outbound only)

### 2. Vapi Configuration

- [ ] **Phone number** purchased in Vapi
- [ ] **Inbound assistant** created (see README for prompt)
- [ ] **Outbound assistant** created (see README for prompt)
- [ ] **Assistant IDs** copied (you'll need these)

### 3. API Keys Collected

- [ ] **Vapi API key** (Dashboard → Settings → API Keys)
- [ ] **Vapi Phone Number ID** (Dashboard → Phone Numbers → copy ID)
- [ ] **GHL API key** (Settings → API → Create Key)
- [ ] **GHL Location ID** (Settings → Account → Location ID)
- [ ] **Twilio SID + Auth Token** (Console → Account Info)
- [ ] **Google Sheet ID** (from sheet URL: `docs.google.com/spreadsheets/d/THIS-PART/edit`)

---

## 📥 Import Workflows

### 4. Import into N8N

- [ ] Open N8N
- [ ] Import `inbound-workflow.json`
- [ ] Import `outbound-workflow.json`
- [ ] Both workflows visible in workflow list

---

## 🔐 Configure Credentials

### 5. Add Environment Variables (N8N)

Go to **Settings → Environment Variables** and add:

```bash
# Vapi
VAPI_API_KEY=sk_live_xxxxxxxxxxxxx
VAPI_ASSISTANT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
VAPI_PHONE_NUMBER_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

# GoHighLevel
GHL_API_KEY=your_ghl_api_key
GHL_LOCATION_ID=your_location_id

# Twilio (SMS)
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=+1234567890

# Google Sheets
GOOGLE_SHEET_ID=ABC123xyz
```

- [ ] All environment variables added
- [ ] No typos in variable names
- [ ] Values pasted correctly (no extra spaces)

### 6. Add Google Sheets Credential (N8N)

- [ ] Go to **Credentials → Add Credential**
- [ ] Select **Google Sheets API**
- [ ] Click **Connect my account**
- [ ] Authorize your Google account
- [ ] Test connection (green checkmark)

---

## 🔗 Connect Vapi Webhook (Inbound Only)

### 7. Get N8N Webhook URL

- [ ] Open **Inbound workflow** in N8N
- [ ] Click **Webhook** node (first node)
- [ ] Copy **Production URL** (e.g., `https://your-n8n.com/webhook/vapi-inbound`)

### 8. Add Webhook to Vapi

- [ ] Go to **Vapi Dashboard → Phone Numbers**
- [ ] Click your phone number
- [ ] Under **Server URL**, paste your N8N webhook URL
- [ ] Click **Save**

### 9. Test Webhook

- [ ] Call your Vapi phone number from your mobile
- [ ] Have a short conversation with the assistant
- [ ] Hang up
- [ ] Check N8N execution log (should show 1 execution)
- [ ] Check GHL CRM (contact should be created)

---

## 📋 Prepare Lead List (Outbound Only)

### 10. Create Google Sheet

- [ ] Sheet named: `Leads`
- [ ] Columns: Name | Phone | Status | Last Called Date | Notes
- [ ] At least 5 test leads added
- [ ] All phones in E.164 format (+61412345678)
- [ ] All statuses set to `uncalled`

### 11. Test Outbound Workflow

- [ ] Open **Outbound workflow** in N8N
- [ ] Click **Execute Workflow** (manual trigger)
- [ ] Check execution log (should fetch leads)
- [ ] Verify Vapi initiated call (check Vapi dashboard)
- [ ] Verify Google Sheet updated (status → `called`)

---

## 🚀 Activate Workflows

### 12. Activate Inbound Workflow

- [ ] Toggle **Active** (top right)
- [ ] Status shows **Active** with green dot

### 13. Activate Outbound Workflow

- [ ] Toggle **Active**
- [ ] Verify schedule: `0 9-17 * * 1-5` (hourly, business hours)
- [ ] Next execution time shown (should be next hour)

---

## 🧪 Final Testing

### 14. Test Qualified Lead Flow (Inbound)

- [ ] Call Vapi number
- [ ] Answer qualification questions positively
- [ ] Provide contact details
- [ ] Hang up
- [ ] Verify:
  - [ ] Contact added to GHL with tag `qualified-lead`
  - [ ] SMS sent with booking link
  - [ ] Email alert received at `zac@elitesystems.ai`

### 15. Test Unqualified Lead Flow (Inbound)

- [ ] Call Vapi number
- [ ] Say "I'm just browsing" or "not interested"
- [ ] Hang up
- [ ] Verify:
  - [ ] Contact added to GHL with tag `nurture-sequence`
  - [ ] No SMS sent
  - [ ] No email alert

### 16. Test Outbound Call (Manual Trigger)

- [ ] Add your own phone to Google Sheet (status: `uncalled`)
- [ ] Run **Outbound workflow** manually
- [ ] Receive call from Vapi
- [ ] Have conversation
- [ ] Hang up
- [ ] Verify:
  - [ ] Google Sheet updated (status: `called`)
  - [ ] Call result logged in GHL (via inbound webhook)

---

## 📊 Monitor First 24 Hours

### 17. Check Execution Logs

- [ ] Inbound workflow executed successfully (no errors)
- [ ] Outbound workflow ran on schedule
- [ ] No failed executions in N8N dashboard

### 18. Review Call Quality

- [ ] Listen to 3-5 call recordings in Vapi dashboard
- [ ] Check transcript accuracy
- [ ] Verify assistant responses are natural
- [ ] Adjust prompts if needed

### 19. Verify CRM Integration

- [ ] All inbound calls logged in GHL
- [ ] Contacts tagged correctly (qualified/nurture)
- [ ] Custom fields populated (transcript, summary, duration)

---

## 🎯 Optimization (Week 1)

### 20. Track Metrics

- [ ] Inbound calls received: _______
- [ ] Qualified leads: _______
- [ ] Appointments booked: _______
- [ ] Outbound calls made: _______
- [ ] Outbound connects: _______
- [ ] Qualification rate: _______%

### 21. A/B Test Prompts

- [ ] Create variant assistant in Vapi
- [ ] Split traffic 50/50 (or manual switch)
- [ ] Compare qualification rates
- [ ] Keep best-performing prompt

### 22. Adjust Call Volume

Based on results, adjust **Outbound workflow**:

- [ ] Increase batch size (10 → 20 calls/hour) if capacity allows
- [ ] Add more trigger times (hourly → every 30 min)
- [ ] Or reduce if overwhelming follow-up volume

---

## ✅ Checklist Complete

Once all items are checked:

- [ ] **System is live** and processing calls automatically
- [ ] **Monitoring** set up (daily log checks)
- [ ] **Documentation** bookmarked for future reference

---

## 🆘 Need Help?

**Common Issues:**
- Webhook not receiving calls → Check Vapi server URL
- SMS not sending → Verify Twilio credentials
- GHL not updating → Check API key permissions

**Resources:**
- Vapi Docs: https://docs.vapi.ai
- N8N Docs: https://docs.n8n.io
- This repo: README.md (full guide)

**Contact:**
zac@elitesystems.ai

---

**Status:** Ready to rock 🦞

**Last Updated:** 2026-02-14
