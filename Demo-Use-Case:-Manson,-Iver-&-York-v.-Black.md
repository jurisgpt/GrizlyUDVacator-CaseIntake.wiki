# 🧪 Demo Use Case: Manson, Iver & York v. Black

## Facts
- Tenant (Black) was defaulted due to improper service
- Moved to vacate under CCP §473.5 after discovery of judgment
- Court denied relief; appellate court reversed due to due process violation

## What We Model
- `timing(filed_after_judgment, 61_days).`
- `no_personal_service.`
- `no_prior_notice.`

## Output
```asp
valid_motion(judgment_vacated).
explanation("Motion granted due to lack of notice and post-judgment discovery.")
