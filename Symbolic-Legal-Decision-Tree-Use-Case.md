
# 🧠 Symbolic Legal Decision Tree for Procedural Due Process Motions (CCP §473.5)

> **Author**: Pradeep Kumar  
> **Source Case**: *Manson, Iver & York v. Black*, 176 Cal.App.4th 36 (2009)  
> **Computational Model**: Symbolic AI (ImandraML)  
> **Purpose**: Explainable decision logic for relief from default judgment under California procedural and constitutional law

---

## 🧭 Overview

This article formalizes the legal decision process governing **motions to set aside default judgments** under California Code of Civil Procedure **§473.5**, blending:

- **Statutory deadlines** (180-day rule)
- **Procedural participation**
- **Constitutional due process overrides**
- **Judicial discretion from case law (Peralta, Manson, Anastos)**

We model this using a **symbolic decision tree**, implementable in ImandraML, to support **verifiable, explainable AI-based legal decision systems**.

---

## ⚖️ Legal Foundations

| Doctrine | Rule |
|---------|------|
| **CCP §473.5** | Motion to vacate must be filed within 180 days after service. |
| **Participation Doctrine** | Relief may be barred if the party participated before default. |
| **Peralta v. Heights Med. Ctr. (1988)** | A default judgment without proper notice is void. |
| **Manson v. Black (2009)** | Due process violation overrides strict procedural bars. |

---

## 🌲 Symbolic Decision Tree Logic

The following symbolic decision tree encodes the logic:

\`\`\`text
                                                   ┌────────────────────────────────────┐
                          │      timeliness: Late / Timely     │
                          └────────────────────────────────────┘
                                       /          \
                            Timely                   Late
                            /                             \
                 ReliefGranted        ┌──────────────────────────────────────┐
                                      │      participated_before_default?    │
                                      └──────────────────────────────────────┘
                                          /                      \
                              Participated                  DidNotParticipate
                                 /                                  \
        ┌───────────────────────────────┐            ┌──────────────────────────────────┐
        │  due_process_violation?       │            │ due_process_violation?          │
        └───────────────────────────────┘            └──────────────────────────────────┘
            /               \                              /                  \
      Yes             No                        Yes                  No
      │               │                         │                    │
ReliefGranted  ReliefDenied     ReliefGranted     ReliefGranted
\`\`\`

---

## 🔤 Natural Language Summary of Branches

### 🟢 Branch 1: **Motion is timely**
- **Rule**: CCP §473.5 permits relief if motion is filed ≤180 days after service.
- **Outcome**: `ReliefGranted`

### 🔴 Branch 2: **Motion is late & party participated & no due process violation**
- **Rule**: Procedural bar applies; party had notice and failed to act.
- **Outcome**: `ReliefDenied`

### 🟡 Branch 3: **Motion is late, but due process was violated**
- **Rule**: Peralta doctrine overrides deadline—notice failure is fatal.
- **Outcome**: `ReliefGranted`

### ⚪ Branch 4: **Motion is late, no participation, and no due process violation**
- **Rule**: Court may still grant relief under equitable doctrines.
- **Outcome**: `ReliefGranted`

---

## 🔍 Formal Symbolic Function (ImandraML)

\`\`\`ocaml
type relief_outcome =
  | ReliefGranted
  | ReliefDenied

type timeliness =
  | Timely
  | Late

type participation =
  | ParticipatedBeforeDefault
  | DidNotParticipate

type due_process_status =
  | DueProcessViolated
  | NoDueProcessViolation

let decide_relief (t : timeliness) (p : participation) (dp : due_process_status) : relief_outcome =
  match t with
  | Timely -> ReliefGranted
  | Late ->
    match p, dp with
    | ParticipatedBeforeDefault, NoDueProcessViolation -> ReliefDenied
    | _, DueProcessViolated -> ReliefGranted
    | _, _ -> ReliefGranted
\`\`\`

---

## ✅ Verifiable Theorems

### Theorem 1: **Due Process Supremacy**
\`\`\`ocaml
verify (fun (p:participation) ->
  decide_relief Late p DueProcessViolated = ReliefGranted)
\`\`\`

### Theorem 2: **Procedural Bar Applies Without Violation**
\`\`\`ocaml
verify (fun () ->
  decide_relief Late ParticipatedBeforeDefault NoDueProcessViolation = ReliefDenied)
\`\`\`

### Theorem 3: **Timeliness Immunity**
\`\`\`ocaml
verify (fun (p:participation) (dp:due_process_status) ->
  decide_relief Timely p dp = ReliefGranted)
\`\`\`

---

## 🧠 Legal-AI Implications

| Feature | Benefit |
|--------|---------|
| ✅ **Explainable AI** | Each branch directly corresponds to statute or precedent. |
| 🔎 **Auditable logic** | Every conclusion traceable to source law (CCP, Peralta, Manson). |
| 🧩 **Modular Extension** | Easily integrate with additional predicates: e.g., `relied_on_bad_advice`. |
| ⚖️ **Ethically aligned** | Mirrors due process prioritization, avoiding black-box pitfalls. |

---

## 🧪 Future Work

- Integrate this tree with a **natural language explanation generator** (NLEG).
- Link to **case intake questionnaires** that auto-generate Imandra inputs.
- Create **state diagrams** and **coverage analysis** using `Modular_decomp.top`.
- Extend symbolic logic to include **§415.20(b) service defects**.

---

## 📚 References

- California Code of Civil Procedure §473(b), §473.5  
- *Manson v. Black*, 176 Cal.App.4th 36 (2009)  
- *Peralta v. Heights Med. Ctr.*, 485 U.S. 80 (1988)  
- *Anastos v. Lee*, 118 Cal.App.4th 1314 (2004)  
- Kumar, P. (2025). *Computational Formalization of Legal Reasoning: ASP Approach...*  

---

## 🧑‍⚖️ Suggested Usage in Legal Tech

- ✅ Default judgment triage tools
- ✅ Judicial decision-support dashboards
- ✅ Claims automation under CCP §116.720
- ✅ Law school legal reasoning visualizations
- ✅ Trustworthy legal AI for case triage,court filings
