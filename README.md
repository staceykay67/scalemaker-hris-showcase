# Scalemaker HRis — Product Showcase

Scalemaker HRis is an HRIS and applicant tracking system (ATS) built for small employers and the HR consultants who support them. It covers the full employee lifecycle in one place: recruiting, hiring, onboarding, employee files, performance, contractors, time and attendance, shift scheduling, leave, expenses, messages, surveys, payroll export, offboarding, and company structure. A company can run HR records on Basic or Lite, standalone ATS, standalone Time Keeping, ATS and Time Keeping together, or consulting only. Standalone ATS is hiring only.

**Built for the employee who uses it twice a year, not the administrator who uses it twice a day.** Every screen is checked against the question "Would someone who hasn't logged in for six months know exactly what to do?", and admin depth stays behind the scenes.

This repository is a **portfolio showcase**. It describes the product's design and shows screenshots taken in a demo environment. It contains no application source code, no configuration, and no customer data. Every person and company shown is a fictional demo record.

**December 21, 2026.** Standalone Time Keeping now has its own team page, worker roster, and guided setup; ATS plus Time Keeping without HR records can mark a candidate hired and land them on the clock with location and pay type wired through. Checkr background checks, optional progressive discipline and PIPs, a single concierge card for leave and exit coverage, named-carrier benefits exports, COBRA tracking on exits, and a consultant Command Center companion round out the week.

---

## Highlights

