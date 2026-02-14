# Vapi Voice AI - Quick Start (5 Minutes)

**Get your voice AI running in 5 minutes.**

---

## 1. Import Workflows (2 mins)

**In N8N:**
1. Click **Workflows** → **Import from File**
2. Upload `inbound-workflow.json`
3. Upload `outbound-workflow.json`

✅ Both workflows now visible in N8N

---

## 2. Add API Keys (2 mins)

**In N8N Settings → Environment Variables:**

```bash
VAPI_API_KEY=sk_live_xxxxx          # From vapi.ai dashboard
VAPI_ASSISTANT_ID=xxxxxxxx-xxxx     # Create assistant first
VAPI_PHONE_NUMBER_ID=xxxxxxxx-xxxx  # From Vapi phone numbers
GHL_API_KEY=your_ghl_key            # From GoHighLevel
TWILIO_ACCOUNT_SID=ACxxxxx          # Optional (for SMS)
GOOGLE_SHEET_ID=ABC123xyz           # For outbound leads
```

**Where to get these:**
- Vapi API Key: https://vapi.ai → Settings → API Keys
- GHL API Key: GoHighLevel → Settings → API
- Twilio: https://console.twilio.com

---

## 3. Create Vapi Assistant (1 min)

**In Vapi Dashboard:**
1. Click **Assistants** → **Create Assistant**
2. Name: `Elite Systems AI - Inbound`
3. Open `vapi-assistant-prompts.md` → **Copy the full prompt**
4. Paste into Vapi → **System Prompt**
5. Select voice: `jennifer` or `mark`
6. **Save** → Copy the **Assistant ID**

---

## 4. Connect Webhook (30 secs)

**In N8N:**
1. Open **Inbound workflow**
2. Click **Webhook** node
3. Copy the **Production URL**

**In Vapi:**
1. Go to **Phone Numbers** → Select your number
2. Under **Server URL**, paste N8N webhook URL
3. **Save**

---

## 5. Activate & Test (30 secs)

**In N8N:**
1. Toggle **Inbound workflow** → **Active**
2. Toggle **Outbound workflow** → **Active**

**Test:**
1. Call your Vapi phone number
2. Have a quick conversation
3. Hang up
4. Check N8N execution logs (should show 1 execution)
5. Check GHL CRM (contact should be created)

---

## ✅ Done!

**Your voice AI is now live:**
- Inbound calls auto-qualified 24/7
- Outbound calls every hour (business hours only)
- All leads logged to CRM
- Appointments booked automatically

---

## 📚 Full Docs

For detailed setup, customization, and troubleshooting:

- **README.md** - Complete guide (all features explained)
- **SETUP-CHECKLIST.md** - Step-by-step checklist
- **vapi-assistant-prompts.md** - Copy/paste prompts

---

## 🆘 Common Issues

**Webhook not working?**
- Check URL is correct in Vapi
- Verify webhook node is **Active** in N8N

**SMS not sending?**
- Check Twilio credentials
- Verify phone numbers in E.164 format (+1234567890)

**GHL not updating?**
- Regenerate API key
- Check location ID is correct

---

**Built by Claw 🦞**

**Last Updated:** 2026-02-14
