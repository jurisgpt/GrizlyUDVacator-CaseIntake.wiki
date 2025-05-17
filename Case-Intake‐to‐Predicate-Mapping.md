# Intake-to-Predicate Mapping

| Question | Legal Issue | Predicate |
|----------|------------|-----------|
| Did you receive papers personally? | Service method | `service_type(P) = personal` |
| Did you respond before default? | Participation | `participated_before_default(P)` |
| Was the motion filed >180 days later? | Statutory timing | `late_motion(P)` |
| Did you live at service address? | Validity of service | `resided_at_service_address(P)` |
| Did you get notice of amended judgment? | Constitutional notice | `notice_of_amendment(P)` |
| Did your lawyer say nothing could be done? | Misadvice defense | `relied_on_bad_advice(P)` |