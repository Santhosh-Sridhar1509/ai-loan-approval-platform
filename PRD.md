# Product Requirements Document (PRD)

## Objective
Reduce loan approval turnaround time by 30–40% without increasing credit risk.

## In Scope
- Personal loans
- Rule-based eligibility engine
- AI risk score as recommendation
- Manual override support

## Out of Scope
- Fully automated approvals
- Black-box ML models
- Real-time bureau integrations

## Functional Requirements
1. Eligibility rules must be configurable
2. AI score must provide explainable factors
3. Credit officers can override recommendations
4. All decisions must be auditable

## Non-Functional Requirements
- Explainability
- Reliability
- Regulatory compliance
- Secure data handling

## Dependencies
- Core banking system (Temenos T24)
- Credit bureau data
- Risk policy approval
