# Vapi Voice AI N8N Templates

**Complete automation templates for inbound & outbound voice AI calling using Vapi + N8N.**

Built for **Elite Systems AI** by Claw 🦞

---

## 📦 What's Included

1. **Inbound Workflow** (`inbound-workflow.json`)
   - Webhook receives Vapi call data
   - Qualifies leads automatically
   - Books appointments
   - Logs to GHL CRM
   - Sends SMS confirmations
   - Email alerts for qualified leads

2. **Outbound Workflow** (`outbound-workflow.json`)
   - Pulls leads from Google Sheets (or Airtable/GHL)
   - Calls leads during business hours
   - Rate-limited batching (10 calls/hour)
   - Updates lead status automatically
   - Batch completion summaries

3. **Personal Assistant Workflow** (`personal-assistant-workflow.json`) ⭐ NEW
   - Smart voicemail for individuals
   - Handles calls when unavailable
   - Urgency detection (urgent vs regular)
   - SMS + email notifications
   - Works for both work & personal calls
   - Perfect for 9-5 workers with side clients

4. **Setup Documentation** (this file)
   - Step-by-step configuration
   - API credentials guide
   - Vapi assistant templates
   - Troubleshooting

---

## 🚀 Quick Start

### Prerequisites

- **N8N instance** (self-hosted or cloud)
- **Vapi account** (https://vapi.ai)
- **GoHighLevel CRM** (optional, can swap for other CRMs)
- **Twilio** (for SMS, optional)
- **Google Sheets** (for lead list, can use Airtable instead)

### Step 1: Import Workflows

1. Open your N8N instance
2. Click **Workflows** → **Import from File**
3. Import **both** JSON files:
   - `inbound-workflow.json`
   - `outbound-workflow.json`

### Step 2: Configure Environment Variables

Add these to your N8N environment (Settings → Environment Variables):

```bash
# Vapi
VAPI_API_KEY=your_vapi_api_key_here
VAPI_ASSISTANT_ID=your_assistant_id_here  # Outbound assistant
VAPI_PHONE_NUMBER_ID=your_vapi_phone_number_id

# GoHighLevel CRM
GHL_API_KEY=your_ghl_api_key
GHL_LOCATION_ID=your_location_id

# Twilio (for SMS)
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_NUMBER=+1234567890

# Google Sheets (for lead list)
GOOGLE_SHEET_ID=your_google_sheet_id
```

### Step 3: Set Up Vapi Webhook (Inbound Only)

1. In N8N, open the **Inbound workflow**
2. Click the **Webhook node** → copy the **Production URL**
   - Example: `https://your-n8n.com/webhook/vapi-inbound`
3. Go to **Vapi Dashboard** → **Phone Numbers** → **Your Number**
4. Under **Server URL**, paste your N8N webhook URL
5. **Save**

Now when calls end, Vapi will send data to N8N automatically.

### Step 4: Activate Workflows

1. **Inbound**: Toggle **Active** (always-on webhook)
2. **Outbound**: Toggle **Active** (runs hourly during business hours)

---

## 🎙️ Vapi Assistant Setup

### Inbound Assistant (Call Qualification)

Create an assistant in Vapi with this configuration:

**Name:** Elite Systems AI - Inbound Qualifier

**System Prompt:**
```
You are an AI assistant for Elite Systems AI, an automation agency that helps service businesses save time with AI and automation.

Your job is to:
1. Greet the caller warmly
2. Ask what brought them to call today
3. Qualify them by asking:
   - What type of business do they run?
   - What manual tasks are taking up most of their time?
   - Are they currently using any automation?
   - What's their timeline to implement solutions?
4. If qualified (service business, 5+ employees, clear pain point):
   - Offer to book a free strategy call
   - Collect their name, phone, email
   - Confirm booking details
5. If not qualified:
   - Thank them for calling
   - Offer to send helpful resources via email

Be conversational, helpful, and professional. Keep responses under 20 seconds.
```

**Voice:** `jennifer` (or your preferred Vapi voice)

**First Message:** "Hi! Thanks for calling Elite Systems AI. What can I help you with today?"

**End Call Criteria:**
- Booking confirmed
- Lead says they're not interested
- More than 5 minutes elapsed

**Analysis Configuration:**
- Enable **Call Summary**
- Enable **Success Evaluation**
- Success criteria: "Lead booked an appointment or provided contact details"

---

### Outbound Assistant (Prospecting)

**Name:** Elite Systems AI - Outbound Prospector

**System Prompt:**
```
You are calling on behalf of Elite Systems AI, an agency that helps service businesses automate repetitive tasks and save 10-20 hours per week.

Your goal is to:
1. Introduce yourself briefly: "Hi {{first_name}}, this is [AI name] calling from Elite Systems AI. Do you have a quick minute?"
2. If yes, pitch: "We help {{business_type}} businesses like yours automate tasks like lead follow-up, scheduling, and data entry. Most of our clients save 15+ hours a week. Would a quick 15-minute demo be valuable?"
3. If interested: Book a meeting time or send a calendar link
4. If not interested: "No worries! Can I send you a quick case study showing how we helped a similar business?"
5. Always be polite and respect their time. If they ask to be removed, apologize and hang up.

Keep your responses under 15 seconds. Sound natural and conversational.
```

**Voice:** `mark` (professional, warm male voice)

**First Message:** "Hi {{first_name}}, this is calling from Elite Systems AI. Do you have a quick minute?"

**Max Call Duration:** 3 minutes

**Analysis:**
- Success criteria: "Lead agreed to a meeting or requested more information"

---

## 📋 Google Sheets Setup (Outbound Leads)

### Create Your Lead Sheet

1. Create a new Google Sheet
2. Name it: **Outbound Leads - Elite Systems AI**
3. **Sheet name:** `Leads`

**Columns:**

| Column | Header           | Example              |
|--------|------------------|----------------------|
| A      | Name             | John Smith           |
| B      | Phone            | +61412345678         |
| C      | Status           | uncalled             |
| D      | Last Called Date | 2026-02-14 09:30     |
| E      | Notes            | Service business     |

**Status values:**
- `uncalled` - Not yet called
- `called` - Call initiated (auto-updated by workflow)
- `qualified` - Interested, booked meeting
- `unqualified` - Not interested
- `no-answer` - Didn't pick up

### Connect to N8N

1. In N8N, go to **Credentials** → **Add Credential**
2. Select **Google Sheets API**
3. Authorize your Google account
4. Copy the **Sheet ID** from your Google Sheets URL:
   - URL: `https://docs.google.com/spreadsheets/d/ABC123xyz/edit`
   - Sheet ID: `ABC123xyz`
5. Add to environment variables: `GOOGLE_SHEET_ID=ABC123xyz`

---

## 🔧 Workflow Configuration

### Inbound Workflow Customization

**Change CRM:**

Replace the `Add to GHL` nodes with your CRM's API:

- **HubSpot**: Use `hubspot.createContact` node
- **Salesforce**: Use `salesforce.create` node
- **Airtable**: Use `airtable.create` node

**Change SMS Provider:**

Replace Twilio with:
- **ClickSend**: Use `clicksend.sendSMS` node
- **MessageBird**: Use `messagebird.send` node

**Disable Auto-Booking:**

Remove the `Book Calendly Appointment` node if you prefer manual booking.

---

### Outbound Workflow Customization

**Change Schedule:**

Edit the **Schedule Trigger** node:

```cron
0 9-17 * * 1-5  # Hourly, 9am-5pm, Mon-Fri (current)
0 10,14 * * 1-5 # Twice daily (10am, 2pm)
0 9 * * 1-5     # Once daily (9am)
```

**Change Lead Source:**

Replace **Google Sheets** with:

- **Airtable**: Use `airtable.getAll` node
- **GoHighLevel**: Use `goHighLevel.getContacts` node
- **CSV File**: Use `readBinaryFile` + `convertToJSON` nodes

**Adjust Call Volume:**

Edit the **Limit** node:
- `10 calls/hour` = 80 calls/day (current)
- `5 calls/hour` = 40 calls/day (conservative)
- `20 calls/hour` = 160 calls/day (aggressive)

---

## 📊 How It Works

### Inbound Flow

```
1. Lead calls your Vapi phone number
2. Vapi assistant answers and qualifies
3. Call ends → Vapi sends webhook to N8N
4. N8N processes:
   ├─ If QUALIFIED:
   │  ├─ Add to GHL as "qualified-lead"
   │  ├─ Send SMS with booking link
   │  └─ Email alert to Zac
   └─ If UNQUALIFIED:
      ├─ Add to GHL as "nurture-sequence"
      └─ No further action
5. N8N confirms receipt to Vapi (200 OK)
```

### Outbound Flow

```
1. Schedule triggers (every hour, 9am-5pm)
2. Fetch uncalled leads from Google Sheets
3. Limit to 10 leads (rate limiting)
4. For each lead:
   ├─ Initiate Vapi call
   ├─ Update sheet status to "called"
   ├─ Wait 5 seconds (rate limit)
   └─ Continue to next lead
5. Send batch summary email
6. Wait for next hour
```

**Call Results:**

Vapi sends results to the **inbound webhook** (same as manual calls):
- Qualified → Added to CRM + booked
- Unqualified → Added to nurture
- No answer → Manually retry later

---

## 🔐 Security Best Practices

### Protect Your Webhooks

Add **authentication** to your N8N webhook:

1. Edit the **Webhook node**
2. Under **Authentication**, select **Header Auth**
3. Set header: `X-Webhook-Secret`
4. Set value: `your-secret-key-here`
5. In Vapi → **Server URL**, add header:
   - `X-Webhook-Secret: your-secret-key-here`

### Use Environment Variables

**Never hardcode** API keys in workflows. Always use:

```
{{ $env.VAPI_API_KEY }}
```

### Limit Webhook Access

Use N8N's **IP whitelisting** (if available) to only accept webhooks from Vapi's IPs.

---

## 🐛 Troubleshooting

### Inbound Calls Not Reaching N8N

**Check:**
1. Webhook URL is correct in Vapi dashboard
2. N8N webhook node is **active** (green checkmark)
3. Firewall allows HTTPS traffic on port 443
4. SSL certificate is valid (Vapi requires HTTPS)

**Test:**
```bash
curl -X POST https://your-n8n.com/webhook/vapi-inbound \
  -H "Content-Type: application/json" \
  -d '{"message": {"type": "call.ended", "customer": {"number": "+61412345678"}}}'
```

You should see: `{"success": true}`

---

### Outbound Calls Not Triggering

**Check:**
1. Schedule trigger is **active**
2. Google Sheets has leads with `status = "uncalled"`
3. Phone numbers are in E.164 format: `+61412345678`
4. `VAPI_API_KEY` is set in environment variables

**Manual Test:**
1. Open the workflow
2. Click **Execute Workflow** (manual trigger)
3. Check execution log for errors

---

### Leads Not Added to GHL

**Check:**
1. GHL API credentials are correct
2. API key has `contacts.write` permission
3. Location ID is correct
4. Custom fields exist in GHL (or remove them)

**Error: 401 Unauthorized**
→ Regenerate your GHL API key

**Error: 404 Not Found**
→ Wrong location ID or endpoint URL

---

### SMS Not Sending

**Check:**
1. Twilio credentials are correct
2. `TWILIO_PHONE_NUMBER` is verified
3. Recipient phone is in E.164 format
4. Twilio account has credit

**Alternative:**
Use **ClickSend** or **MessageBird** instead of Twilio.

---

## 📈 Scaling Tips

### Handle High Call Volume

If you're doing **100+ outbound calls/day**:

1. **Stagger batches** across the day:
   ```cron
   0 9,11,13,15,17 * * 1-5  # 5 batches/day
   ```

2. **Use multiple Vapi assistants** (load balancing)

3. **Split lead lists** by geography/timezone

### Optimize for Conversions

**Track metrics:**
- Call duration (longer = more engaged)
- Qualification rate (% marked as qualified)
- Booking rate (% that book a meeting)

**A/B test:**
- Different assistant voices
- Different opening lines
- Different qualification questions

**Review transcripts weekly:**
- Identify objections
- Refine assistant prompts
- Train on edge cases

---

## 💰 Cost Breakdown

### Vapi Pricing (as of 2026)

- **Inbound calls**: $0.08/min
- **Outbound calls**: $0.15/min
- **Average call**: 3 minutes

**Example:**
- 50 outbound calls/day × 3 min × $0.15 = **$22.50/day**
- 10 inbound calls/day × 3 min × $0.08 = **$2.40/day**
- **Total**: ~$25/day = **$750/month**

**ROI:**
- If 1 qualified lead = $1,000 value
- And you close 10/month from voice AI
- ROI = ($10,000 - $750) / $750 = **1,233% ROI**

### Other Costs

- **N8N**: $20-50/month (self-hosted) or free (Railway/Docker)
- **Twilio SMS**: $0.0075/message (~$50/month for 5,000 SMS)
- **GoHighLevel**: $97-297/month (CRM)

**Total stack**: ~$900-1,200/month

---

## 🔄 Maintenance Checklist

### Daily
- [ ] Check execution logs for errors
- [ ] Review qualified lead notifications
- [ ] Listen to 2-3 call recordings (Vapi dashboard)

### Weekly
- [ ] Update lead list (add new leads to Google Sheets)
- [ ] Review qualification rate (% qualified)
- [ ] Adjust assistant prompts if needed

### Monthly
- [ ] Analyze call metrics (duration, success rate)
- [ ] A/B test new assistant versions
- [ ] Review costs vs. revenue generated

---

## 🎓 Advanced Features

### Add Call Recording to CRM

Modify the **Inbound workflow**:

1. After `Extract Call Data`, add HTTP Request node:
   - URL: `{{ $json.message.recordingUrl }}`
   - Method: GET
   - Save to binary
2. Upload to GHL as attachment:
   - Use `goHighLevel.uploadFile` node

### Sentiment Analysis

Add **sentiment scoring** to know lead mood:

1. After call ends, send transcript to OpenAI:
   ```json
   {
     "model": "gpt-4",
     "messages": [{
       "role": "user",
       "content": "Rate this call transcript sentiment (1-10): {{ $json.transcript }}"
     }]
   }
   ```
2. Store sentiment score in CRM

### Multi-Language Support

Create **multiple assistants** per language:

- English assistant (default)
- Spanish assistant (`es-ES`)
- French assistant (`fr-FR`)

Route based on detected language or lead metadata.

---

## 📦 Export & Share

### Push to GitHub

```bash
cd /data/.openclaw/workspace/vapi-voice-ai
git init
git add .
git commit -m "Vapi Voice AI N8N Templates - Inbound & Outbound"
git remote add origin https://github.com/YOUR-USERNAME/vapi-voice-ai-n8n.git
git push -u origin main
```

### Share with Clients

1. **Duplicate workflows** in N8N
2. **Export as JSON** for each client
3. **Customize** assistant prompts per client
4. **Deliver** via Google Drive or GitHub

---

## 🦞 Created By

**Claw** - Elite Systems AI's AI Assistant

Built for **Zac Nielsen** and the Elite Systems AI team.

**Questions?** zac@elitesystems.ai

---

## 📝 License

MIT License - Free to use, modify, and distribute.

**Attribution appreciated** but not required.

---

**Status:** ✅ Ready for production

**Version:** 1.0

**Last Updated:** 2026-02-14
