# Pawfect AI Receptionist

Pawfect AI Receptionist is a portfolio project for a fictional pet grooming
studio. It uses ElevenLabs and n8n to collect booking details by voice, check
live Google Calendar availability, prevent double bookings, create confirmed
appointments, log bookings in Google Sheets, and send Gmail notifications.

## Project structure

```text
n8n/
  Dockerfile
  fly.toml
workflow/
  Pawfect - Book Appointment.json
  Pawfect - Send Demo Code.json
```

The n8n workflow exports in this repository are public-safe templates. Personal
email addresses, Google resource IDs, n8n credential references, and instance
metadata have been removed. Import the workflows into n8n, reconnect your own
credentials, and select your own Calendar, Sheet, and notification recipient.

## Services

- ElevenLabs Conversational AI
- n8n
- Google Calendar
- Google Sheets
- Gmail
- Fly.io
- Vercel

## Configuration

The Fly configuration contains only non-secret runtime settings. Store API
keys, OAuth credentials, webhook authentication values, and other secrets in
their deployment platforms. Never commit real credentials or `.env` files.

The public portfolio page and Vercel proxy live in the separate
[`aicee/personal-site`](https://github.com/aicee/personal-site) repository.
