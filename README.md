# Public Fund Watch

Build a full-stack mobile and web platform called Public Fund Transparency (PFT) that allows citizens to track how government funds are allocated and spent in real time.

Goal:
Create a transparency platform where people can clearly see how public money (for example ₹10,000 crore announced for a welfare scheme) is distributed and used across departments, districts, and projects with proof and verification.

Target Users:

Government Super Admin

Department Officials

Auditors

Citizens (Public Users)

Core Modules:

Scheme / Project Announcement
Allow government administrators to create and manage welfare schemes or public projects.

Fields:

Scheme Name

Description

Total Budget Allocated

Department

State

District

Start Date

End Date

Project Category (Infrastructure, Education, Healthcare, Welfare, Agriculture, etc)

Fund Allocation System
Allow admins to allocate parts of the total budget to different districts, departments, or projects.

Track:

Allocated Amount

Allocation Date

Responsible Department

Status

Expense Tracking
Officials must log all expenses under each scheme.

Fields:

Expense Title

Amount Spent

Category

Department

Location

Date

Notes

Proof Verification System
Every expense must include proof documents.

Supported Proof:

Invoice / Bill upload

Photos of work completed

PDF documents

Geo-location data

Timestamp verification

Public Transparency Dashboard
A public dashboard showing:

Total announced fund

Total spent

Remaining balance

Spending percentage

Project progress

District-wise spending charts

Department-wise spending charts

Interactive Map
Show a map with markers indicating where funds are being used.

Features:

District-level spending visualization

Project location pins

Click to see project details and expenses

Citizen Monitoring & Reporting
Allow citizens to report issues if a project is fake or incomplete.

Report types:

Work not completed

Fake expense

Corruption suspicion

Quality issues

Users can upload photos and location when reporting.

Auditor Panel
Auditors can review all expenses and proofs.

Features:

Expense verification

Flag suspicious transactions

Approve / Reject expenses

Fraud risk alerts

AI Fraud Detection
Add an AI module that:

Detects unusual spending patterns

Flags abnormal project costs

Compares expenses with historical data

Sends alerts to auditors

Notifications
Users receive notifications for:

New schemes

New expenses added

Budget updates

Audit alerts

User Roles:

Super Admin:

Create schemes

Allocate budgets

Manage departments

Department Officer:

Add expenses

Upload proof

Update project progress

Auditor:

Verify expenses

Flag suspicious transactions

Citizen:

View data

Track projects

Submit reports

Design Requirements:

Create a clean modern dashboard UI with:

Professional government style

Card-based layout

Data visualizations

Charts and graphs

Progress bars

Mobile-first responsive design

Screens Required:

Landing Page

Citizen Dashboard

Scheme Details Page

Expense Tracking Page

Map View Page

Citizen Report Page

Admin Dashboard

Auditor Dashboard

Analytics Page

Technology Stack:

Frontend:
React + Tailwind CSS

Backend:
Node.js + Express

Database:
PostgreSQL

Authentication:
Secure JWT authentication with role-based access

File Storage:
Cloud storage for proof documents

Additional Features:

Search and filter schemes

Download financial reports

Export expense data

Public transparency score for each project

Activity timeline for every project

API-ready architecture for future integrations

Goal of the Platform:

Create a trusted public transparency system where citizens can easily track government spending and ensure accountability for public funds.

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://ifst.lovable.app

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/80baef4a-76cc-4674-83ac-93f791235c6b).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
