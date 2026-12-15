# RPA Projects

UiPath projects I built, from invoice processing with IXP to CV screening with Gemini and leave requests through Action Center. Settings come from a config file or Orchestrator assets, so nothing is hard-coded.

## Projects

### 1. Intelligent Invoice Processing
`REFramework` `Document Understanding (IXP)` `Action Center` `Data Service` `AWS EC2`

Two robots that take supplier invoices from email to a database. A person only steps in when an invoice needs review.

- **Dispatcher:** checks the inbox every two hours during business hours, stores each PDF in a storage bucket under its SHA256 hash, and adds it to a queue. The same file is never processed twice.
- **Performer:** reads each invoice and its line items with a trained IXP model, then checks quantity × rate, subtotal, tax after discount, and total. It also catches unknown vendors, duplicate invoice numbers, and PDFs that are not invoices.
- **Review:** invoices with errors, or a total above 20,000, go to Action Center with a note on every wrong field.
- **Result:** approved invoices are saved to Data Service with their line items. Rejected ones are logged with the reviewer's name and reason. Both processes run on an unattended robot hosted on AWS EC2.

[Project details](Projects/IXP%20Invoice%20Processing)

### 2. HR Candidate Screening
`UiPath` `Gemini API` `Gmail` `Excel`

Scores each CV against the job description with Gemini and files it.

- Reads every PDF in the CV folder. Scanned CVs with no text are read with OCR.
- CVs that score at or above the threshold (75 by default) move to a Shortlisted folder as `Name_Phone.pdf`. The rest move to a Rejected folder, so nothing is deleted.
- Each candidate gets an acceptance or rejection email. A setting decides whether it is sent right away or saved as a draft for review.
- The Excel report lists every CV ranked by score, with the reason and what happened to it.
- One bad CV does not stop the run. If the main API key fails, it switches to a backup key.

[Project folder](Projects/HR_AssistantCheckCVs)

### 3. Time-Off Requests
`UiPath Forms` `Assistant` `Action Center` `Orchestrator Queues` `Data Service`

Two robots that handle leave requests from the form to the manager's decision.

- **RequestForm:** the employee opens a form in UiPath Assistant that already shows their name, department and days left for this year and next, read from Data Service. Requests that are invalid, longer than the limit, or more than the balance are blocked, and the employee confirms before anything is sent. Inactive employees cannot book leave.
- **Pending requests count too:** each request is saved as Pending when it is sent, so its days come off the balance right away and cannot be booked twice.
- **Approval:** each request becomes an Action Center task for the manager, showing the employee's days left. The decision is saved on the request record in Data Service and the employee gets an email.
- **Result:** no manual counting of leave days, no lost requests, and a full record of every decision.

[Project details](Projects/TimeOffRequests)

### 4. Yearly Vendor Report
`REFramework` `Orchestrator Queues` `UI Automation` `Excel` `AWS EC2` · *UiPath Academy Automation Developer Professional training project*

Two robots that build each client's yearly report in ACME System 1, from the open work item to the uploaded file.

- **Dispatcher:** reads every page of the Work Items table and queues one item per open WI4 client. The queue uses the work item ID as a unique reference, so no client is queued twice.
- **Performer:** downloads the client's twelve monthly reports, merges them into one Excel file, uploads it and closes the work item with the confirmation hash. A month without a report is logged and skipped; a client with no reports ends as a Business Exception instead of being marked done.
- **Report:** each run ends with one email holding a combined Excel file for all clients.
- **Result:** runs unattended on a robot hosted on AWS EC2, about 2–3 minutes per client with no manual steps.

[Project details](Projects/GenerateYearlyReport)

## Certificates
In the [Certifications](Certifications) folder:
- Automation Developer Professional Training (UiPath)
- Microsoft Power Platform Functional Consultant Associate (PL-200)
- Automation Developer Associate Training (UiPath)
- Automation Business Analyst Associate Training (UiPath)
- RPA Mahara Tech, parts 1 and 2
- C# Basic
- Python Basic

## Contact
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hosnielsharkawi)