- **A two-level records model** that lets a company start without collecting sensitive personal data. Both levels run the same processes. The only difference is whether items such as Social Security number, date of birth, and bank information are stored. Home address and emergency contact can be stored as ordinary contact info on the records level without sensitive personal data.
- **Product packages.** HR records run on Basic or Lite. A company can also use standalone ATS, standalone Time Keeping, or ATS and Time Keeping together, or be a consulting-only client. New HR companies start on Lite. Standalone ATS is hiring only: the hire is recorded and can be exported, and the employee file, product invite, and onboarding stay on the HR records packages. Standalone Time Keeping has a **Time team** page, a **Workers** roster with CSV import, and its own guided setup checklist. When ATS and Time Keeping run together without HR records, marking a candidate hired adds them as a Time Keeping worker with location and pay type, with duplicate prevention and links from the applicant to punch review. A new ATS company takes its first location from the headquarters city and state, and the first job uses that location when it is the only one.
- **Basic, the free starter.** Basic includes 90 days, plus one 30-day extension a consultant can grant. During that time the company can have up to 150 active employees, and it can keep five open jobs. Draft jobs do not count toward that limit. Hiring is one applicant list, with Hire and Reject. An applicant can attach a resume and fill in the application. Company admins and consultants see the days remaining. When the free period ends, they are asked to choose a paid package. Sign-in and payroll export stay open, and files already saved stay available.
- **Hiring team on standalone ATS.** Seats are Interviewer, Hiring manager, Recruiter or coordinator, and ATS admin. An invite opens Jobs & Recruiting and skips the new-hire wizard. Deactivating a member reassigns their open work, and the last ATS admin stays on the team. Each job's hiring team sets the stage interviewers. Setup order is company, locations, hiring team, jobs and the career page, offers, then go live.
- **Hiring coverage when someone is out.** When a hiring manager or recruiter on a live offer, an open job or requisition, or active hiring work goes on leave or leaves the company, a stand-in takes over as hiring manager, recruiter, interviewer, or stage lead. The job's hiring team and the applicant's interview detail show the stand-in. A scheduled interview invite swaps to the new interviewer: the calendar invite and video link are updated, and the candidate and the new interviewer are notified. Scorecards and interview feedback stay with the applicant. If no stand-in can be found, an admin gets a Coverage task to pick one. Each move is logged. This runs on all paid packages, including standalone ATS.
- **Human-decides gates.** A person extends every offer, and the candidate accepts. Acceptance hires the person. Nothing rejects a candidate on its own.
- **Guided hire-to-onboard flow.** Acceptance hires the person. Pending hires are numbered, edits stay in sync from the offer through the hire, and a pending hire can have a manager. The person is Pending start, or Pending contingencies while required checks are open, and Active on the start date. A pending start stays visible if the first day moves earlier. The HRis invite, password, and mandatory new-hire wizard follow. Rescinding a pending hire withdraws an unused product invite, and the admin is told if a hire's invite did not send.
- **Prehires.** The Employees list has a Prehires view for Pending hire, Pending contingencies, and Pending start. Active + Leave shows only Active and On leave. Prehires stay off the org chart and directory until they start. Companies that aren't storing sensitive personal data have their own onboarding checklist.
- **Hiring history.** A timeline on the hire and a report across hiring. On the Profile, hiring history is collapsed.
- **Onboarding templates** customized for each company.
- **Structured offer terms.** An offer carries title, pay, department, location, full-time or part-time, work arrangement, worker type, and start date. The letter and snapshot are built from those fields. Pay basis locks to the Job. Location and start date are required to send. On the job pipeline, one panel previews the offer and sends it. Draft terms are saved.
- **E-signatures** in the product for offers, Form I-9, and policies. A signer verifies their email once, and later onboarding packets skip the code. Each packet still needs consent and a signature. A signed-in employer representative completes Form I-9 Section 2 without an emailed code.
- **One role-aware shell.** Plain menu labels, including **Jobs & Recruiting**, My Desk pinned for employees, a home that fits the role, and buttons only when that person can use them. Clicking a company, employee, job, request, or task opens it, and each page has a clear way back. Explanations start collapsed. Expanders close on an outside click.
- **My Desk.** Rebuilt for hourly and exempt staff. The clock card shows live punch status. Punches save instantly and never wait on a passkey or location. A collapsed AI guide card sits on My Desk. It shows the named next task with a direct action.
- **What needs you.** My Desk opens on the tasks that need you. Each task links straight to itself, with its due date in plain words.
- **Admin Home.** Admin home leads with the next setup step and a full checklist.
- **Getting started.** A new user follows three plain steps: create your password, secure your account, and you're ready. Sign-in help sits where people look for it.
- **Passkeys.** Admins, consultants, and employees can set up a passkey once per device after a normal sign-in, then sign in with one tap on desktop and phone. The setup offer is a small link beside the person's name, not a large card. Idle sign-out is unchanged.
- **Fine-grained roles** with per-module permissions and applicant scope. A person's record can grant or remove a permission, and the change history stays on the record. A hiring stage lead can advance or reject candidates at their stage. Permission sections sit behind a click. Reminders re-resolve to the current right person. Role seats move automatically when someone becomes inactive.
- **Multi-company consulting.** Consultants see only the companies assigned to them, and their home shows setup status. Credentials are tracked, and a new client assignment waits on current credentials. Credentials collapse after save. A credential expiry does not cut access on its own. Assigned HR consultants are shown at the client company. A company admin can book time with their consultant from inside the app. Admins and consultants get a type-to-filter box and a product row on the company switcher. From a client company or the switcher, a consultant can open the companion **Command Center**, which receives zero-personal-information company aggregates and workforce history summaries only. Consulting clients that don't use the HRis can be tracked, with no employee records or logins. An existing HRis client can turn on consulting billing too.
- **Consulting time.** Consultants log billable time in quarter-hour steps against assigned clients only, with a description, consulting or HRis work, whether it is billable, and whether it is urgent. They see hours used against their monthly bank, with a one-month capped rollover. Each month is reviewed, approved, and exported for invoicing, which locks it. Late fixes go in as adjustments in the next open month.
- **Tasks** grouped by person for admins, with recruiting to-dos included. Admins and Assist can complete their reports' tasks. Errors show inline.
- **ATS** with the applied date, stage interviewers, paused jobs, video interviews, Self Schedule, rescheduling with limits, and an append-only scheduling history. An unsent Self Schedule invite follows the current stage interviewer. Applicants review a resume prefill before they submit and can remove a chosen resume. Word resumes preview on the page. Resume import also fills in a LinkedIn or portfolio link. The Jobs list shows job status, and a permitted user can change it. The Offer card's action is Make offer. Employees see an internal job board in their own area and can apply. Internal-only postings stay off the public careers page. Per stage, create an interview template or use an existing one. Templates have shared rating rubrics. Creation, edits, and assignment are audited. Lead-interview no-show and reschedule actions are easier to find. **Checkr background checks** on Lite and Premium: connect from recruiting settings, order checks with a package picker, track live status, resend invitations, and open reports with role-based access. Automated status updates fold review holds into offer review and log metadata-only audit and retention records while manual background-check contingencies still work.
- **Paste a job description.** On Add job, besides dropping in a document, you can paste or type a job description and click Fill form. You review the result and Apply to form, same as a file import. Pasted text is not stored, and personal details are stripped. Available on paid packages, not Basic. Import from paste, PDF, or DOCX keeps pay range, pay period, and schedule or work arrangement from the document even when the automatic read misses them, and line breaks stay clean in the form.
- **Recruiting reach.** Organic job feeds for Indeed and ZipRecruiter, a per-job Post to job boards switch on the Job boards card, and applicant source tracking. Open postings publish standard job-posting markup and a jobs sitemap so free job-board feeds and search can pick them up. Closed and paused postings do not. There is an Indeed setting.
- **Employee files** for active employees, paged and filterable by name, location, and department. Profile fields are edited in place by clicking them. Background and drug screen results stay off the profile. Licenses and certificates have their own form. A company admin can help their own employee get signed in, and a consultant can help an employee at an assigned company.
- **Display and legal names.** A preferred or display name is shown across the product. The legal name is kept for official records.
- **My information.** Employees open Profile first. Sections the admin controls are marked Set by your admin. Contact details can be updated without HR approval. Acknowledgement name mismatches show on the form. Benefits includes I am declining coverage.
- **Pay classification on the Job.** Hourly vs Salary, FLSA status, and exempt basis live on the Job, not on each person. A pay change is only the amount. Frequency comes from the company pay cycle. Overtime follows non-exempt status. The profile header shows the classification. Exempt salary and wage-floor warnings use the floor in effect for the work state on the relevant date.
- **Job catalog.** Each job has a Work arrangement of Regular, Temporary, or Seasonal (default Regular), separate from employment type, and a private compensation range (minimum and maximum) for HR internal reference only. The range does not set pay or advertised ranges.
- **Jobs and postings.** A job is a role in the catalog. One job can have many postings. The system proposes a merge when two roles look like duplicates.
- **Performance.** Company setup has a Performance area. Goals, Reviews, and Coaching start on. Employees can add and edit their own goals. Goals are collaborative. Coaching has an audit trail. Unshared coaching notes are hidden from HR by default. An employee acknowledges a review. Feedback surveys are on. An overdue-reviews desk lists reviews that are late. Optional company toggles, off by default, unlock progressive discipline records and Performance Improvement Plans on each employee's Performance tab, with drafting, issuing, linked goals, printable PDFs, history, and employee acknowledgment or refusal.
- **People & Growth scorecard.** A scorecard report for company admins, consultants, and managers. Setup can show manager scores as letter grades or numbers. Recruiting reports separate Time to Fill, from when the job opens to when the offer is accepted, from Time to Hire. Turnover reports add annualized voluntary turnover. Results from the public People & Growth Readiness Assessment arrive as holding records that a consultant can link to a company, freeze as a baseline, or dismiss.
- **Contractors** with W-9 status and 1099 totals. A 1099 contractor can be converted to a W-2 employee. The history is kept and the conversion is audited.
- **Messages** for company announcements and an Ask HR channel. Ask HR routes to a role seat, and each question is its own thread.
- **Surveys** for company admins and employees, with reporting filters, as-of snapshots, and an invitation email.
- **Quality of Hire.** At day 30, 60, and 90 after a hire, the hire's current manager gets a short named pulse survey: engagement 1–5, fit with company values 1–5, and would you hire again yes/no with an optional comment. If no manager is set, the send is skipped and logged, and a later manager still gets it. One reminder email and a My Desk task. Existing new-hire 30/60/90 surveys are unchanged.
- **Phone time clock.** Clock in and out from a phone. Times show in the company's time zone. Clock-in can be geofenced, follow state-specific time rules, or use a QR kiosk. When an employee punches at a site in a different state than their assigned location, notices, location acknowledgements, and kiosk rules follow the site's state. A downloadable phone setup guide walks through the steps. The home-screen icon uses the company mark and opens each user's own landing page. The mobile apps are prepared for an app-store release.
- **Shift scheduling.** A week view, shift templates, and employee availability. My Desk has a shift card. Shift swaps and open-shift pickup wait on a manager to approve or deny. The week shows attendance flags and overtime warnings, plus a weekly labor summary.
- **FLSA status** comes from the person's Job, exempt or non-exempt. Exempt employees use an attendance-only clock. Non-exempt time calculates weekly overtime.
- **Break pay.** Completed breaks under a company-set threshold (default 30 minutes) count as paid. Longer ones are unpaid meal breaks.
- **Punch review.** Compact per-period timelines. A pending clock-out pairs with its clock-in on one card for manager review. The employee approves their punches as part of review. Approvers can see the original time on a correction. Prior-period punch adjustments land on the next payroll.
- **Missed punches** left unresolved when a pay period closes. Setup chooses whether to hold payroll or pay that time on an off-cycle or the next payroll. The default does not hold payroll. An admin can resolve or clear one in a past pay period. Missed punches in a closed pay period and prior-period adjustments can be resolved correctly.
- **Leave desk** in Time. Managers see dates only. A long leave for a manager asks who covers the team. The request form has Cancel, and a double-clicked request is saved once. A time-off request can start today, and the end date starts as the start date. A request can be a half day. A task opens the request, with Approve or Deny on the page. On Lite, Premium, and standalone ATS, leave and exit cases show one **How do you want to handle this?** card so coverage and handoffs stay in one place.
- **Person fallback and concierge handling.** Work for someone who is terminated, exiting, or on leave goes to the next active person, and the handoff is logged. Reminders re-resolve to the current right person. Role seats move automatically when someone becomes inactive. The same unified handling card coordinates stand-ins for leave and exits where the product package supports it. On Lite and Premium, an active employee who changes position gets a **Position Change review** checklist on their profile.
- **Named owners covered on Lite and Premium.** Other work a person owns also moves to a stand-in when they are on leave or exiting: open onboarding checklist steps show Covered by the stand-in, open investigations show who they are assigned to, pending e-signatures (including tax-form and I-9 employer steps) go to the stand-in, IT and drug-screen notices go to the stand-in, and open message threads say who is covering. Closed and completed items are not changed. This named-owner coverage is on the Lite and Premium HR packages only.
- **Exits** on both records levels. A person confirms the exit, tasks route to roles, and direct reports get an interim owner before the last day. When an exit starts, the final-pay task's due date follows the work state's rule for Arizona, Utah, Colorado, and California. HR can set rehire eligibility as Eligible, Ineligible, or Review with an optional short reason; recruiting shows a flag if a former employee reapplies. Exit checklists detect COBRA eligibility from group-health offerings and active elections, tracking Pending, Elected, or Declined inside the same workflow.
- **Employment history** for job, pay, and manager changes, including changes dated in the future.
- **Compliance** for Form I-9, Form W-4, state withholding, and new-hire reporting, with a clear status on each person. Form I-9 has an audit trail and a retention schedule that shows when each I-9 can be purged. When a due date has no owner, an escalation owner can be assigned from that row. Automated state new-hire reporting and E-Verify are built and off until a company opts in. Table-driven annual updates keep the 2027 federal Form W-4 revision, IRS business mileage rate rollover, and 2027 state and local wage floors current.
- **Work state.** Each person has a detected work state so state-specific rules can apply. Exempt salary and wage-floor warnings use the floor in effect for that state on the relevant date.
- **Records requests and OSHA.** Clocks track response deadlines for employee records requests. Accommodation requests are logged, and so is each view of an employee record. An OSHA injury and illness intake opens follow-up tasks that close out.
- **Voluntary EEO** on both records levels. Answers stay out of hiring views and are reported only as aggregate counts.
- **Company setup.** Product is the first setup question. Guided steps, setup screens, settings tabs, and the upgrade checklist follow the chosen product only. Empty setup items stay blank. Example placeholder text was removed from HR forms. Switching companies lands people on the right work home for that company's product. Add employee and the profile invite are available for the standalone packages. A unified **import hub** offers downloadable CSV templates for departments, jobs, and employees, linked from guided setup. Settings cover departments, a Common holidays picker, document types, contacts, and Performance. Company setup has internal recruiting settings, including Checkr connection for background checks.
- **Company sandbox.** A company admin can create and refresh a practice copy of their company. The copy is clearly bannered and sends no outside email or messages. No sign-in details are copied.
- **Employee Resources.** The Company tab has four subsections: About, History, Mission/Vision & Values, and Location. Each holds files, notes, and links. Opening a section shows its content right away. Notes render inline. Admins edit with a small pencil. A section an admin deletes is never recreated.
- **Adding a new State?** guide in Company settings. It is HR guidance, not legal advice.
- **Payroll and benefits export.** Ready-made payroll formats for common small-business providers, a standard file for any other provider, and benefits carrier change files including seven named-carrier layouts alongside the generic export. On Lite and Premium, a benefits enrollment portal tab links employees to a broker or carrier enrollment site and can record completion times without storing protected health information or carrier sign-in details. Admins can confirm when a downloaded payroll CSV has been sent to their provider; a compact recent-exports panel shows confirmation status. Column order follows the vendor or carrier. The direct deposit form has safeguards. Pay can be split across more than one direct deposit account.
- **AI advisor** on fictional demo companies only. It helps people find a screen, and a person confirms any change.
- **AI guide.** A downloadable guide per seat. People bring their own AI app; the company does not run it. Click-by-click workflows, a HRis helps tab limited to the viewer's level and below, and a collapsed AI guide card on My Desk.
- **Admin assist** with a clear banner and full audit attribution. Every assisted action is saved to the audit log, including an assisted e-signature.
- **Expenses.** An employee can submit an expense for reimbursement.
- **Org chart safeguard.** Applying an org restructure that would move the pinned top-of-chart person shows a warning so the chart root stays accurate.
- Small fixes across compliance, jobs, setup, applicants, and the employee profile. A required package smoke-test suite runs for every product package.

---

## Two records levels

Scalemaker HRis has two records levels with the **same information architecture**. Users learn one set of screens, and the records level decides which data can be stored. Both levels run the same processes. The only difference is whether items such as Social Security number, date of birth, and bank information are stored.

