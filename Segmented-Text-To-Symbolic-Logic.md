# 🧠 CCP § 473.5 – Segmented Legal Logic Mapping

This table maps each logic unit from the segmentation plan to the statutory paragraph and its key condition, obligation, or right.

---

## 📘 Segmentation Table

| **Unit** | **Logic Predicate(s)** | **Statutory Clause** | **Role / Interpretation** |
|---------|-------------------------|-----------------------|----------------------------|
| **A** | `preconditions_met(X)`<br>`no_actual_notice(X)`<br>`default_entered(X)` | **CCP § 473.5(a)**<br>“When service of a summons has not resulted in actual notice… and a default or default judgment has been entered…” | ❗️ Condition — Preconditions for filing motion |
| **B** | `may_file_motion(X)`<br>`within_filing_window(X)` | **CCP § 473.5(a)**<br>“he or she may serve and file a notice of motion to set aside…” | ✅ Right — Procedural right to seek relief |
| **C** | `deadline_two_years(X, D1)`<br>`deadline_180_days(X, D2)`<br>`earlier_deadline(X, Earlier)`<br>`within_filing_window(X)` | **CCP § 473.5(a)**<br>“…in no event exceeding the earlier of: (i) two years after… or (ii) 180 days after service…” | ⏳ Temporal Exception — Filing deadline window logic |
| **D** | `motion_contents_ok(X)`<br>`includes_affidavit(X)`<br>`affidavit_explains_no_avoidance_or_neglect(X)`<br>`includes_draft_answer_or_pleading(X)` | **CCP § 473.5(b)**<br>“shall be accompanied by an affidavit… and a copy of the answer…” | 📝 Obligation — Motion content requirements |
| **E** | `court_may_grant_relief(X)`<br>`not avoided_service(X)`<br>`not inexcusable_neglect(X)` | **CCP § 473.5(c)**<br>“Upon a finding… court may set aside the default…” | ⚖️ Judicial Discretion — Relief determination by court |

---

## 🧩 Segment Summary Table

| **Logic Unit** | **Segment Role**         | **LLM Tag**            |
|----------------|--------------------------|-------------------------|
| A              | Condition                 | `Condition`             |
| B              | Procedural Right          | `Right`                 |
| C              | Temporal Exception        | `TemporalException`     |
| D              | Filing Obligation         | `Obligation`            |
| E              | Judicial Relief Criteria  | `JudicialFinding`       |

---

> This document is designed to support legal engineers, LLM developers, and compliance analysts working with symbolic logic and statute-grounded legal reasoning.This should not be used for practice of law.
