# Lead Dashboard & Automation Demo

Two interactive demo pages showing how a lead-response automation works for a real estate agency: what happens the moment an inquiry arrives, and what the agency sees afterwards.

**Live demo**

- [1. How a lead comes in](https://laibapafaftab-debug.github.io/lead-dashboard/demo.html) (automation walkthrough)
- [2. What the agency sees](https://laibapafaftab-debug.github.io/lead-dashboard/) (lead dashboard)

## What's inside

| File | What it is |
| --- | --- |
| `demo.html` | A simulated automation pipeline. Fill in a lead, press **Run automation**, and watch it go through four steps: inquiry received, read and classified (hot, warm or cool), record created in a CRM, agent alerted with a follow-up sent. |
| `index.html` | A lead dashboard with summary numbers (leads, hot leads, average first reply, leads waiting), a leads-per-day chart, filters by urgency, search, and a stage selector for each lead. |

## Important: this is a demo

- All data is **sample data**. Nothing is saved, and no emails or messages are sent.
- In `demo.html`, lead sorting uses simple keyword rules. A real build would use an AI model inside the workflow.
- Stage changes in the dashboard are not saved and reset on refresh.

## Run it locally

No build step and no dependencies. Download the files and open `index.html` or `demo.html` in a browser.

## Connect real leads

In `index.html`, the sample data comes from one function, `loadLeads()`. Replace it with a `fetch()` to your own database or an n8n webhook that returns leads in the same shape:

```js
{
  id, name, email, source, interest, message,
  level: "hot" | "warm" | "cool",
  stage: "new" | "contacted" | "viewing" | "closed",
  minAgo,        // minutes since the inquiry arrived
  responseMin    // minutes to first reply, or null if not replied yet
}
```

## Tools used in this kind of workflow

- **n8n** connects the form, the AI, the CRM and the email
- **An AI model** reads each message and rates how serious the lead is
- **Airtable** stores every lead in one searchable place
- **Calendly** lets hot leads book a viewing without back-and-forth

## Built with

Plain HTML, CSS and JavaScript. Fonts are loaded from Google Fonts. Hosted on GitHub Pages.

## Want this for your agency?

I build this system around your forms, your CRM and your follow-up style. Setup usually takes 3 to 5 days.

- [Chat on WhatsApp](https://wa.me/923248957840?text=Hi%20Laiba%2C%20I%20saw%20your%20automation%20demo%20and%20I%27m%20interested.)
- [Order on Fiverr](https://www.fiverr.com/s/1qr5Ra9)

Built by **Laiba Aftab** (AuraStudio.Pro) · [Portfolio](https://laibapafaftab-debug.github.io/)
