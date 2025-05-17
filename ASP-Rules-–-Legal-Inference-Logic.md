late_motion(P) :-
    served_on(P, SDate),
    motion_filed_on(P, set_aside4735, MDate),
    MDate > SDate + 180.

due_process_violation(P) :-
    not actual_notice(P),
    not participated_before_default(P).

relief_barred(P) :-
    late_motion(P),
    participated_before_default(P).

set_aside_judgment_valid(P) :-
    not relief_barred(P),
    due_process_violation(P).