| | Records without sensitive personal data | Complete employment records |
|---|---|---|
| Purpose | Day-to-day people operations without sensitive PII | Complete employment records, including sensitive PII |
| Sensitive PII | Never stored | Supported, including Social Security number, date of birth, and bank information |
| New-hire wizard | No employee I-9; the manager confirms eligibility with a checkbox | Includes I-9 Section 1 and W-4 |
| Leave | Reason category, dates, status, balances, and notice dates; no documents | Medical certifications in a restricted medical file, separate from the personnel file; every view is logged |
| Exits | Reason category, notes, and document names | Reason category, notes, document names, and separation and release documents |
| EEO self-identification | Voluntary for applicants. Answers stay apart from the application | Same |
| Current status | In use | Holds fictional testers only |

Home address and emergency contact can be stored as ordinary contact info on the records level without sensitive personal data. Sensitive items such as Social Security number, date of birth, and bank information still stay on complete records only.

Because the screens are the same, a company can move to complete employment records later without retraining anyone.

---

## Human-decides gates

People make the hiring decisions:

1. A person decides to **extend every offer**. The Offer card's action is **Make offer**. Offer and reject stay separate actions.
2. The candidate decides to **accept**.
3. **Acceptance hires the person.**
4. Nothing ever rejects a candidate on its own.

The AI advisor follows the same rule. It runs only on fictional demo companies. It can suggest a change, and a person confirms it.

---

## Hire to onboard

```mermaid
flowchart TB
    Offer["A person extends an offer"] --> Accept["Candidate accepts"]
    Accept --> Run["Acceptance hires the person"]
    Run --> Checks{"Required checks open"}
    Checks -- "Yes" --> Cont["Pending contingencies<br/>Basic onboarding only"]
    Checks -- "No" --> Start["Pending start"]
    Cont --> Active["Active on the start date"]
    Start --> Active
    Active --> QoH["Quality of Hire pulses at day 30, 60, and 90"]
    Run --> Invite["HRis invite sent"]
    Invite --> Pass["New hire sets password"]
    Pass --> Wiz["Mandatory new-hire wizard"]
    Wiz --> File{"File type"}
    File -- "without sensitive data" --> NoSens["Profile and policies<br/>Manager eligibility checkbox"]
    File -- "complete records" --> Complete["Profile and policies<br/>I-9 Section 1 and W-4"]
    NoSens --> Done["Employee record active"]
    Complete --> Done
```

When the candidate accepts, that acceptance hires the person. Pending hires are numbered. Edits to the new hire stay in sync through the offer and the hire. A pending hire can have a manager. The person becomes **Pending start**, or **Pending contingencies** while a required background check, drug screen, or references are open. Only basic onboarding is released during contingencies. Employment status becomes **Active** on the start date. If the first day moves earlier, the pending start stays visible. A person can rescind the hire before the start date. Rescinding a pending hire withdraws that person's unused product invite. If a hire's invite did not send, the admin is told. The hiring manager and admins are notified. Every step is logged. At day 30, 60, and 90 after a hire, the current manager gets a Quality of Hire pulse.

The Employees list has a **Prehires** view for Pending hire, Pending contingencies, and Pending start. **Active + Leave** shows only Active and On leave. Prehires stay off the org chart and directory until they start.

On standalone ATS, marking the candidate hired records the hire, and that hired list can be exported. The employee file, the product invite, and onboarding stay on the HR records packages.

When the company uses **ATS and Time Keeping** together without HR records, the same hire action also creates a Time Keeping worker when one does not already exist, carrying location and pay type forward and linking to punch review from the applicant.

```mermaid
flowchart LR
    List["Employees list"] --> Pre["Prehires: Pending hire,<br/>Pending contingencies, Pending start"]
    List --> ActiveLeave["Active + Leave:<br/>Active and On leave"]
    Pre --> StartDate["Active on the start date"]
    StartDate --> Dir["Org chart and directory"]
```

The wizard is mandatory. A new hire cannot reach the rest of the app until it is complete.

Sending an offer, and the candidate accepting it, completes the matching hiring checklist steps. The start date comes from the accepted offer. An offer carries title, pay, department, location, full-time or part-time, work arrangement, worker type, and start date as fields. The offer letter and snapshot are built from those fields. Pay basis locks to the Job's pay type. Location and start date are required to send.

An admin can select several open onboarding tasks and email them to the new hire in one message. The admin previews the message first. It lists the task titles and due dates, and it includes a single sign-in link. It does not include personal details. When the company isn't storing sensitive personal data, steps that stay with the manager are not selectable.

People search checks each word against the start of a name, so a last name on its own finds the person.

### Hiring history

Hiring activity is kept as a timeline on the hire and as a report. The timeline follows the offer, the acceptance, and the hire. On the employee's Profile, hiring history is collapsed.

### Onboarding template

Each company customizes its own onboarding template. The tasks a new hire receives follow that template. Companies that aren't storing sensitive personal data have their own onboarding checklist. On HR records, when no handbook is published, that new-hire step is completed as not applicable.

---

## E-signatures

Offers, Form I-9, and company policies are signed with the product's own electronic signatures.

A signer verifies their email once. Later onboarding packets skip the code. Each packet still needs consent and a signature. A signed-in employer representative completes Form I-9 Section 2 without an emailed code, because their sign-in proves who they are.

---

## One role-aware shell

Every user, whether employee, manager, admin, payroll, or consultant, signs in to the same shell. The work menu uses plain labels:

- **People**, which holds Employee files, Company list, Org chart, and Exits
- **Tasks**
- **Time**
- **Jobs & Recruiting**
- **Compliance**
- **Reports**
- **Resources**, with a Company tab for About, History, Mission/Vision & Values, and Location
- **Messages**
- **Payroll export**
- **Company settings**

**My Desk** is pinned at the top for anyone who is also an employee. The landing is rebuilt for hourly and exempt staff. It opens with a **What needs you** card. Each task links straight to itself, with its due date in plain words. My Desk shows the named next task with a direct action. The clock card shows live punch status. A punch saves instantly and never waits on a passkey or location. My Desk also holds the person's own record, tasks, calendar, time, leave, resources, messages, pay stubs, and exit tasks. A collapsed **AI guide** card sits on My Desk. Pay stubs open the company's own payroll provider when the company has set one.

Each role lands on a home that fits it:

- Managers see approvals and who is out today.
- Admins see the next setup step and a full checklist.
- Payroll sees **Ready for payroll**.
- Consultants see setup status.

Buttons appear only when that person can use them. Explanations start collapsed. Expanders close on an outside click.

Anywhere a company, employee, job, request, or task appears, clicking it opens that record. Each page has a clear way back.

Task and reminder emails carry one action button, such as **Review time-off request**, **Approve timesheet**, or **Complete your checklist**. They include no personal details.

```mermaid
flowchart TB
    subgraph ShellG["One shell for every user"]
        direction TB
        Desk["My Desk - hourly and exempt"]
        Needs["What needs you"]
        Next["Named next task with a direct action"]
        Clock["Clock card - live punch status"]
        Guide["Collapsed AI guide card"]
        Work["People, Tasks, Time, Jobs & Recruiting,<br/>Compliance, Reports, Resources, Messages,<br/>Payroll export, Company settings"]
    end
    Desk --> Needs
    Desk --> Next
    Desk --> Clock
    Desk --> Guide
    Roles["Assigned roles"] --> Perms["Combined permissions"]
    Perms --> Home["A home that fits the role"]
    Perms --> Work
    Perms --> Scope["Data scope: modules, applicants, companies"]
```

### Getting started

A new user gets one plain-language **Getting started** flow in three steps: create your password, secure your account, and you're ready. Someone on a computer with their phone follows one path. Someone using only their phone follows another. **Sign-in help** sits where people look for it, behind **Having trouble?**

After a normal sign-in, a small link beside the person's name offers a one-time passkey setup on that device. Admins, consultants, and employees can then sign in with one tap on desktop or phone. Idle sign-out is unchanged.

```mermaid
flowchart LR
    SignIn["Normal sign-in"] --> Offer["Small passkey setup link beside the person's name"]
    Offer --> Tap["One-tap passkey sign-in"]
```

### Roles and permissions

- Roles carry **per-module permissions** that can be expanded down to individual items.
- Built-in roles can be edited, and custom roles can be added.
- Recruiting roles include an **applicant scope**, so a user sees only the candidates they are meant to see.
- Managers see their reporting line.
- A user's access is the **sum of all their roles**, shown plainly on their own *My access* tab.
- On the employee record, a permission can be granted or removed for that person. Each grant and removal is kept in the change history. Permission sections sit behind a click.
- A hiring stage lead can advance or reject candidates at their stage.

### Consultants and multiple companies

HR consultants can serve several client companies. A consultant sees **only the companies assigned to them**, listed under *Your Companies* on their My access tab. A consultant's home shows setup status. Assigned HR consultants are shown at the client company. A company admin can book time with their consultant from inside the app.

Admins and consultants get a type-to-filter box and a product row on the company switcher. Switching companies lands people on the right work home for that company's product. Consultants can open the companion **Command Center** from a client company or the switcher. The Command Center receives only aggregate company metrics and workforce history summaries, with no employee personal information.

Consulting clients that don't use the HRis can be tracked, with no employee records or logins. An existing HRis client can turn on consulting billing too.

