# Time-Off Requests (UiPath Assistant + Action Center)

Employees request leave from a form in UiPath Assistant. The manager approves or rejects it in Action Center, the decision is saved to Excel, and the employee gets an email. Nobody has to chase requests or count leave days by hand.

**Stack:** UiPath Forms, UiPath Assistant, Orchestrator (Queues, Assets), Action Center, Excel on OneDrive (Integration Service), SMTP email

## What it does

- **Knows who is asking.** The robot reads the employee's email from Assistant and looks up their name and yearly balance in the Employees sheet. Nobody types their own name or balance.
- **Shows the real balance.** Days left = yearly balance - approved days - days still waiting for a decision, worked out separately for this year and next year (by the start date of each request).
- **Stops bad requests before they are sent.** The form blocks an end date before the start date, a request longer than the limit (90 days by default), weekend-only dates, and more days than the employee has left. The robot checks again after the form is submitted.
- **No double booking.** Requests still waiting for the manager count against the balance, so the same days cannot be requested twice.
- **The manager sees everything in one place.** The Action Center task shows the request, the reason and the employee's days left. Sick and emergency leave get high priority.
- **Keeps a record.** Every decision is added to the TimeOffRequests sheet with the manager's comment and the decision date.
- **Tells the employee.** The employee gets an email with the decision and the manager's comment. If the balance is used up, the form does not open and a message explains why.

## How it works

```mermaid
flowchart LR
    A[Employee opens the form in Assistant] --> B[RequestForm: balance for this year and next]
    B -->|balance left| C[Form with name, email and days left]
    B -->|no balance| X[Message: balance used up]
    C -->|valid request| D[[Queue: timeOffQueue]]
    D -->|queue trigger| E[Approval: Action Center task]
    E --> F{Manager decides}
    F --> G[(TimeOffRequests sheet)]
    G --> H[Email to employee]
```

### RequestForm (`RequestForm/`)
Runs on the employee's machine from UiPath Assistant. It reads the balance from Excel and the open requests from the queue, shows the form, checks the request, and adds it to the queue. The employee always gets a message: request sent, request not possible (and why), or a technical problem.

### Approval (`Approval/`)
Started by a queue trigger, one request per job. It creates the Action Center task for the approver (an Orchestrator asset), waits for the decision without holding a robot, saves it to Excel, closes the queue item and emails the employee. A failed email is logged and does not send the request back to the manager.

## Design choices

- **No hard-coded values.** Queue, folder, sheet names, limits, task catalog and email settings are in `Data/Config.json`. The approver email and the email password are Orchestrator assets.
- **Small workflows.** Reading the sheets, counting pending days, working out the balance and building the email are separate workflows that can be tested alone.
- **Clear errors.** Business problems (no balance, unknown employee, unknown decision) end the item without retry. Technical problems are retried by the queue.

## Setup

1. Create in Orchestrator: the `timeOffQueue` queue with a queue trigger for the Approval process, the `TimeOffApproverEmail` asset, the email password Secret asset, and the `TimeOffApprovals` task catalog.
2. Create `LeaveBalance.xlsx` on OneDrive with two sheets: **Employees** (EmployeeEmail, EmployeeName, MachineUser, AnnualBalance) and **TimeOffRequests** (RequestID, EmployeeEmail, EmployeeName, Department, RequestDate, StartDate, EndDate, TotalDays, LeaveType, Reason, Status, Comment, ApprovalDate).
3. Connect OneDrive in Integration Service and select the file in both projects.
4. Update `Data/Config.json` in both projects, then publish them. RequestForm is started by employees from Assistant.
