# Intelligent Invoice Processing (UiPath IXP)

Vendors send invoices as PDF attachments. Before this project, someone had to open each one, type it into the system, check the math, and look for duplicates. Now two robots do the work. A person only steps in when an invoice is wrong or very large.

**Runs in the cloud:** both processes run on an unattended robot hosted on an **AWS EC2** server that is up 24/7, with no one logged in. A time trigger runs the Dispatcher every two hours during business hours (Sunday to Thursday, 9 AM to 5 PM, Egypt time). Emails that arrive outside those hours are picked up at the first run of the next working day.

**Stack:** UiPath REFramework, Unattended Robot on AWS EC2, Document Understanding (IXP), Orchestrator (Queues, Storage Buckets, Assets), Action Center, Data Service, Integration Service (Gmail IMAP)

## What it does

- **Reads invoice emails on its own.** It takes only emails from approved senders that have a PDF attached. Each processed email is moved to a separate folder.
- **Never processes the same file twice.** Each PDF is stored under its SHA256 hash, so a re-sent file is spotted before it reaches the queue.
- **Extracts the full invoice.** A trained IXP model reads the header (number, vendor, dates, subtotal, discount, tax, total, currency) and every line item.
- **Checks the math.** For each line, quantity × rate must equal the amount. The lines must add up to the subtotal, the tax is calculated after the discount, and subtotal − discount + tax must equal the total.
- **Catches bad data.** It flags unknown vendors, duplicate invoice numbers, missing required fields, and PDFs that are not invoices at all.
- **Sends problem invoices to a person.** Invoices with errors, or with a total above a set limit (20,000 by default), go to Action Center. The reviewer sees a note on every wrong field and can fix it or reject the invoice.
- **Saves clean data.** Approved invoices are saved to Data Service with their line items and linked to the vendor record.
- **Keeps a record of every decision.** Each queue item's output shows whether the invoice was approved or rejected, the reviewer's name, the rejection reason, and the review reasons.

## How it works

```mermaid
flowchart LR
    A[Gmail inbox] -->|approved senders + PDF| B[Dispatcher]
    B -->|PDF stored by SHA256| C[(Storage Bucket)]
    B -->|one item per invoice| D[[Queue]]
    D --> E[Performer - REFramework]
    C --> E
    E --> F[IXP extraction]
    F --> G{Math, vendor and<br/>duplicate checks}
    G -->|OK and under limit| H[(Data Service:<br/>Invoices + InvoiceLines)]
    G -->|errors or over limit| I[Action Center review]
    I -->|approved| H
    I -->|rejected| J[Business exception<br/>with reviewer + reason]
```

### Dispatcher (`Dispatcher/`)
1. Reads the approved senders from an Orchestrator asset. `BuildEmailSearchFilter.xaml` turns them into one IMAP search, so only emails from those senders that have attachments are fetched.
2. `ProcessEmails.xaml` handles each email on its own. It keeps PDFs under the size limit, and `UploadEmailToStorageBucket.xaml` uploads each one to the storage bucket and then adds a queue item.
3. Moves the email to a "processed" folder.

One bad email does not stop the run. Its error is logged, and the email either stays in the Inbox for the next run or moves to a failed folder if one is set. Only Orchestrator errors, such as a missing queue or no permission, stop the run, so no email is lost.

### Performer (`Performer/`, REFramework)
For each queue item, the Performer:
1. Downloads the PDF to a temp folder.
2. Extracts it with IXP.
3. Validates the fields.
4. Checks for duplicates and the vendor.
5. Sends the invoice to review if needed.
6. Saves it to Data Service.

The temp file is deleted whether the item succeeds or fails. Business errors (not an invoice, rejected by the reviewer) end as Business Exceptions. System errors are retried by the queue.

## Design choices

- **No hard-coded values.** Every name, limit, and field mapping comes from `Data/Config.json` (Performer), `Configuration/Config.xlsx` (Dispatcher), or Orchestrator assets.
- **Small workflows.** Each step is its own workflow under `Performer/Workflows/Invoices/`, so it can be tested and changed alone.
- **Annotated activities.** Every activity in both projects has a short note in Studio: what it does, what it takes in, and what it gives back. The standard REFramework activities keep UiPath's own notes.
- **Clear logs.** The logs show one line per field and one per line item, which makes failures easy to trace.

## Setup

1. Create in Orchestrator: the queue, the two storage buckets, the `ApprovedEmails` and `InvoiceReviewThreshold` assets, and the `InvoiceReview` task catalog.
2. Create the Data Service entities `Invoices`, `InvoiceLines` and `VendorsList`.
3. Deploy your own IXP project and point `ExtractInvoiceData.xaml` to it.
4. Connect a Gmail account in Integration Service and select it in the Dispatcher.
5. Update the config files with your names, then publish both processes.
6. Add a time trigger for the Dispatcher with your business hours, for example `0 0 9-17/2 ? * SUN-THU *` (every two hours, Sunday to Thursday, at 9:00, 11:00, 13:00, 15:00 and 17:00).
