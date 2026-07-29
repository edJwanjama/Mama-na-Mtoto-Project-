
# Build of a full-stack web application and responsive website for the “Mama Na Mtoto Insight” project, a smart maternal health risk assessment and resource mobilization platform for Kenyan maternal health facilities.

## Platform https://mama-na-mtoto-insigh-hfpb.bolt.host


## 1. Project context and goals

The app targets maternal health facilities (clinics, maternity hospitals) in Kenya, where maternal mortality is high at around 545 deaths per 100,000 live births and funding for maternal health is declining.

### Main goal:
 Help healthcare workers and facility administrators predict maternal risk, monitor patients, and mobilize critical resources (blood, oxygen, essential drugs) in real time.

### Secondary goal:
 Generate data insights that can be used for advocacy and budget allocation for maternal health at county and national levels.

## 2. Main user types

Frontline healthcare providers (nurses, clinical officers, doctors) working in maternity units.
Facility administrators / maternal health coordinators (e.g., Dr. Malkia) who oversee maternal-child health and resource allocation.

### 3. Core app features (screens and flows)

Backend and frontend for these key modules:

Secure User Login Page

Email/username + password login for healthcare workers.
Role-based access (clinician, admin).

Basic account management (password reset).

Patient Data Entry Page

Form for quickly capturing maternal patient data: demographic details, pregnancy history, current pregnancy details, risk factors, visit dates, etc.
Optimized for speed and accuracy, with validation.

Profile Data Selection Page

Simple toggle to choose between viewing facility-level data and patient-level data.

Profile Dashboard Page (Analytics & Forecasts)

Ability to select forecast period (e.g., next week, month, quarter).
Show predictions of complicated births over time.

Display top three drivers of complicated births with percentage proportions.

Button to initiate new resource requests (e.g., blood, oxygen, drugs), generating a ticket number and sending it via email for tracking.

Patient Risk Profile Page

Search by patient name or ID.

View summarized profile: expected delivery date, medical history, risk score/points, next clinic date.

Section for self-reported data (points earned) and integration point for wearable-device data (real-time stats such as vitals).

Actions required (e.g., blood needed, drug request, follow-up appointments).

Resource Monitoring Page

Real-time view of availability of blood, oxygen, and essential drugs.
Show available versus needed donors, broken down by blood type (e.g., A+, O-, etc.).

Visual indicators for shortages and urgent needs.

Resource Action / Ticket Follow-up Page

List of tickets raised from the dashboard (e.g., request for blood units).

Show ticket number, current phase/status, and estimated time to address (ETA).

Simple workflow for updating ticket status (received, in progress, fulfilled).

### 4. Data, AI, and privacy requirements

A data model that supports: patient records, risk assessments, facility metrics, resource inventory, tickets, and users/roles.

Included is a module or placeholder for an AI/analytics engine that calculates risk scores and forecasts complicated births based on patient and facility data.

An explicit consent workflow:

Before storing patient data, a consent screen explaining data use and privacy.

Record consent status in the patient profile.

Emphasize data security and privacy: secure login, encrypted storage where possible, and clear messaging that patient data is protected.

## 5. User support and capacity building

Included an in-app tutorials or a “Help & Tutorials” section with step-by-step guidance for users with low digital literacy (e.g., tooltips, short text guides, or simple walkthroughs).

Designed the UI to be simple, clean, and easy to understand for busy healthcare workers with limited time.

### 6. Website requirements

A public-facing website for Mama Na Mtoto Insight that:
Explains the problem of maternal mortality in Kenya and the funding challenges, using high-level facts and charts or infographics.

Describes the solution (AI-powered maternal risk prediction and resource mobilization platform) and its benefits for mothers, infants, and healthcare workers.

Shows key features of the app with screenshots or mock sections: dashboards, patient risk profile, resource monitoring, tickets.

Includes sections for:

About the team behind the solution.

Partnerships and pilots (high-burden counties, private hospitals, clinics).

Call-to-action for funders, policymakers, and clinics to get involved or request a demo.

### 7. Technical and design preferences

 Responsive web app (usable on desktop, tablet, and mobile) because many users will have limited devices.

Professional, healthcare-focused visual style (calm colors, clear typography) with strong emphasis on readability and clarity.

Set up for an API layer so future mobile apps can connect to the same backend.

### 8. Technology Stack Preferences  and design preferences

Preferred technology is Python/Django + React (or Next.js) + PostgreSQL stack, hosted on a low-cost cloud provider that supports Node.js/Python in Kenya (or global free tiers).

Tech preferences Contextualization: 

This stack suits Mama Na Mtoto because it is open-source end-to-end, specifically we were looking at starting with almost zero license cost and use free tiers during MVP and pilot.

Django gave us a strong built‑in security (auth, permissions, CSRF protection, ORM) which is important for patient data and consent tracking.

React/Next.js widely used for dashboards, forms and data-heavy interfaces, it became our preference for handling risk profiles, resource monitoring and analytics views well.

PostgreSQL is a robust relational database that works well for healthcare records, tickets, and analytics while staying cheap and easy to host.

Talent availability is high globally for Django + React, made it easier to find support or collaborators as we grow the project.

Suggested stack details:

Frontend: React or Next.js + TypeScript for the app UI and public website (dashboards, patient pages, resource monitoring, landing pages).

Backend: Django or Django REST Framework for APIs (user auth, patient records, risk scores, tickets, resources, consent logs).

Database: PostgreSQL as the main transactional database; optional Redis later for caching if dashboards get heavy.

AI/analytics layer: Python libraries (e.g., scikit-learn or simple rule-based risk scoring) integrated into the Django backend, so we can add models as we scale the data.

Hosting:

For the app: a PaaS that supports Node.js and Python with low monthly costs and Git-based deployment (e.g., a regional provider that supports Django/Node in Kenya like Megabit Cloud), or global options like Render/Heroku alternatives.

For the website/frontend: static or server-rendered deployment via the same provider/a low-cost global host.

Feasibility and impact (Nairobi context):

Low feasibility barrier: all parts of this stack have lots of tutorials, sample projects, and community support, which matches our continuous iteration needs.

High impact: We can quickly ship secure forms, dashboards, and APIs, then progressively add AI risk prediction and more advanced resource logic without changing stack.

Budget friendly: with open-source components and starter hosting (often under 20 USD - KES 2600 / month ), that allows us flexibility to pilot in one or two facilities before seeking larger funding.
​
