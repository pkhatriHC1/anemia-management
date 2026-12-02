# Project memory

## Product intent & audience

- B2B/enterprise-facing platform; subject to IT security questionnaires and vendor assessments.
- The app is currently in a state where it may be shown to security reviewers.

## Brand personality & voice

- Communication tone favors accurate, low-risk, scoped statements (avoid overclaiming "no AI ever"; scope to current production).

## Visual design & UX direction

- Framework: vite-react (no further UI specifics inferred yet).

## Decisions, constraints & rationale

- No AI/ML is used in any production functionality today.
- No customer or personal data is processed by, transmitted to, or used to train any AI system.
- An optional AI assistant feature exists as a stub/shell only; not live in production.
- Planned AI assistant scope: user-initiated information lookup only; no automated decisions affecting individuals; data limited to explicit user submissions; not used for model training.
- Any future AI introduction will require a standard security/privacy assessment and a provider data-processing agreement.

## Open questions & assumptions

- AI assistant provider and DPA status are not yet determined.
- It is assumed the assistant will remain optional and non-decision-making; this may change.
- No additional AI use cases are currently planned beyond the assistant stub.