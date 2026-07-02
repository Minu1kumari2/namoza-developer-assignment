# Task 3 — Integration Design: Landing Page → HubSpot → WhatsApp → Google Ads

## End-to-End Architecture

When a patient submits the consultation form, the form does **not** call HubSpot's native 
embed or a Zapier/Make automation directly. Instead, the form submits to a lightweight 
serverless function (e.g., a Vercel or Netlify Function, or a small Node/Express endpoint) 
that I control. This function makes **direct, synchronous API calls** to each downstream 
system in this order:

1. **HubSpot Contacts API** (`POST /crm/v3/objects/contacts`) — search for an existing 
   contact by phone number first; if found, update it (`PATCH`); if not, create a new one 
   with Name, Phone, Clinic Preference, Source = "Google Ads - Consultation Landing Page", 
   and Lead Status = "New Enquiry".
2. **Karix WhatsApp Business API** — fire the confirmation message to the patient's number 
   in parallel with step 1 (not after it), so a slow HubSpot response never delays the 
   WhatsApp SLA.
3. **Google Ads Conversion** — fire via the Google Ads Enhanced Conversions API (or a 
   GTM server-side container) once the HubSpot write succeeds, since this conversion 
   should only fire on confirmed successful lead capture, not a failed submission.

**Why a direct API call over Zapier/Make/native embed:** Zapier and Make's standard 
(non-webhook) triggers rely on polling, which by default checks every 1–15 minutes 
depending on plan tier — this alone could blow the 2-minute WhatsApp SLA before the 
automation even starts. A custom backend function gives full, synchronous control over 
sequencing, retries, and error handling, and avoids paying for a third-party automation 
tool's premium tier just to get near-instant triggers. HubSpot's native form embed is 
also ruled out because it only handles the HubSpot write — it has no native way to also 
trigger WhatsApp and Google Ads conversions in the same flow.

## Biggest Failure Point: Phone-Number Deduplication in HubSpot

HubSpot's default contact deduplication is based on **email**, not phone number. Since 
this form only collects Name and Phone (no email), HubSpot will not automatically detect 
that two submissions belong to the same person, or correctly separate two different 
patients who happen to submit from the same phone number (e.g., a shared family phone).

**Fallback:** Before creating a contact, the integration always does a `GET` search 
against a custom, indexed "Phone Number" property (set as HubSpot's unique identifier 
for this object) rather than relying on HubSpot's built-in email-based dedup. If a match 
is found, the system does not blindly overwrite the existing contact's name — instead, 
it appends a new "Enquiry" activity/note to the existing contact's timeline and updates 
Lead Status only if the previous enquiry is already closed. This preserves history 
instead of silently discarding a prior patient's identity if a phone number is reused 
by a different family member.

## What Could Break the 2-Minute WhatsApp SLA, and Monitoring

Potential failure points: Karix API rate limits or downtime, a slow/blocking HubSpot 
API call executed *before* the WhatsApp call (sequential dependency), network timeouts, 
or serverless cold-start latency on the function itself.

**Fix:** Run the HubSpot write and the WhatsApp send in parallel (not sequentially), so 
neither blocks the other. Add a retry with exponential backoff (e.g., 3 attempts) 
specifically on the Karix call, since WhatsApp delivery is the most time-sensitive step.

**Monitoring:** Log a timestamp at form-submit and at WhatsApp-send-confirmed for every 
request, and track P95 latency between these on a small dashboard. Set up an alert 
(e.g., a webhook posting to Slack) if any single request exceeds 90 seconds, giving a 
buffer before the 2-minute SLA is actually breached, so the team can investigate before 
patients are affected.