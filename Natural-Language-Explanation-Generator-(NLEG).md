# 🗣️ Natural Language Explanation Generator (NLEG)

This component transforms symbolic ASP rule derivations into clear, legally intelligible explanations. Each `explanation(...)` predicate binds a rule outcome to a natural-language justification.

---

## 🧠 Explanation Rules

```prolog
explanation("The motion was filed more than 6 months after service, and is considered late.") :-
    late_motion(paula_black).

explanation("The party did not participate in the proceedings before default, so relief is not barred.") :-
    not relief_barred(paula_black).

explanation("The court found a due process violation, which supports setting aside the judgment.") :-
    due_process_violation(paula_black).

explanation("The judgment may be set aside due to the due process violation and lack of procedural bars.") :-
    set_aside_judgment_valid(paula_black).
```
## 🧠 Natural Language 
```
The motion was filed more than 6 months after service, and is considered late.  
The party did not participate in the proceedings before default, so relief is not barred.  
The court found a due process violation, which supports setting aside the judgment.  
Conclusion: The judgment may be set aside due to the due process violation and lack of procedural bars.

```