# 🧰 Architecture

## Core Components
- `timeline.lp` – Encodes days, deadlines, and tolling logic
- `service_defect.lp` – Rules for improper service and rebuttals
- `judgment_reasoning.lp` – Equitable doctrine, prejudice, default handling
- `case_facts.lp` – Real-world facts entered via intake
- `explain.lp` – Natural-language explanation generator

## Toolchain
- [x] Python 3.11
- [x] Clingo 5.8.0
- [x] FO(.)/DOT logic mapping
- [x] Streamlit + Intake