Each consultant's credentials are tracked. Every consultant holds an HR certification. A new client company can be assigned only when that consultant's credentials are current. Credentials collapse after save. A credential expiry does not cut access on its own.

### Consulting time

Consultants log billable time against assigned clients only. Each entry is in quarter-hour steps, with a description, whether the work is consulting or HRis, whether it is billable, and whether it is urgent. Consultants see hours used against their monthly bank, with a one-month capped rollover.

Each month is reviewed, approved, and exported for invoicing. That locks the month. A late fix goes in as an adjustment in the next open month.

```mermaid
flowchart LR
    Log["Log time"] --> Review["Monthly review"]
    Review --> Approve["Approve and export"]
    Approve --> Locked["Month locked"]
    Late["Late fix"] -->|"adjustment"| Next["Next open month"]
```

![Consultant My access showing Your Companies](docs/screenshots/consultant-your-companies.png)

---

## Tasks

Admins see tasks grouped by person. **My tasks** is pinned at the top. **Unassigned** is listed on its own.

A company setting, off by default, lets managers see open tasks for their reporting line.

Admins and Assist can complete their reports' tasks. Errors show inline.

Recruiting to-dos also show on Tasks. A person's employee tasks are listed here.

---

## Employee files

In People, the directory tab is **Employee files**. **Active + Leave** shows only Active and On leave. A **Prehires** view lists Pending hire, Pending contingencies, and Pending start. Prehires stay off the org chart and directory until they start. The list is paged, and it can be sorted and filtered by name, location, and department. Each row shows the name, job title, department, and location.

A person can have a **preferred or display name** shown across the product. The legal name is kept for official records.

On Profile, click a field to edit it in place. The profile header shows the pay classification from the Job. The profile face sheet is tidied. Employee tasks live on Tasks. Background and drug screen results are kept off the employee profile. A license or certificate is recorded on a form for that person.

Each person has a detected **work state**, so state-specific rules can apply. Exempt salary and wage-floor warnings use the floor in effect for that state on the relevant date.

A company admin can help an employee at their own company who is stuck getting signed in. A consultant can help an employee at a company assigned to them.

Opted-in profile notes stay on the person's profile. Employee files is separate from role-based visibility and never shows sensitive PII.

### Document import

One drop zone takes documents. It checks the records level and shows a review screen before anything is saved.

### My information

Employees have a **My information** page. It opens on **Profile** first. Sections the admin controls are marked **Set by your admin**. Employees can update their own contact details without HR approval. An acknowledgement name mismatch is shown on the form. Benefits includes **I am declining coverage**.

![Employee files](docs/screenshots/company-directory.png)

## Contractors

Contractors follow a contractor path. The record shows W-9 status and 1099 totals.

A 1099 contractor can be converted to a W-2 employee. The history is kept, and the conversion is audited.

```mermaid
flowchart LR
    Contractor["1099 contractor"] --> Convert["Convert to a W-2 employee"]
    Convert --> History["History kept"]
    Convert --> Audited["Conversion audited"]
    History --> Employee["W-2 employee"]
    Audited --> Employee
```

## Messages

Messages has two parts. **Announcements** go to the whole company. **Ask HR** is the channel for questions to HR. Ask HR routes each question to a role seat. Ask HR routing has been refreshed. Each question is its own thread.

```mermaid
flowchart LR
    Messages["Messages"] --> Announcements["Company announcements"]
    Messages --> Ask["Ask HR"]
    Ask --> Seat["Routes to a role seat"]
    Seat --> Thread["Each question is its own thread"]
```

A company setting turns messaging on or off. It is off for a new company.

Ask HR messages stay in threads, and people reply in the thread. The list is newest first, and it is paged. Messages shows an unread count.

The first time an employee uses messaging, they acknowledge a disclosure. The composer reminds people not to share sensitive personal data.

**Link email.** An employee can have a notification sent to an outside email. That email is only a sign-in link. It never includes the message, attachments, names, pay, or personal details.

Deleted messages are kept until the company's retention period ends. The default is 3 years from the message date. The shortest period is 1 year.

### Workplace investigations and legal hold

A separate permission lets a person review Ask HR messages. It is off for everyone until it is granted.

A permitted person opens a case with a reason, the named employees, and a date range. They can then read those threads. The review is read-only. Nobody can open a case on themselves.

Opening a case prompts a legal hold. Messages under hold are never removed by retention.

Every case action goes into an append-only log: opened, viewed, exported, and hold placed or released. The person being investigated cannot see the log. Exports are watermarked with the case reference.

## Surveys

Company admins and employees can send surveys. Reports can be filtered. An as-of snapshot captures results at a point in time. People get an invitation email.

```mermaid
flowchart LR
    Survey["Survey"] --> Invite["Invitation email"]
    Invite --> Answers["Responses"]
    Answers --> Snap["As-of snapshot"]
    Answers --> Report["Filtered report"]
```

### Quality of Hire

Quality of Hire uses Surveys. At day 30, 60, and 90 after a hire, the hire's current manager gets a short named pulse survey: engagement 1–5, fit with company values 1–5, and would you hire again yes/no with an optional comment.

If no manager is set, the send is skipped and logged. A later manager still gets that pulse. There is one reminder email and a My Desk task. Existing new-hire 30/60/90 surveys are unchanged.

```mermaid
flowchart TB
    Hire["Hire"] --> D30["Day 30"]
    Hire --> D60["Day 60"]
    Hire --> D90["Day 90"]
    D30 --> Mgr{"Current manager set"}
    D60 --> Mgr
    D90 --> Mgr
    Mgr -- "No" --> Skip["Skip and log"]
    Skip --> Later["A later manager still gets it"]
    Mgr -- "Yes" --> Pulse["Named pulse to the current manager"]
    Pulse --> Questions["Engagement 1-5, values fit 1-5,<br/>hire again yes or no"]
    Pulse --> Remind["One reminder email and a My Desk task"]
```

## Org chart

A top-down, collapsible org chart is built from reporting lines. Admins also get a restructure mode for planning changes. The org chart lives under People. Prehires stay off the org chart until they start.

When a restructure would move the person pinned as **Top of company (no manager)**, the product warns before the change applies so the chart root stays correct.

![Org chart](docs/screenshots/org-chart.png)

*One card is blurred in this screenshot on purpose.*

---

## Employment history

Job, pay, and manager changes are kept as dated history. A job change covers title, department, and location.

**Pay classification lives on the Job.** Hourly vs Salary, FLSA status, and exempt basis are set on the Job, not on each person. A pay change is only the amount. Frequency comes from the company pay cycle. There is no per-employee override. Someone who does not fit that job moves to a different job. A job reclass applies to everyone in that job on one effective date, with a warning. Exempt salary and wage-floor warnings use the floor in effect for the work state on the relevant date, instead of a fixed amount.

Each job also has a **Work arrangement** of Regular, Temporary, or Seasonal. The default is Regular. It is separate from employment type. A private compensation range (minimum and maximum) is for HR internal reference only. It does not set pay or advertised ranges.

Each entry records a reason, who made the change, and a source: hire, edit, restructure, coverage decision, or import. A future-dated change takes effect on its date.

```mermaid
flowchart TB
    Job["Job"] --> Class["Hourly or Salary, FLSA status, exempt basis"]
    Job --> Arrange["Work arrangement: Regular, Temporary, or Seasonal"]
    Job --> Range["Private compensation range for HR"]
    Class --> People["Everyone in that job"]
    Reclass["Job reclass on one effective date"] --> People
    Pay["Pay change"] --> Amount["Amount only"]
    Cycle["Company pay cycle"] --> Freq["Pay frequency"]
```

---

## Performance

Company setup has a **Performance** area. **Goals**, **Reviews**, and **Coaching** start on. Employees may add and edit their own goals. Goals are collaborative. Coaching has an audit trail. Unshared coaching notes are hidden from HR by default. The employee acknowledges a review. Feedback surveys collect feedback. An overdue-reviews desk lists reviews that are late.

Two optional company toggles, both off by default, unlock **progressive discipline** and **Performance Improvement Plans**. On each employee's Performance tab, HR can draft, edit, and issue discipline records or PIPs, attach linked goals, print PDFs, and keep history. The employee can acknowledge or refuse. Nothing turns on until an admin enables it in Company setup.

A **People & Growth scorecard** is available for company admins, consultants, and managers. Setup can show manager scores as letter grades or numbers. Recruiting reports separate Time to Fill, from when the job opens to when the offer is accepted, from Time to Hire. Turnover reports add annualized voluntary turnover.

Results from the public People & Growth Readiness Assessment arrive as holding records. A consultant can link a holding record to a company, freeze it as a baseline, or dismiss it.

```mermaid
flowchart LR
    Assess["Readiness Assessment results"] --> Hold["Holding records"]
    Hold -->|"link"| Co["Link to a company"]
    Hold -->|"freeze"| Base["Freeze as a baseline"]
    Hold -->|"dismiss"| Done["Dismiss"]
```

