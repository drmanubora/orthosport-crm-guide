# Orthosport CRM — Complete Role-Wise Staff User Guide

> **Live CRM Portal:** [`https://crm.threadsphysio.com`](https://crm.threadsphysio.com)  
> **Audience:** Every member of the Orthosport clinic team — **Admin**, **Reception Desk**, **Calling / BD Team**, **Doctors & Surgeons**, **Physiotherapists**, and **Accounts & Finance**.  
> Every step is written in plain, everyday language with real screenshots captured directly from the live CRM.

---

## Quick Jump — Pick Your Role

- [Getting Started (All Staff)](#getting-started-all-staff)
- [Role Permissions Matrix (At a Glance)](#role-permissions-matrix-at-a-glance)
- [1. Admin & Clinic Owner Guide](#1-admin--clinic-owner-guide)
- [2. Reception Desk Guide](#2-reception-desk-guide)
- [3. Calling Team / BD (Business Development) Guide](#3-calling-team--bd-business-development-guide)
- [4. Doctor / Orthopaedic Surgeon Guide](#4-doctor--orthopaedic-surgeon-guide)
- [5. Physiotherapist Guide](#5-physiotherapist-guide)
- [6. Accounts & Finance Guide](#6-accounts--finance-guide)
- [Official Clinic Reference (Doctors, Rates & Reverse Supplements)](#official-clinic-reference)
- [Quick Troubleshooting & FAQ](#quick-troubleshooting--faq)

---

## Role Permissions Matrix (At a Glance)

| Workflow / Screen | Admin | Reception Desk | Calling / BD Team | Doctor / Surgeon | Physiotherapist | Accounts |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Dashboard & KPIs** | Full Clinic | Desk Overview | Calling KPIs | Doctor Dashboard | Physio Overview | Finance Dashboard |
| **Staff & User Management** | Yes | — | — | — | — | — |
| **Register Walk-In / New Patients** | Yes | Yes *(Auto Round-Robin to Caller)* | Yes | — | — | — |
| **Master Patients Scope** | All Patients | All Patients | All Patients | All Patients | **Assigned Patients Only** | All Patients (Billing View) |
| **Unified Call Log & Click-to-Call (MCube + SIM)** | Yes | — *(Blocked)* | Yes | Lead Surgeon Only | — *(Blocked)* | — *(Blocked)* |
| **Fellowship Enquiries & Lead Transfer** | Yes | — | Yes | — | — | — |
| **WhatsApp Hub & Patient Chat** | Yes | — *(Hidden)* | Yes | Yes | — *(Hidden)* | — *(Hidden)* |
| **Follow-Ups (Patient & Fellowship)** | Yes | — *(Hidden)* | Yes | — | — *(Hidden)* | — *(Hidden)* |
| **OPD Check-In & ₹1,500 OPD Collection** | Yes | Yes | — | View | — | Yes *(if enabled)* |
| **Mark OPD Done** | Yes | Yes *(+ Upload Rx)* | Yes *(+ Upload Rx)* | Yes *(+ Generate Rx)* | — | — |
| **Digital Prescription Builder** | Yes | Reprint Only | Reprint Only | **Yes (OPD/IPD Linked)** | — | — |
| **Treatment Plans & Surgery / IPD Lifecycle** | Yes | View / Schedule | View | **Yes (Full Edit)** | View | View |
| **Transfer Patient to Physio (Round-Robin)** | Yes | Yes | Yes | Yes | — | — |
| **Physiotherapy Sessions & KOOS / IKDC** | Yes | Schedule & Collect | — | View / Book | **Full Edit (Own Patients)** | — |
| **Billing & Dual Collection (Razorpay + Proof)** | Yes | Yes | — | — | — *(Hidden)* | **Yes** |
| **Create / Edit / Archive Price Plans** | **Yes** | View Only | — | View Only | — | **Yes** |
| **Apply Discounts & Approve Refunds** | **Yes (Admin Only)** | — | — | — | — | Request Refund |
| **Reports (8 Clinic Domains)** | All 8 Domains | — | Calling / Follow-ups | All 8 Domains | Physio Only | Financial Only |

---

## Getting Started (All Staff)

### Signing In
1. Open Chrome or Edge and visit **`https://crm.threadsphysio.com`**.
2. Enter your **Email / Username** and **Password**, then click **Sign In →**.
3. If you forget your password, click **Forgot password? Reset via OTP** directly below the button.
4. For clinic data safety, sessions automatically lock after **30 minutes of inactivity**.

![Orthosport CRM Login Page](./screenshots/01_login.png)

### Top Bar Shortcuts (Available on Every Screen)
- **Global Search Bar**: Type any patient's **Name**, **10-digit Phone**, or **Patient ID** (e.g. `OS-2026-0001`) to open their profile instantly. *(Physiotherapists see only their own assigned patients here.)*
- **`+ Patient` Button**: Register a new patient from any screen *(Admin, Reception, Calling Team)*.
- **Light / Dark Mode Toggle (Sun / Moon Icon)**: Switch between dark and light theme anytime.
- **Notification Bell**: Live reminders for follow-ups, callbacks, and handoffs.

### The 7-Step Patient Care Journey
Every patient profile displays a plain-English **7-Step Care Journey** banner at the top so any team member knows immediately what is done and what comes next:
1. **Reports Received** — MRI / X-Ray reports received (e.g. on clinic WhatsApp `+91 93546 34022`).
2. **Intro Call** — Calling / BD team connected with the patient.
3. **OPD Visit** — Clinic or Video OPD consultation scheduled / completed.
4. **OPD Fee (₹1,500)** — Consultation fee settled via Razorpay or Payment Proof.
5. **Treatment Plan** — Doctor advised Surgery (Direct or Pristyn Care), PRP/GFC, Stem Cell, Physiotherapy, or Medicines.
6. **Post-Treatment Call** — Automatic reception follow-up call after surgery or injection.
7. **Rehab & Physio** — Physiotherapy course assigned and recovery tracked.

### Dedicated Login Per Clinic Role
Every role in Orthosport CRM signs in with its own dedicated staff account (managed by Admin under **Users, Activity & Settings**), so every action, call, prescription, and receipt is accurately audited to the person who performed it:

| Clinic Role | Role Login Username / Email | Linked Doctor / Scope |
|---|---|---|
| **Admin** | `admin` (`admin@orthosports.in`) | Full clinic & settings access |
| **Reception Desk** | `reception` (`reception@orthosport.in`) | OPD queue, walk-ins, check-ins & payments |
| **Calling Team / BD** | `caller` (`caller@orthosport.in`) | IVR & SIM calls, WhatsApp, fellowships & follow-ups |
| **Doctor / Surgeon** | `drmanubora` (`drmanubora@orthosport.in`) | Linked to **Dr. Manu Bora** (OPD, Surgeries, Rx) |
| **Physiotherapist** | `physio` (`physio@orthosport.in`) | Linked to **Dr. Astha Singh (MPT)** (Assigned patients only) |
| **Accounts & Finance** | `accounts` (`accounts@orthosport.in`) | Billing, Razorpay/proof receipts, Price Plans & finance reports |
| **Clinic Manager** | `manager` (`manager@orthosport.in`) | Team oversight, calls, follow-ups & clinic reports |

*(Ask your Clinic Admin for your staff password — you can change your password anytime from your top-right profile menu or via **Forgot password? Reset via OTP**.)*

---

## 1. Admin & Clinic Owner Guide

**Who uses this role:** Clinic Owner (Dr. Manu Bora), Clinic Head, and System Administrators.  
**Main responsibility:** Full oversight of leads, surgeries, revenue, team accounts, Razorpay settings, price catalog, Android app distribution, and daily backups.

### 1.1 Executive Dashboard & Android App APK Download
Your **Dashboard** summarizes the entire clinic in real time:
- **Clickable KPI Cards**: Today Leads, OPD Done This Month, Active IPD, Discharged IPD, Today's OPD Queue, and OPD → IPD Conversion Rate. Click any tile or chart slice to jump directly into the exact matching list.
- **Orthopedic Care Pipeline**: Live count of patients in every stage from Lead to Recovered.
- **Android App Download Card**: Click **Download Latest APK** right from the Admin Dashboard to install or share the Orthosport Android Calling & Call-Sync app with your Calling Team.

![Admin Dashboard with KPIs, Pipeline, and Android APK Download](./screenshots/02_admin_dashboard.png)

### 1.2 Adding Staff & Setting Each Agent's MCube Phone Number
Open **Users, Activity & Settings** from the left sidebar:
1. Click **`+ Add User`** to create dedicated accounts for Receptionists, Calling Team executives, Physiotherapists, Doctors, Accounts officers, or Managers — each team member gets only the exact screens and permissions for their role.
2. **Important for Click-to-Call:** For every Calling Team / Manager / Admin user who places outbound calls, enter their **10-digit MCube Agent Phone Number** (matching the number registered in MCube). When they click **Call**, MCube rings this phone first and bridges the patient automatically.
3. For **Doctors** and **Physiotherapists**, link their user account to their clinical profile (`Dr. Manu Bora`, `Dr. Astha Singh`, etc.) so their calendar, prescriptions, and assigned physiotherapy patients sync automatically.
4. Use the **Login History** and **Activity Audit** tabs anytime to review sign-ins, discounts, refunds, and hidden notes.

![Admin Users, Staff Roles & MCube Agent Phone Configuration](./screenshots/04_admin_users_mcube.png)

### 1.3 Clinic Settings, Razorpay Setup & Automated Daily Backups
Click the **Clinic Settings & Backups** tab inside **Users, Activity & Settings**:
- **Clinic Identity & Defaults**: Update Clinic Display Name, GSTIN, Clinic WhatsApp Report Number (`+91 93546 34022`), Default OPD Fee (`₹1,500`), Post-Surgery/Post-Stem-Cell Rehab Call Delay Days, Max Admin Discount Cap (`%`), and Inactivity Auto-Logout Timer.
- **Role Payment Policies**: Control whether Reception can collect all payment categories (default: **All**) and whether Accounts can record payments directly in addition to creating bills.
- **Razorpay Payment Gateway Panel**:
  - Shows live status (`LIVE KEYS ACTIVE` / `TEST KEYS ACTIVE` / `KEYS MISSING IN .ENV`), Webhook Secret status, and WhatsApp Engage Auto-Send readiness.
  - Copy the **CRM Webhook URL** (`https://crm.threadsphysio.com/api/ortho/v1/webhooks/razorpay`) in 1 click to register it as an additional webhook in Razorpay Dashboard (safe to share your existing Arthroscopy Razorpay account — non-CRM payments are ignored automatically, and Razorpay SMS is disabled).
- **Automated Daily Backups**: Database + uploaded patient reports and payment proofs are backed up daily with 14-day retention; click **Run Backup Now** for an immediate snapshot.

![Admin Clinic Settings, Razorpay Webhook Setup Card & Backups](./screenshots/05_admin_clinic_settings_razorpay.png)

### 1.4 Reports Across All 8 Clinic Domains
Open **Reports (8 Domains)** to inspect and export Excel/PDF summaries across **IVR Calls**, **Fellowship**, **Follow-ups**, **OPD Visits**, **Treatment Plans & Surgeries**, **Physiotherapy**, **Payments & Revenue**, and **Reverse Supplements** with exact date-range, doctor, and staff filters.

![Admin Reports Across 8 Clinic Domains](./screenshots/06_admin_reports.png)

---

## 2. Reception Desk Guide

**Who uses this role:** Front-Desk Receptionists and Clinic Floor Coordinators.  
**Focused Workspace:** To keep the reception desk fast and clutter-free, **WhatsApp Hub**, **Follow-ups**, **IVR Call Logs**, and **Click-to-Call** are intentionally hidden for Reception. Reception focuses on walk-ins, OPD check-ins, ₹1,500 fee collection, prescription scan uploads, and post-treatment rehab payments.

### 2.1 Today's OPD Queue
Open **Reception Desk** from the left menu (your default home screen):
- View every patient booked for today (or pick another date with the date picker).
- Filter by **All** or **Needs desk action** (patients who haven't checked in, haven't paid the ₹1,500 OPD fee, or still need reports uploaded).
- Click the **`•••`** menu on any row to **Open patient profile**, **✓ Mark OPD Done (+ optional Rx upload)**, **Upload report / scan**, or **Download Receipt / Prescription PDF**.

![Reception Desk Today's OPD Queue](./screenshots/07_reception_opd_queue.png)

### 2.2 Registering Walk-In & Pristyn Care Patients (Auto Round-Robin to Callers)
1. Click **`+ Register / Pristyn Walk-In`** at the top right of Reception Desk (or **`+ Patient`** in the top bar).
2. Enter the patient's **10-digit Mobile Number** first — the CRM immediately checks for duplicates so existing patients reuse their same Patient ID without creating duplicate records.
3. Choose the **Lead / Referral Source** (`Pristyn Care`, `Walk-In`, `WhatsApp`, `IVR`, or `Referral`), enter Name, Age, Gender, Chief Complaint, and **Payer Type** (`Self-Pay` or `Insurance`).
4. Leave **Book Next OPD Slot & Check-In Now** toggled ON to assign them immediately into today's queue with **Dr. Manu Bora** or **Dr. Candra Babu Rajak**.
5. Click **Save & Check-In**.
   - **Automatic Caller Round-Robin:** Every new lead registered by Reception is **automatically assigned to the next Calling Team executive in fair round-robin order** (Caller A → Caller B → Caller C → Caller A), so no walk-in or Pristyn lead is ever left unassigned!

![Reception Walk-In and Pristyn Care Registration Modal](./screenshots/08_reception_walkin_modal.png)

### 2.3 Checking In & Collecting the ₹1,500 OPD Fee (Razorpay OR Upload Proof)
Click **`Collect ₹1,500`** on any waiting patient in the OPD Queue:
- **Prepaid Guard:** If the patient already paid their OPD fee earlier, the CRM automatically checks them in **without double-charging**.
- Otherwise, choose between **two simple payment methods** *(no Cash option anywhere in the CRM)*:
  1. **⚡ Accept via Razorpay (Auto-Verified — No Proof Upload Needed):**
     - Click **📱 Show QR on Screen** → a single-use, exact-₹1,500 Razorpay QR appears right on your monitor. The patient scans with GPay / PhonePe / Paytm. Within seconds, the screen flips to **✅ Payment Verified via Razorpay** and gives you the **Download Receipt PDF** button automatically!
     - Or click **🔗 Payment Link** → generates a `rzp.io` link with **Copy Link** (and auto-sends via Clinic WhatsApp when connected — **no SMS sent**).
  2. **📎 Upload Proof (POS Card Swipe / NEFT / External UPI):**
     - Pick mode (**UPI**, **Card**, or **Bank Transfer**), optionally type the UTR/Reference number, attach a photo/screenshot of the payment slip, and click **Check-In & Mark Paid** → instant **Receipt PDF**!

![Reception Check-In & OPD Fee Dual Modal — Razorpay OR Upload Proof](./screenshots/09_reception_opd_collect_dual.png)

### 2.4 Marking OPD Done & Uploading a Paper Prescription
Once the doctor finishes seeing the patient:
1. Click **`•••` → `✓ Mark OPD Done (+ optional Rx)`** on the OPD row (or inside the Patient Profile's `OPD, IPD & Rx` tab).
2. Optionally upload a photo/PDF scan of the handwritten prescription *(Reception and Calling Team upload Rx scans; only Doctors generate digital prescriptions)*.
3. Click **Confirm OPD Done**. You can always upload or add another prescription scan for that visit later.

### 2.5 Post-Treatment Rehab Calls & Rehab Session Payment (Auto Physio Round-Robin)
Switch to the **`Post-Treatment Calls & Rehab Payments`** tab at the top of Reception Desk:
- Whenever a patient finishes **Surgery (OT Done / Discharged)**, **Stem Cell Injection**, or a **3-Session PRP Package**, the CRM automatically places them in this queue after the configured recovery delay.
- **Step 1 — Log Call Outcome:** Click **Log Call** and pick the outcome (`Connected — Ready for In-Clinic Rehab`, `Outstation / Online Video Rehab`, `Home Visit Rehab`, `No Answer / Callback Later`, or `Declined / External Rehab`).
- **Step 2 — Collect Rehab Payment & Auto-Assign Physiotherapist:** Once ready, click **Collect Rehab Fee**, select the Physiotherapy package (e.g., 10 sessions or ₹3,000/session), leave Physiotherapist on **`Auto-Assign (Physio Team Round-Robin)`** (or pick a specific physiotherapist), and accept payment via **Razorpay (QR / Link)** or **Upload Proof**. The CRM automatically creates the active Physiotherapy Course and assigns the patient cleanly to the next physiotherapist!

![Reception Post-Treatment Calls and Rehab Session Payment Queue](./screenshots/10_reception_rehab_handoffs.png)

---

## 3. Calling Team / BD (Business Development) Guide

**Who uses this role:** Calling Executives, Patient Counsellors, and BD Team Members.  
**Main responsibility:** Handling inbound IVR & direct SIM calls, converting enquiries into OPD bookings, tracking Fellowship enquiries, managing WhatsApp chats & follow-ups, transferring leads between callers, and handing ready patients to Physiotherapy.

### 3.1 Unified Call Log (MCube IVR + Direct SIM Calls)
Open **IVR & Fellowship** from the left menu. Every call — whether through the clinic's **MCube IVR line** (`8062739849`) or a staff member's **Direct SIM** via the Android app — appears together in one color-coded list:
- **Blue Card / `MCUBE` badge** = Inbound or Outbound **MCube Cloud IVR** call.
- **Amber Card / `SIM` badge** = **Direct Mobile SIM** call synced automatically from the Orthosport Android app (including local call recordings when available!).
- **Top Stat Tiles (All Clickable):** Filter instantly by `Today's Calls`, `Unique Calls`, `Answered`, `Callback Answered`, `Missed`, `Ringing`, `Outbound`, or `Live Now`.
- **Click-to-Call:** Click the blue **Call** button on any row (or at the top of any Patient Profile). **Your own phone rings first** via MCube — pick up to connect automatically to the patient with full call recording.
- **Lead Type Bound Per Caller Number:** Switching a caller between **Patient** and **Fellowship** updates across **all** call rows for that phone number automatically (never just one single row!).
- **Play Recordings & Add Notes:** Click **▶ Play** to listen to any MCube or synced SIM recording, or click **Notes** to save conversation remarks.

![Calling Team Unified IVR & Direct SIM Call Log](./screenshots/11_caller_unified_calls.png)

### 3.2 Transferring a Lead to Another Caller (Caller-to-Caller Handoff)
Need to hand a patient or fellowship enquiry over to a teammate?
- **From the Call Log / Fellowship Table:** Use the **Assigned** dropdown on any call assigned to you (or unassigned) and pick your teammate's name.
- **From a Patient Profile:** Click the caller transfer control in the patient header to transfer ownership cleanly to another Calling Team member *(Callers can transfer their own or unassigned leads; they cannot steal a lead owned by another caller unless they are a Manager or Admin)*.

### 3.3 Fellowship Program Enquiries
Click the **`Fellowship Program`** tab inside **IVR & Fellowship**:
- View every doctor enquiring about Orthosport's Arthroscopy / Sports Medicine Fellowships in one dedicated workspace.
- Update Fellowship Status (`New` → `Contacted` → `Interested` → `Enrolled` / `Not Interested`), log fellowship notes, **Transfer to another Caller**, place a **Click-to-Call**, or click **Schedule Follow-Up** directly on the fellowship row!

![Calling Team Fellowship Program Tab](./screenshots/12_caller_fellowship_tab.png)

### 3.4 WhatsApp Hub
Open **WhatsApp** from the left menu (or click the floating green WhatsApp icon on any patient profile):
- Filter conversations by **Active Chats**, **Unread**, **My Leads**, **24h Open**, **Unassigned**, or **Resolved**.
- Reply directly in real time, send approved templates when the 24-hour window has closed, share MRI/report files, or click **Call** right from the chat header.

![Calling Team WhatsApp Hub](./screenshots/13_caller_whatsapp_hub.png)

### 3.5 Scheduling & Managing Follow-Ups (Both Patients & Fellowships)
Open **Follow-ups** from the left menu:
- Track ALL scheduled reminders for **both Patients AND Fellowship enquiries** in one clean list, with clear `PATIENT` and `FELLOWSHIP` badges and quick filters (`All`, `Patients`, `Fellowships`, `Overdue`, `Today`, `Upcoming`).
- **How to schedule a new follow-up:**
  - On any **Patient Profile**, click **`Mark Follow-Up`** in the top-right action bar.
  - On any **Fellowship row** (in the Fellowship Program tab), click **`Follow-Up`**.
  - Pick the date using the calendar picker and the exact time using the **interactive clock dial**, enter a short reason, and save.
- Mark completed follow-ups **Done** or **Snooze / Reschedule** directly from the list.

![Calling Team Follow-Ups Queue for Patients and Fellowships](./screenshots/14_caller_followups.png)

### 3.6 Patient Onboarding, OPD Booking, Rx Scan Upload & Physio Transfer
Open any patient profile from **Master Patients** or **IVR Calls**:
- Click **`Mark Intro Call Done`** on the Care Journey bar once you connect with the patient.
- Go to **`OPD, IPD & Rx`** to book a clinic or video OPD slot with **Dr. Manu Bora** or **Dr. Candra Babu Rajak**.
- After the visit, click **`Mark OPD Done`** and optionally upload a photo/PDF of the OPD prescription.
- If a patient is **Physio-Only** (or ready for post-surgery / post-injection rehab), click **`Transfer to Physio`** in the top action bar — the CRM assigns them automatically to the **Physiotherapy Team in round-robin order**!

![Calling Team Patient Profile with Click-to-Call, Mark Follow-Up, and Transfer to Physio](./screenshots/15_caller_patient_profile.png)

### 3.7 Using the Orthosport Android Companion App
Install the latest APK (downloaded by Admin from the Dashboard) on your work Android phone:
- Sign in with your regular CRM username and password.
- **Automatic Direct SIM Sync:** Whenever you make or receive a direct SIM call on your phone, the lightweight background service automatically syncs the call duration/status to the CRM (showing up in **Amber** in the Unified Call Log), **automatically creates a new lead** if that caller number isn't in the CRM yet, and **uploads the local call recording** if call recording is turned on on your phone!
- **Adding Call Notes on Mobile:** Open any call card, type your note, and tap the **Save** button to sync it instantly to the web CRM.

---

## 4. Doctor / Orthopaedic Surgeon Guide

**Who uses this role:** Orthopaedic Surgeons (e.g., **Dr. Manu Bora**, **Dr. Candra Babu Rajak**).  
**Main responsibility:** Viewing daily OPD + Surgery calendar, advising structured multi-path Treatment Plans, scheduling & updating Surgeries/IPDs, and generating official digital Prescriptions.

### 4.1 Doctor Calendar (OPD Appointments + Scheduled Surgeries Together)
Open **Doctor Calendar** from the left menu:
- Displays **both** your **OPD consultations** (In-Clinic & Video) **and your Scheduled Surgeries** in Day, Week, or Month views so you never have scheduling conflicts.
- Click any appointment or surgery block to jump straight to the patient's chart.

![Doctor Calendar Showing Both OPD Appointments and Surgeries](./screenshots/16_doctor_calendar.png)

### 4.2 Patient Profile & 7-Step Care Journey
Open any patient from your Calendar or **Master Patients**:
- Immediately inspect their **Chief Complaint**, **MRI / X-Ray Reports** (`Documents` tab), **Active Reverse Supplements**, **Medical History**, and **7-Step Care Journey** status.

![Doctor View of Patient Profile and 7-Step Care Journey](./screenshots/17_doctor_patient_journey.png)

### 4.3 Creating & Editing Multi-Path Treatment Plans
Click the **`Treatment Plan`** tab on a patient's profile:
- A single patient can have **one or multiple treatment paths** (for example: *ACL Reconstruction + Meniscus Repair* as **Primary**, plus a *12-Session Post-Op Physiotherapy Protocol* or *Reverse Supplements*).
- Click **`+ Add Treatment Plan`** and pick plain-English options:
  - **Surgery (Direct — Orthosport Hospital)** or **Surgery (Pristyn Care Partner)**
  - **PRP / GFC Injection Course**
  - **Adipose Stem Cell Therapy (2 / 3 / 4 Joints)**
  - **Physiotherapy / Rehab**
  - **Conservative / Medicines & Supplements Only**
- **Auto-Filled Rates & Custom Negotiated Quotes:** Picking any official clinic procedure auto-fills the standard price (e.g., ACL + Meniscus ₹3,50,000), and you can override it with a custom quote if negotiated.
- **Edit Anytime / Switch Primary:** Click **Edit** on any active plan to update the package, price, clinical notes, or surgeon, or click **Make Primary** to set which plan drives the active care journey.

![Doctor Multi-Path Treatment Plan Tab](./screenshots/18_doctor_treatment_plan.png)

### 4.4 Scheduling Surgery & Managing the Full IPD Lifecycle
Open **IPD Admissions** (or click **Schedule Hospital Admission** directly from a patient's Treatment Plan):
- Every surgery follows a strict, mistake-proof 4-step progression:
  1. **`Scheduled`** — Admission date, time (using the interactive clock dial), surgeon, hospital, ward type, and Self-Pay vs Insurance/TPA details saved (immediately appears on **Doctor Calendar**!).
  2. **`Admitted`** — Patient admitted to ward; actual admission date locked in.
  3. **`OT / Surgery Done`** — Enter the exact surgery date. **Built-in Date Safety Guard:** the calendar only lets you choose dates between the **Admitted Date and Today** (never before admission, never in the future!), and once marked OT Done, it **cannot accidentally revert back to Scheduled** — the only valid next step is **Discharge**.
  4. **`Discharged`** — Enter discharge date & summary notes. Marking a patient Discharged automatically queues their **Post-Surgery Rehab Call** on Reception Desk!

![IPD Admissions Lifecycle — Scheduled, Admitted, OT Done, and Discharged](./screenshots/19_doctor_ipd_lifecycle.png)

![Schedule Hospital Admission / Surgery Modal with Custom Date & Clock Pickers](./screenshots/20_doctor_schedule_surgery_modal.png)

### 4.5 OPD, IPD & Prescriptions Tab (Visit-Linked Prescriptions)
Click the **`OPD, IPD & Rx`** tab on a patient's profile:
- Every digital prescription is cleanly **attached to a specific OPD visit or IPD admission** (no orphan random prescriptions!).
- You can create **multiple prescriptions for the same OPD/IPD visit** (e.g., initial Rx + follow-up adjustment) and **edit/update** any prescription later.
- Click **`+ Generate Prescription`** on any visit row to open the Digital Prescription Builder.

![Patient OPD, IPD & Visit-Linked Prescriptions Tab](./screenshots/21_doctor_opd_ipd_rx.png)

### 4.6 Digital Prescription Builder & 4 Official Letterheads
Inside the **Prescription Builder**:
1. Add **Complaints**, **Diagnosis**, **Medicines** (searchable clinic library with pre-filled compositions, doses, and timing), and **Reverse Supplements** (from the 20 official Reverse products).
2. Add **Advice**, **Recommended Lab / Imaging Tests**, **Surgery Date**, and **Next Visit Date**.
3. Pick any of the **4 Official Letterhead Formats** (e.g., *Dr. Manu Bora — Orthosport*, *Threads Physio*, etc.) and click **Save & Download PDF** (or print directly for the patient).

![Doctor Digital Prescription Builder with Medicines & Reverse Supplements](./screenshots/22_doctor_prescription_builder.png)

---

## 5. Physiotherapist Guide

**Who uses this role:** Clinic Physiotherapists (**Dr. Astha Singh MPT**, **Dr. Nisha Saini MPT**, **Dr. Siddhi Kumari BPT**, **Dr. Riya Jain BPT**, **Dr. Ibrahim Ansari BPT**, **Dr. Seema Kumari BPT**, **Dr. Saif MPT**, **Dr. Haider Ali MPT**).  
**Strictly Isolated, Focused Workspace:** Physiotherapists **ONLY see patients assigned to them** — both in **Master Patients** and in the top **Search Bar**. Billing, Invoices, Call Logs, WhatsApp, Follow-ups, and other physiotherapists' patients are completely hidden so you can focus 100% on patient rehabilitation.

### 5.1 Your Assigned Patients List
Open **Master Patients** from your clean sidebar (`Dashboard`, `Master Patients`, `Doctor Calendar`, `Physiotherapy`):
- Shows **only** patients transferred or assigned to you (via Reception Rehab Payment, Doctor/Caller Physio Round-Robin transfer, or Admin assignment).
- Click any patient's name to open their focused Physiotherapy chart.

![Physiotherapist Master Patients — Strictly Assigned Patients Only](./screenshots/23_physio_isolated_patients.png)

### 5.2 Physiotherapist 4-Tab Patient Profile (Create & Update Sessions + Physio Details)
When you open an assigned patient, you see **4 clean clinical tabs**:
1. **`Physiotherapy & Sessions`** *(opens by default)*:
   - View the active Physiotherapy Course (total sessions, completed vs remaining, and the live **Outcome Score Progress** chart for IKDC & KOOS).
   - Click **`+ Create Session`** to schedule a new In-Clinic, Home Visit, or Online Video session.
   - Click **`Edit Log`** on any session to record or update **Attendance** (`Present` / `Missed`), **Pain Score (0–10)**, **Range of Motion (ROM)**, **Exercises Done**, **Next Session Plan**, and interactive **KOOS / IKDC functional recovery scores**.
2. **`Physio Details`** — View diagnosis, injury side, surgical history, and update physiotherapy-specific clinical details & notes so the surgeon stays aligned on recovery progress.
3. **`Documents & Scans`** — Open MRI scans, X-Rays, discharge summaries, and surgical notes uploaded for your patient.
4. **`Patient Info`** — Quick patient contact and active care summary.

![Physiotherapist 4-Tab Patient Profile with Session Creation and Recovery Logging](./screenshots/24_physio_patient_profile.png)

### 5.3 Physiotherapy Schedule & Recovery Board
Open **Physiotherapy** from the left menu to see all of your upcoming In-Clinic, Home Visit *(with automatic 30-minute travel gap guard between home visits)*, and Online Video sessions for the day, plus quick buttons to log outcomes right after each session finishes.

![Physiotherapist Daily Schedule and Recovery Outcomes Board](./screenshots/25_physio_schedule_board.png)

---

## 6. Accounts & Finance Guide

**Who uses this role:** Clinic Accountants & Billing Officers.  
**Main responsibility:** Managing patient billing across OPD, Pre-Surgery, After Surgery, Physiotherapy, and PRP/Stem Cell stages; collecting payments via **Razorpay** or **Upload Proof**; managing **Clinic Price Plans**; tracking insurance/TPA splits; downloading official Receipt PDFs; requesting refunds; and auditing financial reports.

### 6.1 Billing & Payments Dashboard
Open **Billing & Payments** from the left menu:
- **Top KPI Strip**: Total Billed, Total Collected, Pending Balance, and Receipts Issued (with automatic missing-proof alert count).
- **Quick Clinic Billing Strip (1-Click Stage Buttons)**: Jump directly into billing for **🩺 OPD Bill**, **📋 Pre-Surgery**, **🏥 After Surgery**, **🏃 After Physiotherapy**, **💉 PRP / Stem Cell**, or **`+ New Bill / Collect`**.
- **Stage Filter Pills**: Filter all bills instantly by `All`, `Balance Due`, `Pre-Surgery`, `After Surgery`, `Physiotherapy`, `OPD`, or `PRP / Stem Cell`, plus Self-Pay vs Insurance filter.
- **3 Clear Tabs**:
  - **Bills** — Every invoice with stage tag, balance due, direct **`Record Payment`** button (for unpaid/partial bills), and **`Save PDF`** receipt link (for paid bills).
  - **Payments & Receipts** — Every receipt showing **`✓ Razorpay Verified`** (with Razorpay Payment ID `pay_...`) or **`View proof ↗`** (uploaded slip/screenshot), plus 1-click **Receipt PDF** download on any of the 4 official letterheads.
  - **Refunds** — Track refund requests and Admin approval status.

![Accounts Billing & Payments Dashboard with Stage Pills and Quick Clinic Billing Strip](./screenshots/26_accounts_billing_dashboard.png)

### 6.2 Creating a Bill & Collecting Payment in 1 Step (Razorpay OR Upload Proof)
Click any stage shortcut (or **`+ New Bill / Collect`**):
1. **Pick Patient** *(auto-selected when opened from a Patient Profile)* and **Stage** (`OPD Visit`, `Pre-Surgery`, `After Surgery`, `Physiotherapy`, `PRP / Stem Cell`, or `Other Charge`).
2. **Confirm Service & Amount:** Choose a Clinic Price Plan (auto-filtered for the chosen stage) or enter a custom amount. For **Insurance / TPA** patients, enter the Insurance Approved amount and the CRM auto-calculates the **Patient Co-Pay**.
3. **Choose How to Collect Payment (3 Clear Options — No Cash Option):**
   - **⚡ Option 1 — Accept via Razorpay *(Auto-Verified, Zero Proof Upload, No SMS)***:
     - **📱 Show QR on Screen:** Displays a single-use, exact-amount Razorpay QR right inside the CRM modal for the patient to scan with GPay / PhonePe / Paytm. The CRM auto-checks every 4 seconds (plus instant webhook) and flips automatically to **✅ Payment Verified via Razorpay → Download Receipt PDF**!
     - **🔗 WhatsApp / Copy Link:** Creates an official `https://rzp.io/...` link (**no SMS sent!**), auto-sends on Clinic WhatsApp when Engage is connected, and gives a 1-click **Copy Link** button plus an on-screen scannable QR.
     - *Need to switch mid-way?* Click **"Paid via POS / NEFT instead? Switch to Upload Proof"** anytime without creating a duplicate bill!
   - **📎 Option 2 — Upload Payment Proof *(POS Card / NEFT / Bank Transfer / Insurance TPA / External UPI)***:
     - Enter full or partial/advance amount received, pick Mode (`UPI`, `Card`, `Bank Transfer / NEFT`, or `Insurance / TPA Settlement`), optionally enter the UTR/Reference number, attach the payment screenshot or slip photo, and click **Record & Generate Receipt**.
   - **⏳ Option 3 — Save Pending Bill *(Pay Later)***:
     - Ideal for **Pre-Surgery estimates** or deferred balances. You can click **Record Payment** on that pending bill later using either Razorpay or Upload Proof!

![1-Step Quick Clinic Billing Modal with Stage Cards and Dual Razorpay vs Upload Proof Collection](./screenshots/27_accounts_quick_bill_dual.png)

### 6.3 Patient Profile → Billing & Payments Tabs
Open any patient and click the **`Billing`** tab:
- Displays a clean Billed / Paid / Pending summary at the top with quick stage buttons (**Pre-Surgery**, **After Surgery**, **Physiotherapy**, **`+ New Bill / Collect`**).
- The inline OPD fee form stays **cleanly hidden by default** (click **Collect OPD (₹1,500)** only if you want the quick inline desk check-in box).
- Every invoice card shows **`SELF-PAY`** or **`INSURANCE`**, item breakdown, inline **`Record Payment`** (opening the dual Razorpay / Upload Proof modal), and **`⬇ Receipt PDF`**.

![Patient Profile Billing Tab with Clean Default View and Inline Record Payment](./screenshots/28_accounts_patient_billing.png)

### 6.4 Managing Clinic Price Plans (Admin & Accounts)
Both **Accounts** and **Admin** have full edit access on **Price Plans** (all other roles are view-only):
1. Open **Price Plans** from the left sidebar and filter by category (`OPD Consultation`, `Surgery`, `Physiotherapy`, `PRP / GFC`, `Stem Cell Therapy`, `Other`).
2. Click **`+ New Price Plan`** to add a new procedure, package, or diagnostic rate.
3. Click **`Edit`** directly on any row to update its price, session count, or inclusions.
   - **Safe Price History:** Changing a price automatically records `Old Rate → New Rate` in **Price History** (`•••` → *View price history*) and **never alters past bills already issued to patients**.
4. Use `•••` → **Archive** to retire discontinued packages cleanly without deleting historical billing records.

![Price Plans Page as Accounts Showing + New Price Plan and Direct Edit Buttons](./screenshots/29_accounts_price_plans_edit.png)

### 6.5 Refunds & Financial Reports
- **Refunds:** Click `•••` → **Request refund** on any paid invoice, enter the refund amount and mandatory reason. Once **Admin approves** the refund, the bill balance updates automatically.
- **Financial Reports:** Open **Financial Reports** from the sidebar to review daily/monthly revenue collections, pending dues, payment mode breakdown, and export Excel audit sheets.

---

## Official Clinic Reference

### Standard Consultation, Rehab & Injection Rates

| Service | Standard Rate |
|---|---:|
| **OPD Consultation** | ₹1,500 |
| **Physiotherapy** | ₹3,000 / session |
| **PRP / GFC (2 Joints)** | ₹54,000 |
| **Stem Cell Therapy (Base)** | ₹2,00,000 |
| **Adipose Stem Cell (2 / 3 / 4 Joints)** | ₹2,20,000 / ₹2,70,000 / ₹3,00,000 |

### Standard Orthopaedic Surgery Packages

| # | Surgery / Procedure | Standard Package |
|---:|---|---:|
| 1 | ACL Reconstruction | ₹3,30,000 |
| 2 | ACL Reconstruction + Meniscus Repair | ₹3,50,000 |
| 3 | Multi-Ligament Reconstruction (2 Ligaments) | ₹3,80,000 |
| 4 | Multi-Ligament Reconstruction (3 Ligaments) | ₹4,00,000 |
| 5 | Meniscus Repair | ₹1,60,000 |
| 6 | OATS (Osteochondral Autograft Transfer System) | ₹2,50,000 |
| 7 | AutoCart (Autologous Cartilage Regeneration) | ₹2,50,000 |
| 8 | Haglund's Deformity Excision / Retrocalcaneal Decompression | ₹1,50,000 |
| 9 | ATFL Repair (Anterior Talofibular Ligament) | ₹2,75,000 |
| 10 | CFL Repair (Calcaneofibular Ligament) | ₹2,75,000 |
| 11 | Rotator Cuff Repair | ₹2,80,000 |
| 12 | Bankart Repair | ₹2,80,000 – ₹3,00,000 |
| 13 | Shoulder Tendon Repair (Biceps Tenodesis / Subscapularis) | ₹2,80,000 |

### Clinical Team & Regular Timings

| Clinician | Role | Regular Clinic Hours |
|---|---|---|
| **Dr. Manu Bora** | Orthopaedic Surgeon | Mon 10 AM–2 PM · Wed 11 AM–2 PM · Fri 10 AM–2 PM |
| **Dr. Candra Babu Rajak** | Orthopaedic Surgeon | Mon/Wed/Fri/Sat 10 AM–6 PM · Tue/Thu 2 PM–6 PM |
| **Dr. Astha Singh (MPT)** | Physiotherapist | 9:00 AM – 5:00 PM |
| **Dr. Nisha Saini (MPT)** | Physiotherapist | 9:00 AM – 5:00 PM |
| **Dr. Siddhi Kumari (BPT)** | Physiotherapist | 10:00 AM – 6:00 PM |
| **Dr. Riya Jain (BPT)** | Physiotherapist | 10:00 AM – 6:00 PM |
| **Dr. Ibrahim Ansari (BPT)** | Physiotherapist | 9:00 AM – 5:00 PM |
| **Dr. Seema Kumari (BPT)** | Physiotherapist | 9:00 AM – 5:00 PM |
| **Dr. Saif (MPT)** | Physiotherapist | 9:00 AM – 5:00 PM |
| **Dr. Haider Ali (MPT)** | Physiotherapist | 8:00 AM – 4:00 PM |

### Official Reverse Supplements Library (Available in Registration & Rx Builder)
`CINNAMON` · `LIPOSOMAL NMN` · `RESVERATROL WITH FISETIN` · `POLICOSANOL` · `QUERCETIN` · `OMEGA 3` · `PRE-PROBIOTIC GUTS` · `SHILAJIT GOLD` · `ALA` · `NMN` · `SPORTS MULTIVITAMIN` · `COLLAGEN JOINT REPAIR` · `COLLAGEN SKIN REWIND` · `COLLAGEN BONE HEALTH` · `HAIR SKIN NAILS` · `MAGNESIUM COMPLEX` · `CREATINE` · `MORINGA` · `EGCG` · `NAD+ Longevity`

---

## Quick Troubleshooting & FAQ

- **"Click-to-Call says set your 10-digit MCube Executive Phone Number"**  
  Ask an **Admin** to open **Users, Activity & Settings**, edit your staff account, and enter your 10-digit phone number registered inside MCube.
- **"I'm on Reception Desk — why don't I see WhatsApp, Follow-ups, or Call buttons?"**  
  By clinic policy, **WhatsApp**, **Follow-ups**, and **Click-to-Call** are handled exclusively by the **Calling / BD Team**, **Managers**, and **Admins**. Reception stays streamlined for check-ins, OPD/rehab payments, and walk-in registrations.
- **"I'm a Physiotherapist — why can't I find a patient in Search?"**  
  Physiotherapists only see patients assigned to them. Ask Reception, Calling Team, or the Surgeon to click **`Transfer to Physio`** on the patient's profile (or assign the Physiotherapy course to you).
- **"Why can't I pick an earlier date when marking OT / Surgery Done?"**  
  The CRM prevents data mistakes by restricting the Surgery Done date strictly to **between the patient's Admitted Date and Today**.
- **"Patient scanned the Razorpay QR — how long until the bill turns Paid?"**  
  Usually **2–4 seconds** automatically. You can also click **↻ Check Now** inside the Razorpay modal to verify instantly and download the **Receipt PDF** — no manual proof upload is needed for Razorpay payments!
- **"Patient paid on our POS card machine or via NEFT instead of Razorpay."**  
  Pick **📎 Upload Payment Proof** (or click *Switch to Upload Proof* at the bottom of the Razorpay screen), attach a quick photo/screenshot of the slip, and the CRM immediately marks the bill Paid and generates the **Receipt PDF**.
