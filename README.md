# README — How to Use This Hub

> This hub is the single source of truth for managing new starter onboarding and employee offboarding at Fitch Group. Everything from IT setup to access permissions and device management is tracked here.
> 
Template can be found here: https://admitted-bit-11c.notion.site/HR-Onboarding-Offboarding-Hub-313db4f64cee816e9d99e35aba97c6d2
---

## 🎯 What Is This For?

This workspace replaces manual spreadsheets and email chains with a structured, trackable system. It ensures that every time someone joins or leaves the business, nothing falls through the cracks — whether that's a missing software licence, an ungranted SharePoint folder, or a device that hasn't been returned.

It is designed to be used by **HR**, **IT**, and **Managers** working together.

---

## 🗂️ What's Inside

| Section | Purpose |
| 🟢 **New Starter Onboarding** | Database tracking every task required to set up a new employee |
| 🔴 **Leaver Offboarding** | Database tracking every task required when an employee leaves |
| ⚙️ **Automation Setup Guide** | Step-by-step instructions for connecting to Outlook, Jira, and ServiceNow via Power Automate |

---

## 🟢 Onboarding — How It Works

When a new starter is confirmed, HR or the hiring manager creates a new record in the **🟢 New Starter Onboarding** database.

**Fill in the following at the point of creation:**

- Full name and start date
- Department and manager name
- Employment type — **Permanent** or **Contractor**
- Device required
- Software needed outside of Office 365
- Shared folders and SharePoint groups to be granted access to
- Email distribution lists and Teams/Slack groups to be added to

**The system then handles:**

- Automatically raising an IT ticket in **Jira** and/or **ServiceNow** with all the setup details
- Adding a **calendar event** to the shared Outlook calendar for the start date
- Sending **daily reminder emails** to the manager and IT if tasks are still incomplete as the start date approaches

**Contractor-specific steps:**

If the employment type is set to **Contractor**, two additional checkboxes appear in the record — one to confirm timesheet information has been sent, and one to confirm the Accounts contact has been shared with the new starter. These must be completed before the start date.

**Manager responsibility:**

Once a record is created, the manager will receive an automated reminder email asking them to grant the new starter access to the relevant shared drives and SharePoint folders/groups listed in the record. The **Manager Access Reminder Sent** checkbox confirms this has been done.

---

## 🔴 Offboarding — How It Works

When an employee hands in their notice or a leaver date is confirmed, HR creates a new record in the **🔴 Leaver Offboarding** database.

**Fill in the following at the point of creation:**

- Leaver's full name and last working day
- Department and manager name
- Employment type
- Distribution lists, shared folders, and SharePoint sites to be removed from
- Software licences to reclaim
- Devices to be returned

**The system then handles:**

- Raising an IT offboarding ticket in **Jira** and/or **ServiceNow**
- Adding the last working day to the shared **Outlook calendar**
- Sending **daily reminder emails** to the manager and IT for any incomplete tasks in the 5 days leading up to the last working day

**All access removal and device return must be completed on or before the last working day.** The record will not show as **Complete** until every checkbox has been ticked.

---

## ✅ Status Tracker

Every record has a **Status** field. Keep this updated as work progresses:

| Status | Meaning |
| 🔴 Not Started | Record created, no tasks completed yet |
| 🟡 In Progress | Some tasks done, still outstanding items |
| 🟢 Complete | All checkboxes ticked, fully processed |

---

## 👥 Who Does What

**HR**

- Creates all new onboarding and offboarding records
- Sends contractor timesheet info and Accounts contact
- Confirms employment type and any contractor-specific requirements
- Updates Status to Complete once all steps are verified

**Manager**

- Grants new starter access to shared drives and SharePoint folders/groups before day one
- Confirms device requirements at least 5 working days before start date
- Confirms all devices have been returned during offboarding

**IT**

- Works from the auto-generated Jira or ServiceNow ticket
- Provisions Office 365 account, assigns software licences, prepares device
- Adds user to distribution lists and Teams/Slack groups
- Removes all access and reclaims licences on the leaver's last day
- Ticks off checkboxes in the Notion record as tasks are completed

---

## ⚙️ Automation

This hub is designed to connect to **Microsoft Power Automate** for three automated workflows:

1. **Outlook Calendar Sync** — start dates and last working days appear automatically in the shared HR calendar
2. **IT Ticket Creation** — a Jira and/or ServiceNow ticket is raised automatically when a new record is created, pre-populated with all the relevant details
3. **Reminder Emails** — daily automated emails flag outstanding tasks to the manager and IT as the date approaches

Full setup instructions are in the [⚙️ Automation Setup Guide](https://www.notion.so/Automation-Setup-Guide-Power-Automate-Outlook-Ticketing-313db4f64cee817e8af8ddb7dbc1d705?pvs=21).

---

## 💡 Tips

- Filter the databases by **Status** to see only active or incomplete records
- Each record has its own page with a full task checklist — open it by clicking the record title
- The example records (📋 EXAMPLE — Jane Smith and 📋 EXAMPLE — Tom Baker) can be used as a reference and deleted once you're comfortable with the system
