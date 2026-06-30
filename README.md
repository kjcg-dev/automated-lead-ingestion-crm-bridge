# Automated Lead Ingestion CRM Bridge

Connects your Typeform lead forms directly to ActiveCampaign — automatically creating or updating contacts the moment someone submits a form, complete with tags that trigger your follow-up sequences instantly. No manual CRM entry, no delayed follow-ups.

## How it works

The automation watches a Typeform account for new, fully completed submissions (`typeform:WatchResponses`). Submitted answers — name, email, phone, and any custom fields — are mapped and used to create or update a matching contact record in ActiveCampaign (`activecampaign:upsertContact2024`), so duplicate submissions update an existing profile rather than creating clutter.

The contact's list status is then updated (`activecampaign:UpdateContactListStatus`) and relevant tags are applied (`activecampaign:AddTagToContact`), automatically triggering whatever nurture sequence or sales pipeline the business has configured around that tag — all without anyone manually touching the CRM.

## Use case

Built for businesses running lead generation through web forms who need new leads to land directly in their CRM, properly tagged and ready for follow-up, the moment they convert. Removes the lag between form submission and CRM entry that often costs businesses their fastest follow-up window.

## Tech stack

- Make.com (scenario automation)
- Typeform API (form submission trigger)
- ActiveCampaign API (contact upsert, list status, tagging)

## Author

Kevin Gracias — Automation Specialist
