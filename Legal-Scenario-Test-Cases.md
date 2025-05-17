# Legal Test Cases

| Scenario | Input | Expected Output |
|----------|-------|----------------|
| Late filing + participation | `late_motion(P), participated_before_default(P)` | `relief_barred(P)` |
| Late filing + no participation | `late_motion(P), not participated_before_default(P)` | `not relief_barred(P)` |
| No actual notice | `not actual_notice(P)` | `due_process_violation(P)` |
| Amendment without notice | `notice_of_amendment(P) = false` | `due_process_violation(P)` |