```mermaid
flowchart LR
    Setup["Company setup: Performance"] --> On["Goals, Reviews, and Coaching start on"]
    Setup --> Toggles{"Discipline and PIP toggles"}
    Toggles -- "Off by default" --> Off["Stay hidden on profiles"]
    Toggles -- "On" --> Tab["Performance tab on each employee"]
    Tab --> Draft["Draft, edit, and issue"]
    Draft --> Goals["Linked goals and printable PDFs"]
    Draft --> Ack["Employee acknowledgment or refusal"]
    On --> Goals2["Employees add and edit their own collaborative goals"]
    On --> Coach["Coaching with an audit trail"]
    Coach --> Hidden["Unshared notes hidden from HR by default"]
    On --> Surveys["Feedback surveys"]
    On --> Desk["Overdue-reviews desk"]
```

---

## Time

Employees can clock in and out on a phone time clock. The clock card on My Desk shows live punch status. A punch saves instantly and never waits on a passkey or location. Times show in the company's time zone. Clock-in can be limited to a geofence, follow state-specific time rules, or start from a QR kiosk. When an employee punches at a site in a different state than their assigned location, notices, location acknowledgements, and kiosk rules follow the site's state. The mobile apps are prepared for an app-store release.

Companies on **standalone Time Keeping** without HR records manage people from Time. A **Time team** page supports fast paste-add, invites, role presets, and deactivate with open-task handoff. A **Workers** roster supports CSV import and Add worker. Guided setup follows a Time Keeping–specific checklist.

When **ATS and Time Keeping** run together without HR records, marking a candidate hired creates a Time Keeping worker with their location and pay type, avoids duplicates, and links from the applicant record to the worker record and punch review.

```mermaid
flowchart LR
    Hired["Candidate marked hired"] --> Worker["Time Keeping worker created"]
    Worker --> LocPay["Location and pay type carried over"]
    Worker --> Link["Applicant links to worker and punch review"]
    Dup{"Duplicate worker"}
    Hired --> Dup
    Dup -- "Yes" --> Skip["Hire recorded without a second worker"]
    Dup -- "No" --> Worker
```

A downloadable **phone setup** guide walks through adding the clock to a phone. The home-screen icon uses the company mark and opens each user's own landing page.

```mermaid
flowchart LR
    Guide["Downloadable phone setup guide"] --> Icon["Home-screen icon uses the company mark"]
    Icon --> Land["Opens that user's landing page"]
```

```mermaid
flowchart TB
    TK["Standalone Time Keeping"] --> Team["Time team page"]
    TK --> Roster["Workers roster and CSV import"]
    TK --> Checklist["Guided setup checklist"]
    Team --> Invite["Invites and role presets"]
    Team --> Handoff["Deactivate with task handoff"]
```

**FLSA status** comes from the person's Job: exempt or non-exempt. An exempt employee uses an attendance-only clock. Weekly overtime is calculated on non-exempt time. Overtime follows non-exempt status.

### Break pay

A completed break under a company-set threshold counts as paid. The default is 30 minutes. A longer break is an unpaid meal break.

```mermaid
flowchart LR
    Break["Completed break"] --> Rule{"Under the company threshold"}
    Rule -- "Yes" --> Paid["Paid break"]
    Rule -- "No" --> Meal["Unpaid meal break"]
```

### Punch review

A manager with direct reports can review, edit, and approve punches for their own team. **Punch review** does not require a company-wide timeclock privilege.

Punch review is a compact timeline per pay period. The employee approves their punches as part of review. A pending clock-out request pairs into the same card as its clock-in, even when the two are far apart, and is flagged for manager review. The punched side is green. The requested side is yellow and marked **Pending approval**, with **Approve** and **Deny**. Approvers can see the original time on a correction.

### When a pay period closes

A missed punch that is still unresolved when the pay period closes stays open. In setup, the company chooses whether to hold payroll or to pay that time on an off-cycle or the next payroll. The default does not hold payroll. An admin can resolve or clear a missed punch in a past pay period. Missed punches in a closed pay period and prior-period adjustments can be resolved correctly. A punch adjustment in a prior period lands on the next payroll.

```mermaid
flowchart LR
    Punch["Punch saves instantly"] --> Status["Live status on the clock card"]
    Status --> Pair["Clock-in and pending clock-out on one card"]
    Pair --> Emp["Employee approval"]
    Emp --> Review["Manager Punch review"]
    Review --> Timeline["Compact per-period timelines"]
    Timeline --> Close["Pay period close"]
    Close --> Missed["Missed punch handling"]
    Close --> Next["Prior-period adjustments on next payroll"]
    Missed --> Export["Payroll export"]
    Next --> Export
```

---

## Shift scheduling

Shift scheduling shows the week. A company can save shift templates. Employees set when they are available. My Desk has a shift card.

An employee can request a shift swap or pick up an open shift. A manager approves or denies the request. The week flags attendance issues and warns about overtime. A weekly labor summary rolls up scheduled time.

```mermaid
flowchart LR
    Employee["Employee"] --> Choice{"Swap or open shift"}
    Choice -- "Swap" --> Swap["Shift swap request"]
    Choice -- "Open shift" --> Open["Open-shift pickup"]
    Swap --> Manager["Manager"]
    Open --> Manager
    Manager -- "Approve" --> Updated["Shift updated"]
    Manager -- "Deny" --> Unchanged["Shift unchanged"]
```

---

## Leave desk

Leave sits in Time.

```mermaid
flowchart LR
    Req["Employee request"] --> Route["Routed to manager and/or HR"]
    Route --> Elig["Eligibility and notices"]
    Elig --> Decision{"Approved or denied"}
    Decision -- "Approved" --> Back["Return to work"]
    Decision -- "Denied" --> Stop["Denied"]
```

On Lite, Premium, and standalone ATS, an open leave case shows the same **How do you want to handle this?** card used for exits. Coverage, stand-ins, and handoffs are chosen in one place instead of scattered prompts.

An employee requests leave with a plain-language picker: own health, a family member, a new child, military, or other. The product suggests leave types for that employee's state. Suggestions include intermittent leave and the option to use paid leave. New time-off requests skip company holidays. A time-off request can start on today's date. The end date starts as the start date. A request can be a half day. It follows approver routing. A task opens the request, with **Approve** or **Deny** on the page. The form has a **Cancel** button. A double-clicked request is saved once.

HR works from a queue. The queue has an FMLA-style eligibility calculator, notice and certification deadlines, and the required notices. Intermittent leave tracks hours. Overlapping leave banks are drawn down together.

Leave types are grouped by jurisdiction: federal, plus California, Arizona, Utah, Oregon, and Nevada so far. A company can add its own leave types.

Managers get a dates-only toolkit: a team calendar, coverage overlap, expected return, tasks, and plain-language guidance on what a manager may and may not ask. Managers never see the reason, the notices, or medical documents.

Company settings decides who receives a request: the direct manager, HR, or both. Each leave type has an approval chain and a backup approver.

When the company isn't storing sensitive personal data, leave stores only the reason category, dates, status, balances, and notice dates, and accepts no documents. On complete employment records, medical certifications stay in a restricted medical file, separate from the personnel file. Every view of that file is logged.

### Coverage while a manager is on leave

When a manager with direct reports goes on leave for longer than one pay cycle, the leave asks who covers them. The default is that manager's own manager. Each report can have a different cover. Coverage follows the leave dates and ends when the leave ends. The permanent manager stays the same.

Approvals for time off and timesheets move with the coverage, along with unfinished reviews and interview slots.

A manager or HR can instead choose **Keep with** that person and push the due dates. Time-off, timecard, and expense approvals are never left waiting.

On return, a **Decide on return** task lets the employer hand the work back, or let the cover keep it for one to four weeks. Employees are told who their interim approver is. They are not told why.

---

## Expenses

An employee can submit an expense for reimbursement.

---

## Person fallback

When work would go to someone who is terminated, exiting, or on leave, it goes at that moment to the next active person. The order is the manager's manager, then the department head, then an HR admin, then the company owner. The company can adjust this order in Company settings. Every fallback is logged. A picker warns who the work will go to.

When people change roles, reminders re-resolve to the current right person. Role seats move automatically when someone becomes inactive.

Owners and partners can be set to **Top of company (no manager)**. They are not flagged as missing a manager. The company chooses who approves their requests.

### Hiring coverage when someone is out

When a hiring manager or recruiter on a live offer, an open job or requisition, or active hiring work goes on leave or leaves the company, a stand-in takes over as hiring manager, recruiter, interviewer, or stage lead. The job's hiring team and the applicant's interview detail show the stand-in.

A scheduled interview invite swaps to the new interviewer. The calendar invite and video link are updated. The candidate and the new interviewer are notified. Scorecards and interview feedback stay with the applicant.

If no stand-in can be found, an admin (company, HR, or ATS admin) gets a **Coverage** task to pick one. Each move is recorded in the person's permission change history. This runs on all paid packages, including standalone ATS.

### Concierge handling card

Leave and exit workflows on Lite, Premium, and standalone ATS surface one **How do you want to handle this?** card. The card gathers coverage choices, stand-ins, and interim approvers so HR and managers answer once. Exit cases use the same card; leave cases on supported packages do too.

On Lite and Premium only, when an active employee's position changes, a **Position Change review** checklist appears on their profile. HR walks through transition steps in order instead of hunting tasks across screens.

```mermaid
flowchart TB
    Case["Leave or exit case"] --> Card["How do you want to handle this"]
    Card --> Cover["Coverage and stand-ins"]
    Card --> Hand["Task and approval handoffs"]
    Pos["Active employee position change"] --> Chk["Position Change review checklist"]
    Chk --> Steps["Transition steps on the profile"]
```

