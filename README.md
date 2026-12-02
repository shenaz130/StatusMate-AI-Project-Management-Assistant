# StatusMate | AI-Powered Project Management Assistant

**MAI104 – Project Management | Master of Artificial Intelligence**  
Seneca Polytechnic | Group 05 | December 2026

## Project Overview

StatusMate is an AI-powered project management assistant designed to reduce manual reporting effort, improve project information traceability and support informed decision-making.

The system transforms synthetic meeting notes and project task records into structured, evidence-grounded outputs while maintaining human oversight and accountability.

## Key Features

- AI-powered meeting summarization
- Automated action item extraction
- Project status report generation
- Source evidence verification
- Task owner and deadline consistency checks
- Human-in-the-loop approval, rejection and review
- Prevention of incomplete or inconsistent action approvals
- SQLite-based audit logging
- Approved action and review record CSV exports
- Interactive Gradio interface

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Google Gemini API | Generative AI integration |
| Pandas | Data processing |
| Gradio | Interactive user interface |
| SQLite | Audit logging |
| Google Colab | Development and execution |
| GitHub | Version control and collaboration |

## System Architecture

```mermaid
flowchart TD
    A[Meeting Notes and Task Records] --> B[Data Processing]
    B --> C[Gemini AI]
    C --> D[Structured AI Outputs]
    D --> E[Evidence and Consistency Validation]
    E --> F[Human Review]
    F --> G[Audit Logging]
    F --> H[Approved Action Export]
```

## Repository Structure

- `StatusMate_AI_Assistant.ipynb` – Tested AI assistant prototype.
- `requirements.txt` – Required Python dependencies.
- `meeting_notes.csv` – Development meeting records M01–M02
- `project_tasks.csv` – Six corresponding development tasks
- `README.md` – Project documentation

The final notebook and dependency files will be added following final execution verification.

## Installation and Execution

1. Download the notebook and both development CSV files.
2. Open the notebook in Google Colab.
3. Upload both CSV files to the Colab runtime.
4. Configure GEMINI_API_KEY in Colab Secrets and enable notebook access.
5. Run the notebook cells in order.
6. Open the generated Gradio interface.

## Responsible AI and Governance

- Synthetic development data only.
- Evidence-grounded outputs and source verification.
- Human approval before action authorization.
- Prevention of incomplete or inconsistent action approvals.
- Reviewer identification, timestamps and audit logging.
- Separation of development and evaluation datasets.
- Secure API credential management.

## Functional Testing

- Application launch: Passed.
- Gemini API integration: Passed.
- Meeting summarization: Passed.
- Action item extraction: Passed.
- Human approval: Passed.
- Incomplete action approval prevention: Passed.
- CSV file generation: Passed.

Final exported CSV contents require verification.
Independent model evaluation is separate from these
functional tests.

## Team Contributions

| Team Member | Role |
|---|---|
| Ghadeer | Project Manager |
| Shenaz | AI Development and Data Lead |
| Shourya | AI Risk and Evaluation Lead |
| Kishan | Results and Documentation Lead |

## Limitations

- The prototype uses synthetic data and is not intended
  for production deployment.
- AI-generated outputs require human verification.
- Quotation matching does not guarantee semantic correctness.
- API availability and free-tier quotas may affect execution.
- Development data contains M01–M02 only. Earlier exposure
  to the full meeting dataset limits claims of evaluation
  independence.

## AI Disclosure

Generative AI tools supported development, debugging
and documentation. The team remains responsible for
reviewing and validating the final deliverables.

## Academic Purpose

Developed for MAI104 Project Management,
Master of Artificial Intelligence, Seneca Polytechnic,
Group 05, December 2026.
1. Download the final notebook and development CSV files.
2. Open the notebook in Google Colab.
3
