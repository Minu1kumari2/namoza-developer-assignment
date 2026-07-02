# OrthoNow — GTM Event Tracking Schema

## 1. Event Schema Table

| Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|---|---|---|---|
| `booking_step_1_complete` | Custom Event (dataLayer push) | step_number, clinic_location, specialty | Funnel Exploration, Booking Funnel Audience |
| `booking_step_2_complete` | Custom Event (dataLayer push) | step_number, preferred_date, phone_provided | Funnel Exploration |
| `booking_step_3_confirmed` | Custom Event (dataLayer push) | step_number, clinic_location, booking_id | Conversions, Google Ads import |
| `call_now_click` | Click Trigger (Just Links, matches CSS class `.call-now-btn`) | page_location, clinic_name, button_position | Engagement report, Call Click Audience |
| `whatsapp_widget_open` | Click Trigger on floating widget element | page_location, device_category | Engagement report |
| `patient_guide_download` | Form Submission Trigger on gated form | form_location, lead_source, file_name | Conversions |
| `clinic_page_view` | Page View Trigger, condition: Page Path contains `/clinics/` | clinic_name, city, page_location | Location Performance report |
| `blog_scroll_depth` | Built-in Scroll Depth Trigger (25/50/75/90%) | percent_scrolled, article_title, page_location | Engagement / Content report |

---

## 2. Booking Form Funnel Tracking (3 Steps)

GTM cannot natively detect progress through a multi-step JavaScript form — there's no click
or page-view GTM can listen to that reveals "step 2 completed." This state only exists inside
the front-end app's JavaScript. So each step transition must be manually pushed to `dataLayer`
by the front-end developer at the moment that step's validation succeeds (e.g., inside the
"Next" button's onClick handler, right before advancing to the next step).

GTM then listens for these pushes using a **Custom Event trigger** matching each `event` name below.

### Step 1 — Location + Specialty Selected
\`\`\`json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar",
  "specialty": "Knee Pain"
}
\`\`\`

### Step 2 — Contact Details Entered
\`\`\`json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "contact_details_entered",
  "preferred_date": "2026-07-05",
  "phone_provided": true
}
\`\`\`

### Step 3 — Booking Confirmed
\`\`\`json
{
  "event": "booking_step_complete",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "Indiranagar",
  "booking_id": "OB-10231"
}
\`\`\`

**GTM setup:** One Custom Event trigger listening for `event = booking_step_complete`,
firing a GA4 Event tag that reads `step_number` and `step_name` as event parameters.
Step 3 is additionally marked as a Conversion in GA4.

**Surfacing drop-off in GA4:** Build a **Funnel Exploration** report with three steps
(step_number = 1 → 2 → 3), funnel type set to "closed" (not open) so true abandonment
is visible at each step rather than any entry point. This shows exactly what % of users
who complete step 1 fail to reach step 2, and step 2 to step 3 — the actual drop-off rate
performance marketing needs.

---

## 3. Google Ads Conversion Import

**Recommended event: `booking_step_3_confirmed`**

This is the closest event to an actual completed patient booking, making it the strongest
signal of real business value. Compared to alternatives:
- `call_now_click` — high false-positive rate; a click doesn't guarantee a call happened
- `patient_guide_download` — too early in the funnel, low purchase intent
- `booking_step_3_confirmed` — user has committed to a specific clinic and confirmed
  intent to be contacted; this is the cleanest, lowest-noise signal for Google Ads'
  bidding algorithm (Smart Bidding) to optimize toward.