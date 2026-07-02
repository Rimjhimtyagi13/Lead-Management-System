# Lead Management System with Real-Time Email Confirmation

A fully functional, single-page Lead Management System built with pure HTML, CSS, and JavaScript — no backend, no server, no frameworks required.

---

##  Live Demo

Deployed on Netlify — open the link, submit the form, and a real confirmation email lands in the lead's inbox instantly.

---

##  Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Email Service | EmailJS SDK |
| Storage | Browser LocalStorage API |
| Icons | Tabler Icons |
| Fonts | Google Fonts (Inter) |

---

##  Features

- **Lead Capture Form** — collects name, email, phone, company, and requirement with full client-side validation
- **Real-Time Email** — sends a personalized confirmation email to the lead's inbox the moment they submit the form
- **Auto Tracking ID** — generates a unique `trk_xxxxxxxx` ID for every lead submission
- **Live Dashboard** — displays all leads with email delivery status, open status, and click tracking
- **Activity Log** — timestamped log of every action taken in the system
- **Hero Stats** — live counters for total leads, emails sent, and pending follow-ups
- **Responsive UI** — works on desktop and mobile browsers
- **No Backend Needed** — everything runs in the browser using EmailJS for email delivery

---

##  Project Structure

```
lead_management_final.html   # Single self-contained file (HTML + CSS + JS)
README.md
```

---

##  How It Works

1. User fills in the lead capture form and clicks **Submit**
2. JavaScript validates all fields and generates a unique tracking ID
3. EmailJS SDK fires a `send()` call with the lead's details as template variables
4. The lead receives a personalized confirmation email within seconds
5. The lead is saved to browser storage and appears on the dashboard

---

##  Email Integration (EmailJS)

Email sending is powered by [EmailJS](https://www.emailjs.com/) — a client-side email service that requires no backend.

**Template variables used:**

| Variable | Description |
|---|---|
| `{{to_name}}` | Lead's full name |
| `{{to_email}}` | Lead's email address (recipient) |
| `{{requirement}}` | Lead's message / requirement |
| `{{company}}` | Lead's company name |
| `{{track_id}}` | Auto-generated tracking ID |

---

##  Running Locally

Since this is a single HTML file, you cannot open it directly via `file://` — EmailJS requires an `http://` origin.

**Option 1 — VS Code Live Server**
```
Right-click the HTML file → Open with Live Server
```

**Option 2 — Terminal**
```bash
npx serve .
# Open http://localhost:3000
```

**Option 3 — Deploy to Netlify**

Drag and drop the HTML file at [app.netlify.com/drop](https://app.netlify.com/drop) and share the generated URL.

---

##  Dashboard Overview

| Metric | Description |
|---|---|
| Total Leads | All leads submitted via the form |
| Emails Sent | Leads that received a confirmation email |
| Pending | Leads awaiting follow-up |

---

##  Notes

- Confirmation emails may land in **spam/junk** on first send — this is normal for new EmailJS accounts
- Lead data is stored in the browser — clearing browser data will reset the dashboard
- EmailJS free tier allows **200 emails/month**
