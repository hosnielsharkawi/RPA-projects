# HR Candidate Screening (UiPath + Gemini)

HR puts the CVs for a job in one folder. The robot reads each CV, asks Gemini how well it matches the job description, files it as shortlisted or rejected, emails the candidate, and writes a report ranked by score. HR only reviews the top of the list instead of reading every CV.

**Stack:** UiPath, Gemini API (HTTP), UiPath Document OCR, Gmail (Integration Service), Excel

## What it does

- **Reads every CV in the folder.** Normal PDFs are read as text. Scanned CVs with no text layer are read with OCR.
- **Scores each CV with Gemini.** The CV and the job description are sent together, and Gemini replies in JSON with the name, email, phone, a short feedback line, a rating (Excellent, Good or Poor) and a score from 0 to 100.
- **Files the CV.** A score at or above the threshold (75 by default) moves the CV to the Shortlisted folder, the rest go to the Rejected folder. Each file is renamed `Name_Phone.pdf`. Nothing is deleted.
- **Emails the candidate.** Each candidate gets an acceptance or rejection email. One setting decides whether it is sent right away or saved as a Gmail draft so HR can check it first.
- **Writes a ranked report.** The Excel report lists every CV from the highest score down, with the feedback and what happened to it (shortlisted, rejected, email sent or saved as draft, or the error).

## How it works

```mermaid
flowchart LR
    A[CV folder] --> B[Read PDFs, OCR for scanned CVs]
    B --> C[Gemini: score against the job description]
    C --> D{Score >= threshold?}
    D -->|yes| E[Shortlisted folder + acceptance email]
    D -->|no| F[Rejected folder + rejection email]
    E --> G[Excel report, ranked by score]
    F --> G
```

| Workflow | Job |
|---|---|
| `Main.xaml` | Runs the steps in order and always writes the report, even if the run stops early |
| `HR-ReadCvsFolder.xaml` | Reads the text of each PDF (OCR when needed) |
| `HR-ApiRequests.xaml` | Sends each CV to Gemini and adds one report row per CV |
| `HR-ShortlistedProfiles.xaml` | Moves each CV to its folder and sends or drafts the email |
| `HR-WriteReport.xaml` | Writes the Excel report, highest score first |

## Handling problems

- **One bad CV does not stop the run.** A file that is not a PDF is skipped, a PDF that cannot be read stays in the folder, and a CV Gemini cannot score gets an error line in the report. The other CVs carry on.
- **Backup API key.** If the main Gemini key is refused or hits its limit, the robot switches to the second key. If both fail, it stops and still writes the report with every CV scored so far.
- **Safe requests.** The request to Gemini is built as real JSON and sent as UTF-8, so quotes, line breaks or Arabic text in a CV do not break it.

## Setup

1. Open `Configuration/Config.xlsx` and fill in: the job description and prompt, the two Gemini API keys, the CV folder path, the OCR API key, the email texts, the score threshold, and `SendEmails` (False = drafts, True = send).
2. Connect a Gmail account in Integration Service and select it in `HR-ShortlistedProfiles.xaml`.
3. Put the CVs in `Profiles/RandomCVs` and run `Main.xaml`.

Built for the Gemini API. Using another LLM means changing the request in `HR-ApiRequests.xaml`.
