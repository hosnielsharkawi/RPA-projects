# Time-Off Requests (UiPath Assistant + Action Center)

Employees request leave from a form in UiPath Assistant. The manager approves or rejects it in Action Center, the decision is saved in Data Service, and the employee gets an email. Nobody has to chase requests or count leave days by hand.

**Stack:** UiPath Forms, UiPath Assistant, Data Service, Orchestrator (Queues, Assets), Action Center, SMTP email

## What it does

- **Knows who is asking.** The robot reads the employee's email from Assistant and finds them in the TimeOffEmployees entity: name, department and yearly balance. Nobody types their own details. Employees marked Inactive are treated as not registered, so people who left cannot book leave.
- **Shows the real balance.** Days left = yearly balance - approved days - days still waiting for a decision, worked out separately for this year and next year.
- **Stops bad requests before they are sent.** The form blocks an end date before the start date, a request longer than the limit (90 days by default), weekend-only dates, and more days than the employee has left. The robot checks again after the form is submitted.
- **No double booking.** Each request is saved as Pending the moment it is sent, so those days come off the balance right away and cannot be requested twice.
- **Asks for a reason only when needed.** The Reason field appears, and is required, only for Other and Emergency leave.
- **Nothing is sent by accident.** Closing the form with X still returns what was filled in, so the robot asks the employee to confirm the type, dates and days before anything is saved.
- **The manager sees everything in one place.** The Action Center task shows the request, the reason and the employee's days left. Sick and emergency leave get high priority.
- **Keeps a record.** The manager's decision, comment, name and decision date are saved on the request record.
- **Tells the employee.** The employee gets an email with the decision and the manager's comment. If the balance is used up, the form does not open and a message explains why.

## How it works

```mermaid
flowchart LR
    A[Employee opens the form in Assistant] --> B[RequestForm: balance for this year and next]
    B -->|balance left| C[Form with name, department and days left]
    B -->|no balance| X[Message: balance used up]
    C -->|valid request| P[(TimeOffRequests: Pending)]
    P --> D[[Queue: timeOffQueue]]
    D -->|queue trigger| E[Approval: Action Center task]
    E --> F{Manager decides}
    F --> G[(TimeOffRequests: Approved / Rejected)]
    G --> H[Email to employee]
```

### RequestForm (`RequestForm/`)
Runs on the employee's machine from UiPath Assistant. It reads the employee and their requests from Data Service, shows the form, checks the request, asks the employee to confirm, saves it as Pending and adds it to the queue with the record Id. If the queue step fails, the Pending record is deleted so it does not hold the employee's days. The employee always gets a message: request sent (with its request number), request not possible (and why), or a technical problem.

### Approval (`Approval/`)
Started by a queue trigger, one request per job. It creates the Action Center task for the approver (an Orchestrator asset), waits for the decision without holding a robot, updates the request record, closes the queue item and emails the employee. A failed email is logged and does not send the request back to the manager.

## Data Service

| Entity | Fields |
|---|---|
| TimeOffEmployees | EmployeeEmail, EmployeeName, MachineUser, Department, AnnualBalance, Status (Active / Inactive) |
| TimeOffRequests | RequestID, Employee (link to TimeOffEmployees), Department, LeaveType, RequestDate, StartDate, EndDate, LeaveYear, TotalDays, Reason, Status, Comment, ApprovedBy, DecisionDate |

Department, LeaveType and both Status fields are choice sets, so a new department or leave type is added in Data Service without changing the robot.

## Design choices

- **No hard-coded values.** Queue, folder, limits, task catalog and email settings are in `Data/Config.json`. The approver email and the email password are Orchestrator assets.
- **Small workflows.** Finding the employee, working out the balance, saving the request and building the email are separate workflows that can be tested alone.
- **Clear errors.** Business problems (no balance, unknown employee, unknown decision) end the item without retry. Technical problems are retried by the queue.

## Setup

1. In Data Service, create the choice sets (TimeOffDepartments, TimeOffLeaveTypes, TimeOffStatuses, TimeOffEmployeeStatuses) and the two entities above, then add the employees as Active.
2. Create in Orchestrator: the `timeOffQueue` queue with a queue trigger for the Approval process, the `TimeOffApproverEmail` asset, the email password Secret asset, and the `TimeOffApprovals` task catalog.
3. Update `Data/Config.json` in both projects, then publish them. RequestForm is started by employees from Assistant.
