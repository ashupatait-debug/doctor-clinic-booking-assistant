# Doctor Clinic Booking Assistant

An AI-powered appointment management demo built with n8n and Google Gemini. The assistant is designed to help clinics handle scheduling through natural-language conversations and Google Sheets.

## Features

- Conversational patient registration and appointment booking.
- Availability checks based on clinic hours, blocked periods and existing appointments.
- Seven-day scheduling window with 60-minute slots.
- Upcoming appointment lookup, rescheduling and cancellation.
- User confirmation before appointment changes.
- Payment preference recording (cash or Stripe), without processing payments.
- Appointment and patient record management in Google Sheets.

## Technology Stack

- n8n AI Assistant and n8n Chat
- Google Gemini (`google/gemini-3.5-flash-lite`, as specified in the export)
- Google Sheets OAuth2
- n8n Date & Time tool (Asia/Kolkata)

## Booking Flow

Customer inquiry → Patient details → Availability check → Date and time selection → Payment preference → User confirmation → Save appointment → Booking acknowledgment.

## Tools

| Tool | Purpose |
| --- | --- |
| get_current_datetime | Retrieve current date and time |
| read_patients | Read patient records |
| read_appointments | Read appointment records |
| read_config | Read clinic hours and blocked periods |
| add_patient | Create a patient record |
| add_appointment | Save a booking |
| update_appointment | Reschedule or cancel a booking |

## Setup

1. Use the included assistant JSON in a compatible n8n assistant environment.
2. Configure a supported Gemini model and connect your own credentials.
3. Create a dedicated demo spreadsheet with the following tabs and headers:

| Tab | Headers |
| --- | --- |
| Patients | patient_id, whatsapp_number, name, age, gender |
| Appointments | appointment_id, patient_id, whatsapp_number, date, time, payment_method, payment_status, status, stripe_payment_intent |
| Config | key, value |

4. Replace `YOUR_SPREADSHEET_ID` and select the appropriate tabs in each Google Sheets tool. Reconnect OAuth2 credentials.
5. Set `working_hours` in Config (e.g. `10:00-18:00`). Optional `not_available` rows use `YYYY-MM-DD HH:MM to HH:MM`.
6. Test booking, rescheduling and cancellation with fictional records in n8n Chat.

## Business Value

Designed to reduce repetitive scheduling work, organize appointment records and provide a consistent conversational booking experience.

## Demo Scope and Limitations

This is a portfolio demo, not a production healthcare system. WhatsApp is listed in the export but has no connected credential. Stripe payments are not implemented; only payment preference is recorded. The assistant does not diagnose or prescribe medication. Identity verification, access controls, privacy compliance, and concurrency-safe booking must be implemented and validated before real-world use. Use fictional patient records only. The sanitized export has not been import-tested or execution-tested.

## Repository Files

- `doctor-clinic-booking-assistant-public.json` — sanitized n8n assistant configuration.
- `README.md` — project documentation.

Private spreadsheet identifiers, URLs and credential references have been removed from the public export. Reconfiguration is required before use.
