# Clinic Scheduling Automation System (n8n)

Automation system composed of three workflows responsible for scheduling, rescheduling, and canceling clinic appointments.

---

## 🔹 Workflow 1 — Automatic Scheduling

Responsible for receiving appointment requests from patients and attempting to create the event automatically.

### 🎯 Objective
- Receive patient data  
- Check if automatic scheduling is possible  
- Create event in Google Calendar  
- Register information in spreadsheet  
- Send confirmation email  

### 🔁 Flow
- Input via Form Trigger / Webhook  
- Required fields validation  
- Protocol ID generation  
- Date and time normalization (ISO + Brazil timezone)  
- Create event in Google Calendar  
- Update main spreadsheet with:
  - status = Scheduled  
  - start_iso / end_iso  
  - event_id (Google Calendar ID)  
- Send confirmation email to patient  

### ✅ Result
The patient receives confirmation and the event appears automatically in the clinic’s calendar.

---

## 🔹 Workflow 2 — Rescheduling / Front Desk Handling

Used when:
- Automatic slot is not available  
- Front desk contacts the patient  
- Front desk manually defines a new time  

### 🎯 Objective
- Receive front desk decision (schedule or cancel)  
- Create or update event  
- Update spreadsheet status  
- Send email to patient  

### 🔁 Flow
- Front desk fills internal Google Form  
- Trigger detects new row  
- IF condition:
  - Schedule → create or update event  
  - Cancel → redirect to cancellation flow  
- Update spreadsheet:
  - status = Scheduled or Canceled  
- Send corresponding email  

---

## 🔹 Workflow 3 — Post-Scheduling Cancellation

Used when:
- Appointment is already confirmed  
- Patient contacts front desk requesting cancellation  

### 🎯 Objective
- Cancel existing Google Calendar event  
- Update spreadsheet status  
- Notify patient by email  

### 🔁 Flow
- Front desk fills Cancellation Form  
- Trigger detects new row  
- Search appointment by protocol ID  
- Retrieve saved event_id  
- Google Calendar → Delete Event  
- Update spreadsheet:
  - status = Canceled  
  - canceled_at  
- Send cancellation confirmation email  

---

## 🗂 Data Structure (Main Spreadsheet)

Main fields:
- id (protocol)  
- name  
- email  
- phone  
- start_iso  
- end_iso  
- status  
- event_id  
- created_at  
- updated_at  
- canceled_at  

---

## 🧠 Project Highlights
- Event-driven architecture  
- Unique protocol-based control  
- Safe cancellation using event_id  
- Brazil timezone standardization  
- Easy expansion to WhatsApp, Telegram, or Chatbots  
- Clear separation between automation and human decisions  

---

## 🚀 Technologies Used
- n8n (Self-hosted)  
- Google Forms  
- Google Sheets  
- Google Calendar  
- Gmail  
- JavaScript / Luxon (date handling)  

---

## 📈 Possible Improvements
- WhatsApp Cloud API integration  
- Automatic reminders before appointments  
- One-click confirmation buttons  
- Metrics dashboard  
- CRM or electronic medical record integration  
