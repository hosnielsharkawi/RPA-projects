# Yearly Vendor Report (ACME System 1)

Built as the final project of the UiPath Academy Automation Developer Professional training. Two UiPath robots that build each client's yearly report in ACME System 1. A person used to open every work item, download twelve monthly reports, copy them into one file, upload it and close the work item. Now the robots do all of it, and the person gets one email at the end with every client's report.

Both robots run unattended on an AWS EC2 Windows machine, started from UiPath Orchestrator in Automation Cloud.

**Stack:** UiPath REFramework, Automation Cloud Orchestrator (Queues, Assets), unattended robot on AWS EC2, Modern UI Automation (Edge), Excel and CSV activities, SMTP email

## How it works

```mermaid
flowchart LR
    A[Dispatcher] -->|reads every page of Work Items| B{Open WI4 items}
    B -->|one item per client, Reference = WIID| Q[[AcmeClientQueue]]
    Q --> P[Performer]
    P --> D[Download 12 monthly CSV reports]
    D --> M[Merge into one Excel file]
    M --> U[Upload and read the confirmation hash]
    U --> W[Work item: Completed, comment = hash]
    W --> S[One email per run with the combined Excel report]
```

### Dispatcher (`DispatcherfForACMESystemGenerateYearlyReport/`)
- Signs in to ACME with the `acmeCreds` credential asset and reads **every page** of the Work Items table.
- Keeps the open WI4 items, opens each one and reads the client's TaxID, name, address and city.
- Adds one queue item per work item. The queue enforces unique references (WIID), so running the Dispatcher twice never queues the same client twice.
- Always logs out and closes the browser, also when something fails (a screenshot is saved for the error).

### Performer (`PerformerfForACMESystemGenerateYearlyReport/`, REFramework)
- Closes any Edge left open by an earlier run before it starts, so every job begins clean.
- For each client, downloads the monthly reports for the configured year, January to December, into its own folder in `Data\Temp`. It moves on as soon as each file lands instead of waiting a fixed time.
- A month without a report shows a browser alert. The robot accepts it, logs the month and skips it. A client with no reports at all ends as a Business Exception, so it is visible in the queue instead of being marked as done.
- Merges the months into `Yearly-Report-<year>-<TaxID>.xlsx` with Read CSV, Merge Data Table and Write Range (no custom code).
- Uploads the file, reads the confirmation hash from ACME's confirmation alert, and sets the work item to Completed with the hash as the comment. No hash means a System Exception, so the item is retried.
- Writes the hash, report file, months included and months without a report to the queue item's output, so every successful item shows what was done.
- At the end of the run, sends one email to the `acmeReportEmail` address with a combined Excel file (all clients plus a summary sheet), then deletes the per-client reports and keeps only the combined one in `Data\Output`.
- If the ACME login fails, it emails the address stored in the `acmeAlertEmail` asset.

## Results
- Runs unattended in the cloud: the robot on AWS EC2 picks up the job from Orchestrator, with no one logged in to the machine.
- A client's yearly report takes about 2–3 minutes end to end on a small EC2 instance, with no manual steps.
- Every open WI4 work item is covered, across all pages of the table.
- Months without reports and clients without data are reported, never silently skipped.

## Setup
1. In Orchestrator (folder `Development`):
   - The `AcmeClientQueue` queue, with unique references enforced.
   - The `acmeCreds` credential asset (ACME login).
   - Text assets `acmeAlertEmail` (failed-login email), `acmeReportEmail` (gets the run's report) and `acmeSenderEmail` (the Gmail account that sends).
   - The `gmailPassword` secret asset (a Gmail app password for SMTP).
2. Check `Data\Config.xlsx` in both projects: folder, queue name, ACME URLs, `ReportYear` (it must be a year ACME offers in its Year list), `Months`, `TempFolder`, `OutputFolder`, `DownloadTimeoutSeconds`, `NoReportAlertSeconds` and the SMTP settings. All paths are relative to the project folder, so the project can be moved without changes.
3. On the robot machine, install the UiPath extension for Edge and allow automatic downloads from the ACME site (Edge policy `AutomaticDownloadsAllowedForUrls`).
4. Publish both projects. Run the Dispatcher on a schedule and the Performer with a queue trigger.