### Named owners on Lite and Premium

On Lite and Premium, other work a person owns also moves to a stand-in when they are on leave or exiting. Open onboarding checklist steps show **Covered by** the stand-in. Open investigations show who they are assigned to. Pending e-signatures, including tax-form and I-9 employer steps, go to the stand-in. IT and drug-screen notices go to the stand-in. Open message threads say who is covering. Closed and completed items are not changed. This named-owner coverage is on the Lite and Premium HR packages only.

```mermaid
flowchart TB
    Out["Person on leave or exiting"] --> Find{"Stand-in found"}
    Find -- "Yes" --> StandIn["Stand-in takes over"]
    StandIn --> Seats["Hiring manager, recruiter,<br/>interviewer, or stage lead"]
    StandIn --> Invite["Interview invite and video link update"]
    StandIn --> Owners["Named owners on Lite and Premium"]
    Seats --> Log["Each move is logged"]
    Invite --> Log
    Owners --> Log
    Find -- "No" --> Task["Admin Coverage task"]
    Task --> Pick["Admin picks a stand-in"]
    Pick --> StandIn
```

---

## Exits

Offboarding works on both records levels. There are six exit types. Exits lives under People.

```mermaid
stateDiagram-v2
    state "Started" as Started
    state "Confirmed" as Confirmed
    state "Tasks in progress" as Tasks
    state "Interim owners set" as Interim
    state "Last-day confirmation" as LastDay
    state "Completed" as Completed
    [*] --> Started
    Started --> Confirmed: "A person confirms"
    Confirmed --> Tasks: "Tasks route to roles"
    Tasks --> Interim: "Direct reports need an interim owner"
    Interim --> LastDay: "The last day arrives"
    Tasks --> LastDay: "No direct reports"
    LastDay --> Completed: "A second confirmation"
```

Starting an exit never terminates anyone. A person confirms the exit. A second confirmation on the last day completes it. When the person has direct reports, that confirmation waits until every report has an interim owner. Completion removes the person from employee files and from messaging, and ends their sign-in access.

An exit for someone with direct reports asks **Who takes over temporary management/oversight?** It suggests the first eligible person from the fallback chain.

```mermaid
flowchart LR
    Exit["Exit with group health"] --> Cob["COBRA eligibility detected"]
    Cob --> Pend["Pending"]
    Pend --> Elect{"Employee choice"}
    Elect -- "Elect" --> Elected["Elected"]
    Elect -- "Decline" --> Declined["Declined"]
```

```mermaid
flowchart LR
    Report["Each direct report"] --> Decide{"A person decides later"}
    Decide -- "Hand to the backfill" --> Backfill["Backfill"]
    Decide -- "Keep the interim owner" --> Interim["Interim owner"]
    Decide -- "Move up the chain" --> Up["Up the chain"]
    Decide -- "Move to a lateral manager" --> Lateral["Lateral manager"]
```

An employee can submit a resignation in the app. During the exit, HR can set or edit **rehire eligibility** as Eligible, Ineligible, or Review, with an optional short reason. If a former employee reapplies, recruiting shows a flag with that code. Rehire eligibility is enforced at Hire.

When the company offers group health, the exit checklist detects **COBRA** eligibility from active group-health elections. Status moves through Pending, Elected, or Declined inside the same exit workflow, without leaving the checklist.

Exit tasks route to roles: IT, Payroll, Benefits, Facilities, Manager, and HR. Due dates are relative to the last day. The holder gets a reminder the day before. If a task is overdue, or the task holder is the person leaving, it escalates to a backup role, then to a company admin.

Final-pay guidance follows the work state's rule. When an exit starts, the final-pay task's due date follows the work state's rule for Arizona, Utah, Colorado, and California, from one set of state rules that can grow. It never waits on property return. Company property is tracked as returned, not returned, or written off. Release-agreement timing rules for employees 40 and older are built in.

The exits page is a short in-process list. Each row shows the name, the type, the last day, and progress. The exit template is pre-filled with recommended defaults, and an admin can edit it. My Desk shows a **My exit tasks** widget. Each exit has an append-only audit log.

Records without sensitive personal data keep the reason category, notes, and document names. Complete employment records add separation and release documents.

---

## Applicant tracking

- Jobs and postings, applications, and candidate notes. A job is a role in the catalog. One job can have many postings. When two roles look like duplicates, the system proposes a merge.
- The applied date shows next to each applicant.
- Jobs can be filtered by status, location, and department. The Jobs list shows each job's status, and a permitted user can change it there.
- Each job has a **Work arrangement** of Regular, Temporary, or Seasonal. The default is Regular. It is separate from employment type. A private compensation range (minimum and maximum) is for HR internal reference only. It does not set pay or advertised ranges.
- A job can be **Paused**. It keeps its pipeline and disappears from the career page. The apply link says it isn't accepting applications right now.
- Job setup is collapsed, so the candidate pipeline comes first.
- Interviewers can be assigned on each stage of a job. Assigned consultants and company admins can be stage interviewers. A calendar stage can queue a Self Schedule invite. An unsent Self Schedule invite follows the current stage interviewer. Per stage, create an interview template or use an existing one. Templates have shared rating rubrics. Creation, edits, and assignment are audited.
- Employees see an internal job board in their own area and can apply. Internal-only postings stay off the public careers page. Company setup has internal recruiting settings.
- Lead-interview no-show and reschedule actions are easier to find.
- Applications can be corrected by an admin, and every change is logged.
- **Offer** and **reject** are separate actions. The Offer card's action is **Make offer**. On the job pipeline, one panel previews the offer and sends it. Draft offer terms are saved. An offer carries title, pay, department, location, full-time or part-time, work arrangement, worker type, and start date as fields. The offer letter and snapshot are built from those fields. Pay basis locks to the Job's pay type. Location and start date are required to send. The offer can be signed in the product. Sending an offer, and the candidate accepting it, completes the matching hiring checklist steps. Acceptance hires the person, and the start date comes from the accepted offer.
- An interview-notes task arrives 30 minutes before a booked interview. Scorecard tasks wait until the interview slot ends. A no-show, cancellation, reschedule, or rejection cleans up the related tasks and holds.
- **Standalone ATS is hiring only.** Marking a candidate hired records the hire. The hired list can be exported. The employee file, the product invite, and onboarding stay on the HR records packages. With ATS and Time Keeping together and no HR records, hire also provisions a Time Keeping worker and links to punch review. The career page includes a short note about applying from LinkedIn.
- **Panel interviews**, where several interviewers share one calendar invite.
- Interviewers get calendar invites. Candidates can't add guests; interviewers can.
- Booking a video interview creates a real video meeting link on a single calendar event. When a video interview will not get a video-meeting link, the product shows a warning.
- After booking, the candidate gets **Add to your calendar** for Google Calendar, Outlook, and Apple or another calendar.

### Add a job from a description

On **Add job**, besides dropping in a document, you can paste or type a job description and click **Fill form**. You review the result and **Apply to form**, same as a file import. Pasted text is not stored, and personal details are stripped. Available on paid packages, not on Basic.

Job description import from paste, PDF, or DOCX keeps the pay range, pay period, and schedule or work arrangement from the document even when the automatic read misses them, and preserves line breaks in the form fields.

### Checkr background checks

On Lite and Premium, employers connect Checkr through partner sign-in from recruiting settings. On a candidate, they order a background check with a package picker, follow live status on the profile, resend invitations, and open the report when their role allows.

Automated status updates map review holds into the offer review workflow. Metadata-only audit and retention records are logged for each check. Manual background-check contingencies on offers still work the same way.

```mermaid
flowchart TB
    Settings["Recruiting settings"] --> Connect["Connect Checkr"]
    Connect --> Order["Order check on candidate"]
    Order --> Picker["Package picker"]
    Picker --> Status["Live status on profile"]
    Status --> Auto["Automated updates"]
    Auto --> Offer["Offer review when on hold"]
    Auto --> Audit["Metadata-only audit and retention"]
    Status --> Manual["Manual contingencies unchanged"]
    Status --> Report["Open report when permitted"]
```

### Hiring team

Jobs & Recruiting includes a **Hiring team** page on standalone ATS. The seats are Interviewer, Hiring manager, Recruiter or coordinator, and ATS admin. People can be added and invited. An invite opens Jobs & Recruiting and skips the new-hire wizard. Deactivating a member reassigns their open work. The last ATS admin stays on the team. Each job has a hiring team, and that team sets the stage interviewers.

When a hiring manager, recruiter, interviewer, or stage lead on a live offer, an open job or requisition, or active hiring work goes on leave or leaves the company, a stand-in takes that seat. The job's hiring team and the applicant's interview detail show the stand-in. A scheduled interview invite swaps to the new interviewer: the calendar invite and video link are updated, and the candidate and the new interviewer are notified. Scorecards and interview feedback stay with the applicant. If no stand-in can be found, an admin gets a Coverage task. Each move is logged. This hiring coverage runs on all paid packages, including standalone ATS.

```mermaid
flowchart LR
    Team["Hiring team"] --> Seats["Interviewer, Hiring manager,<br/>Recruiter or coordinator, ATS admin"]
    Seats --> Invite["Invite opens Jobs and Recruiting"]
    Invite --> Skip["Skips the new-hire wizard"]
    Job["Each job"] --> Card["Job hiring team sets stage interviewers"]
```

