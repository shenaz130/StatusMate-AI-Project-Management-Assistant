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

- `meeting_notes.csv` – Development meeting records M01–M02
- `project_tasks.csv` – Six corresponding development tasks
- `README.md` – Project documentation
- `.gitignore` – Version control exclusions

The final notebook and dependency files will be added following final execution verification.

## Installation and Execution

1. Download the final notebook and development CSV files.
2. Open the notebook in Google Colab.
3
