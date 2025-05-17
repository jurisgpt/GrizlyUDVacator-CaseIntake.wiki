# ⚖️ Legal Logic and Predicate System

This system encodes legal reasoning in unlawful detainer (eviction) cases using typed predicate logic and executable Answer Set Programming (ASP). It formalizes judicial reasoning found in appellate opinions, including statutory timelines, equitable exceptions, and due process doctrine.

---

## 📚 Predicate Vocabulary

```prolog
vocabulary VacateDefaultJudgementAnalysis {
  type Party ::= {PaulaBlack, PamelaBlack, Plaintiff}
  type Judgment ::= {Original, Amended}
  type ServiceStatus ::= {Proper, Improper, None}
  type MotionBasis ::= {ExcusableNeglect, MistakenIdentity, NoNotice}
  type ReliefOutcome ::= {Granted, Denied}
  type LegalGround ::= {CCP473b, DueProcess}
  type Precedent ::= {Quiroz, Vera, Trackman, Anastos}

  partyInvolved: Party -> Bool
  serviceTo: Party -> ServiceStatus
  judgmentAgainst: Party * Judgment -> Bool
  motionFiledBy: Party -> Bool
  basisClaimed: Party * MotionBasis -> Bool
  courtCites: Precedent -> Bool
  courtReasoning: LegalGround -> Bool
  reliefOutcome: Party -> ReliefOutcome
}