### Job boards

Open jobs can go out on organic feeds to Indeed and ZipRecruiter. The **Post to job boards** switch sits on the Job boards card. The job-board setup link points to the career feeds. The source of each applicant is tracked. Open postings also publish standard job-posting markup and a jobs sitemap so free job-board feeds and search can pick them up. Closed and paused postings do not. There is an Indeed setting.

```mermaid
flowchart LR
    Job["Job"] --> Switch{"Post to job boards"}
    Switch -- "On" --> Feeds["Organic feeds<br/>Indeed and ZipRecruiter"]
    Switch -- "Off" --> Local["Stays off the job feeds"]
    Open["Open posting"] --> Markup["Standard job-posting markup<br/>and a jobs sitemap"]
    Closed["Closed or paused posting"] --> Hidden["Stays off free feeds and search"]
    Feeds --> Source["Applicant source is tracked"]
    Local --> Source
    Markup --> Source
```

**AI-assisted resume prefill** fills the application form from an uploaded resume. The import also fills in the applicant's LinkedIn or portfolio link. The applicant reviews every field before submitting. If that step is unavailable, a basic parser fills the form instead, and the applicant still reviews every field. The applicant can remove a chosen resume before submitting. A Word resume previews on the page, and the original file is kept.

### Self Schedule

**Self Schedule** is where candidates pick their own interview time from openings computed **live** from the interviewers' calendars:

- Only events marked **Busy** block a time. Events marked **Free**, including all-day events, leave the time open.
- Openings are recalculated every time the page loads; they are never frozen when the invite is sent.
- If calendar availability can't be read, scheduling falls back to company business hours.
- Times show in both the company's time zone and the candidate's local time zone. Self Schedule respects time zones.
- An unsent Self Schedule invite follows the current stage interviewer.

```mermaid
sequenceDiagram
    participant R as "Recruiter"
    participant S as "Scalemaker HRis"
    participant C as "Calendar provider"
    participant V as "Video meeting provider"
    participant K as "Candidate"
    R->>S: "Send a Self Schedule invite"
    alt "Video interview that will not get a meeting link"
        S-->>R: "Warning that no video-meeting link will be created"
    end
    S->>K: "Email with scheduling link"
    K->>S: "Open Self Schedule"
    S->>C: "Ask for interviewer free/busy"
    C-->>S: "Busy blocks only"
    S-->>K: "Live openings in company and local time"
    K->>S: "Pick a time"
    opt "Video interview that will get a meeting link"
        S->>V: "Create a video meeting link"
    end
    S->>C: "Create one calendar event"
    S-->>K: "Add to your calendar"
    S-->>R: "Logged in scheduling history"
```

### Rescheduling with limits

- **Candidate reschedule.** The candidate picks a new time from live openings. The **same calendar event is updated**, not duplicated. The number of moves is limited (default 2) and there is a cutoff (default 24 hours before the interview). Past either limit, the candidate is asked to contact the recruiter. Limits are enforced on the server, not only in the page.
- **Ask candidate to reschedule.** An interviewer or recruiter can ask for a new time and add a note. The interview shows *Pending reschedule*, and the ask doesn't count against the candidate's limit.
- **Panel swap.** A panel member can be replaced without contacting the candidate. The new person must be free at that time.
- **Candidate cancel** flags the recruiter and leaves the application open. Nothing is rejected automatically.
- Limits are configurable in Recruiting settings.

![Candidate reschedule page](docs/screenshots/candidate-reschedule.png)

```mermaid
stateDiagram-v2
    state "Invited" as Invited
    state "Booked" as Booked
    state "Pending reschedule" as PendingReschedule
    state "Cancelled" as Cancelled
    state "Recruiter flagged" as RecruiterFlagged
    state "Completed" as Completed
    [*] --> Invited
    Invited --> Booked: "Candidate picks a time"
    Booked --> Booked: "Candidate reschedules within limits"
    Booked --> PendingReschedule: "Interviewer asks to reschedule"
    PendingReschedule --> Booked: "Candidate picks a new time"
    Booked --> Booked: "Panel swap, silent"
    Booked --> Cancelled: "Candidate cancels"
    Cancelled --> RecruiterFlagged: "Recruiter is flagged"
    Booked --> Completed: "Interview is held"
```

### Scheduling history

System scheduling activity is kept apart from human interview notes:

- Every invite, booking, reschedule, ask, panel swap, and cancellation is recorded in a **Scheduling history** panel.
- Entries are **append-only**. They can't be edited or deleted.
- Times show in the company's time zone.
- The history can be printed or exported to CSV.
- Human interview and phone-screen notes stay in candidate Notes.

### Voluntary EEO

Applicants on both records levels can complete a voluntary EEO self-identification. Every question can be skipped, or answered **Decline to self-identify**. Answers are kept apart from the application. They are never shown in hiring views. Reports show aggregate EEO-1 counts only, with no per-person list.

---

## Compliance

A company can set due dates per state for Form I-9, Form W-4, state withholding forms, and new-hire reporting. When the company has not set a date, the built-in table is used.

Each current person shows as **Done**, **Overdue**, **Due today**, **Due**, or **Optional**. An overdue item goes to the manager. If the manager cannot take it, it follows the person fallback chain. When a due date has no owner, an escalation owner can be assigned from that row.

Automated state new-hire reporting and E-Verify are opt-in. The nightly new-hire filing engine and the E-Verify employer-agent workflow are built and turned off. A company opts in before either one files.

```mermaid
flowchart LR
    Built["New-hire filing and E-Verify<br/>built and off by default"] --> Choice{"Company opts in"}
    Choice -- "No" --> Idle["Stays off"]
    Choice -- "Yes" --> Filing["Nightly new-hire filing"]
    Choice -- "Yes" --> Agent["E-Verify employer-agent workflow"]
```

Utah E-Verify thresholds are counted by in-state W-2 employees.

Annual table updates keep compliance math current without redeploying the product: the **2027 federal Form W-4** revision, **IRS business mileage rate** rollover, and **2027 state and local wage floors** for exempt salary and wage-floor warnings.

### Form I-9 audit trail and retention

Each Form I-9 keeps an audit trail. The trail is split, so each part of the form keeps its own record. Section 1 assist has guardrails. Supplement A covers a preparer or translator. A Section 1 correction is stored as its own change, and an earlier Supplement A stays in the history. A correction made without a preparer does not ask that preparer to sign again. A correction made with help needs a new Supplement A before it is finished. A completed paper Form I-9 can be uploaded, and that paper date stays separate from an electronic Section 1. A retention schedule shows when that I-9 can be purged.

### Records requests, accommodations, and injuries

A clock tracks the response deadline for an employee records request. Accommodation requests are kept in a log. Each view of an employee record is logged. An OSHA injury and illness intake opens follow-up tasks, and those tasks close out.

---

## Admin assist

An admin can assist an employee by seeing the same screens that employee sees. A banner in the top bar makes this obvious:

> **Assisting Avery Quinn**
> Same screens they see. Saves and punches audit as you, not as them.

Every assisted action is saved to the audit log under the **admin's** identity, never the employee's. That includes an assisted e-signature. Onboarding steps are safe to repeat. Errors are clearer. **Exit assist** sits at the far right of the banner.

![Assist banner when an admin helps a consultant](docs/screenshots/admin-assist-banner.png)

*Assist banner when an admin helps a consultant. The record stays a consultant file only, not a W-2 employee, and does not open Form I-9. Sample data shown.*

---

## Company setup

A new company follows a guided setup wizard. **Product is the first setup question.** Guided steps, setup screens, settings tabs, and the upgrade checklist follow the chosen product only. Empty setup items stay blank. Example placeholder text was removed from HR forms. Switching companies lands people on the right work home for that company's product. Add employee and the profile invite are available for the standalone packages.

HR records run on Basic or Lite. New HR companies start on Lite. A company can also use standalone ATS, standalone Time Keeping, or ATS and Time Keeping together, or be a consulting-only client.

Standalone ATS setup follows this order: company, locations, hiring team, jobs and the career page and job boards, offers, then go live. The hiring team step stays open until the company has an ATS admin. A location on standalone ATS is a job site, with a name and an address. When a new ATS company is created with a headquarters city and state, that becomes the first location, including for a company that does not have one yet. The first job uses that location when it is the only one.

Standalone Time Keeping setup adds a **Time team** step, a **Workers** roster with CSV templates, and a guided checklist tuned for clock-only companies. Time Keeping setup covers locations with punch rules and the QR kiosk, the clock, pay periods, and schedules. Time Keeping and consulting-only leave department off the person form.

A unified **import hub** sits in guided setup. Admins download CSV templates for departments, jobs, and employees and return the filled files from the same place.

Recruiting settings on Lite and Premium include Checkr connection for background checks.

```mermaid
flowchart TB
    Choose["Choose a product"] --> Which{"Which product"}
    Which -->|"HR records on Basic or Lite"| Setup["Setup steps follow that product"]
    Which -->|"Standalone ATS"| Ats["Company, locations, hiring team,<br/>jobs and career page, offers, go live"]
    Which -->|"Standalone Time Keeping"| TimeSetup["Time team, Workers roster,<br/>locations, clock, pay periods, schedules"]
    Which -->|"ATS and Time Keeping"| Setup
    Which -->|"Consulting only"| Setup
    Setup --> Land["Landing page for that product"]
    Ats --> Land
    TimeSetup --> Land
```

