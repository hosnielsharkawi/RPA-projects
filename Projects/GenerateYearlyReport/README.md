# Yearly Vendor Report (ACME System 1)

Built as the final project of the UiPath Automation Developer Professional certification. Two UiPath robots that build each client's yearly report in ACME System 1. A person used to open every work item, download twelve monthly reports, copy them into one file, upload it and close the work item. Now the robots do all of it and the person only checks the queue.

**Stack:** UiPath REFramework, Orchestrator (Queues, Assets), Modern UI Automation (Edge), Excel and CSV activities, Gmail (Integration Service)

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
```

### Dispatcher (`DispatcherfForACMESystemGenerateYearlyReport/`)
- Signs in to ACME with the `acmeCreds` credential asset and reads **every page** of the Work Items table.
- Keeps the open WI4 items, opens each one and reads the client's TaxID, name, address and city.
- Adds one queue item per work item. The queue enforces unique references (WIID), so running the Dispatcher twice never queues the same client twice.
- Always logs out and closes the browser, also when something fails (a screenshot is saved for the error).

### Performer (`PerformerfForACMESystemGenerateYearlyReport/`, REFramework)
- For each client, downloads the monthly reports for the configured year, January to December, into its own folder in `Data\Temp`. **Wait for Download** makes sure each file is complete before it is used.
- A month without a report is logged and skipped. A client with no reports at all ends as a Business Exception, so it is visible in the queue instead of being marked as done.
- Merges the months into `Yearly-Report-<year>-<TaxID>.xlsx` with Read CSV, Merge Data Table and Write Range (no custom code).
- Uploads the file, reads the confirmation hash, and sets the work item to Completed with the hash as the comment. No hash means a System Exception, so the item is retried.
- Keeps a copy of each uploaded yearly report in `Data\Output` (the `OutputFolder` setting, relative to the project folder), then deletes the client's temporary files.
- If the ACME login fails, it emails the address stored in the `acmeAlertEmail` asset.

## Results
- A client's yearly report takes about 2–3 minutes end to end, with no manual steps.
- Every open WI4 work item is covered, across all pages of the table.
- Months without reports and clients without data are reported, never silently skipped.

## Setup
1. In Orchestrator (folder `Development`):
   - The `AcmeClientQueue` queue, with unique references enforced.
   - The `acmeCreds` credential asset (ACME login).
   - The `acmeAlertEmail` text asset (who gets the failed-login email).
2. Connect Gmail in Integration Service for the alert email (Performer).
3. Check `Data\Config.xlsx` in both projects: folder, queue name, ACME URLs, `ReportYear` (it must be a year ACME offers in its Year list), `Months`, `TempFolder`, `OutputFolder` and `DownloadTimeoutSeconds`. All paths are relative to the project folder, so the project can be moved without changes.
4. Publish both projects. Run the Dispatcher on a schedule and the Performer with a queue trigger.