```mermaid
flowchart LR
    HQ["Headquarters city and state"] --> Loc["First location"]
    Loc --> Job["First job uses that location"]
```

### Basic, the free starter

Basic is the free HR starter. The free period is 90 days from when the company is created. A consultant can grant one 30-day extension. During the free period, the company can have up to 150 active employees. A paid package removes that cap. People already on file stay.

A Basic company can have five open jobs. Draft jobs do not count toward that limit. Hiring is one applicant list. Hire and Reject stay available. An applicant can attach a resume and fill in the application. Company admins and consultants see how many days are left. When the free period ends, admins are asked to choose a paid package. Sign-in and payroll export stay open. Files already saved stay available.

```mermaid
flowchart LR
    Start["Basic company created"] --> Window["90-day free period"]
    Window --> Ext{"Consultant grants one 30-day extension"}
    Ext -- "Yes" --> Longer["Free period extended once"]
    Ext -- "No" --> EndFree["Free period ends"]
    Longer --> EndFree
    EndFree --> Stay["Sign-in and payroll export stay open"]
```

Admin home leads with the next setup step and a full checklist.

A company admin can create and refresh a **practice copy** of their company. The copy is clearly bannered and sends no outside email or messages. No sign-in details are copied.

Company setup has internal recruiting settings.

Company settings holds the lists the rest of the product uses.

**Departments.** A company can keep a department list. A department can include a cost code, a GL code, a parent department, and a department head. Each of those is optional. A department can be archived. Jobs, hiring, and people pick from this list.

**Holidays.** A **Common holidays** picker adds a holiday for one year or for every year. Presets cover US federal holidays and common extras. A holiday the company already has is marked already added. When several holidays are added together, only the duplicate is skipped. Each holiday can be deleted. A recurring holiday can be a fixed date, the nth weekday of a month, the last weekday of a month, or an Easter-based date. The company chooses the weekend observance. A preview shows the next three years. New time-off requests skip these holidays.

**Document types.** The company defines its own document types. A type can be renamed or archived, and the files stay as they are.

**Contacts.** The company can keep its own contacts.

The fallback order can be adjusted here as well.

**Missed punches.** When a pay period closes, the company chooses whether an unresolved missed punch holds payroll or is paid on an off-cycle or the next payroll. The default does not hold payroll.

**Break pay.** The company sets the paid-break threshold. The default is 30 minutes. Completed breaks under that threshold count as paid. Longer ones are unpaid meal breaks.

**Performance.** Company setup has a Performance area. Goals, Reviews, and Coaching start on. Feedback surveys are on. Progressive discipline and PIPs stay off until separate toggles turn them on.

---

## Employee Resources

Resources includes a **Company** tab with four subsections: **About**, **History**, **Mission/Vision & Values**, and **Location**. Each subsection holds files, notes, and links.

Opening a section shows its content right away. Notes render inline. Admins edit with a small pencil. A section an admin deletes is never recreated.

```mermaid
flowchart TB
    Res["Employee Resources"] --> Co["Company tab"]
    Co --> About["About"]
    Co --> Hist["History"]
    Co --> Mission["Mission/Vision and Values"]
    Co --> Loc["Location"]
    About --> Content["Files, notes, and links"]
    Hist --> Content
    Mission --> Content
    Loc --> Content
```

---

## Adding a new State?

Company admins open this guide in Company settings. They pick any of the 50 states or the District of Columbia. The checklist is grouped by topic:

- Paid sick leave
- Leave
- Final pay
- Meal and rest breaks
- Pay frequency
- Posters
- New-hire reporting
- State withholding
- Monitoring notices
- Local ordinances

Each item shows the employer-size threshold, who it covers, the rule in short, and its source. Items are badged **Not yet verified** or **Confirm with counsel** where that applies. Unsourced items are hidden.

Each person has a detected work state, so these rules can apply to the right people. Exempt salary and wage-floor warnings use the floor in effect for that state on the relevant date.

The page states that this is HR guidance, not legal advice, and that the product does not certify state compliance. The guide is maintained as data, so it can be updated without changing the screens.

---

## Payroll and benefits

**Payroll export** builds a CSV file. Ready-made formats cover common small-business payroll providers. A standard file covers any other provider. After download, an admin can confirm the file was sent to their payroll provider. A compact **recent exports** panel shows which downloads are confirmed.

**Benefits** exports include a generic carrier change file plus seven named-carrier layouts for common national carriers. Column order can be set for each vendor or carrier.

On Lite and Premium, Company settings can add a **benefits enrollment portal** tab on the employee profile. The tab links to any broker or carrier enrollment site the company chooses. Optionally, HR records when the employee completed enrollment. The product does not store protected health information or carrier sign-in details.

```mermaid
flowchart LR
    Records["People records"] --> Kind{"Which file"}
    Kind -- "Payroll" --> Payroll["Ready-made format or standard file"]
    Kind -- "Benefits" --> Benefits["Generic or named-carrier layout"]
    Payroll --> PayCols["Column order for that vendor"]
    Benefits --> BenCols["Column order for that carrier"]
    PayCols --> PayFile["CSV file"]
    BenCols --> BenFile["Change file"]
    PayFile --> Confirm["Admin confirms sent to provider"]
    Confirm --> Panel["Recent exports panel"]
```

```mermaid
flowchart LR
    LitePrem["Lite or Premium"] --> Portal["Benefits enrollment portal tab"]
    Portal --> Link["Link to broker or carrier site"]
    Portal --> Done["Optional completion timestamp"]
    Done --> NoPHI["No PHI or carrier credentials stored"]
```

The direct deposit form includes safeguards. An employee can split pay across more than one direct deposit account.

Sensitive personal data is protected.

---

## AI advisor

The AI advisor runs only on fictional demo companies.

It is a read-only guide. It helps a person find the right screen. It also offers a de-identified workforce view, with no names or contact details. Small groups are suppressed.

A suggestion is applied in two steps, and only by a person. A permitted person reviews a plain list of suggested changes, then confirms. The advisor never acts on its own. Only low-risk changes are allowed, such as reassigning a manager, moving a department, or assigning a task. Terminations, pay, and permissions are refused. Manager and department changes can be undone.

## AI guide

Each seat gets a downloadable **AI guide**. People bring their own AI app. The company does not run that app.

The guide has click-by-click workflows. A **HRis helps** tab shows help for the viewer's level and below. My Desk shows a collapsed AI guide card.

```mermaid
flowchart TB
    Seat["Each seat"] --> Guide["Downloadable AI guide"]
    Guide --> Own["People bring their own AI app"]
    Guide --> Steps["Click-by-click workflows"]
    Guide --> Helps["HRis helps tab"]
    Helps --> Level["Viewer's level and below"]
    Desk["My Desk"] --> Card["Collapsed AI guide card"]
```

---

## High-level architecture

The diagram is intentionally general. It shows the product's shape, not implementation details.

```mermaid
flowchart LR
    U["Browser and phone: employees, managers,<br/>admins, consultants, candidates"] --> W["Web application<br/>role-aware UI"]
    W --> A["Application services<br/>permissions, workflows, audit"]
    A --> D[("Managed relational database")]
    A --> Cal["Calendar provider<br/>free/busy and events"]
    A --> Vid["Video meeting provider<br/>meeting links"]
    A --> Advisor["Read-only AI advisor<br/>fictional demo companies only"]
    A --> Guide["Downloadable AI guide<br/>people bring their own AI app"]
    A --> M["Transactional email<br/>invites and notifications"]
    A --> Docs["Document storage<br/>resumes, policies, signatures"]
    A --> Jobs["Organic job feeds and free<br/>job-board search for open postings"]
    A --> Export["Payroll and benefits files"]
    A --> Ret["Scheduled retention job"]
    A --> CC["Command Center companion<br/>aggregate metrics for consultants"]
```

Design principles:

- **Permissions are checked on the server** for every action. The UI only reflects what the server allows.
- **A person confirms.** A person extends every offer, and the candidate accepts. Acceptance hires the person. Nothing rejects a candidate on its own. The advisor suggests, a person confirms, and it runs only on fictional demo companies.
- **Audit by default.** Corrections, assists, scheduling events, investigation actions, exit actions, fallbacks, permission changes, and Form I-9 actions are attributed to the person who acted. Each view of an employee record is logged.
- **Scheduled retention.** Deleted messages stay until the company period ends. A legal hold stops removal. A schedule shows when each Form I-9 can be purged.
- **Opt-in filings.** Automated state new-hire reporting and E-Verify are built and turned off. A company opts in before either one runs.
- **Data minimization.** Records without sensitive personal data never store it. Complete-record demo data in this showcase is fictional only.
- **Consultant Command Center.** The companion app receives only aggregate company metrics and workforce history summaries. Consultants open it from a client company or the company switcher. No employee personal information crosses that boundary.
- **Every change ships through review.** Each change goes through a pull request, automated checks, and production verification. A required package smoke-test suite runs for every product package.

---

## About this showcase

- All names, companies, and records in the screenshots are **fictional demo data**.
- Screenshots were cropped to remove browser chrome, stripped of image metadata, and blurred where needed.
- The product source code is private and is not included here.
