# AI Orchestration & BYOK

AI assists production but is not required for export, catalog, licensing, or delivery.

## Tasks
Brief refinement; structured outlines and asset checklists; product copy/metadata/README; prompt-pack organization; game content; consistency review; optional image generation as separate capability.

## Provider-neutral interface
TextProvider generates validated task text. StructuredProvider returns schema-constrained JSON validated server-side. ImageProvider is optional and separate. Usage records provider, model, operation, units, cost estimate/actual if available, billing owner, project, and timestamp.

## Modes
Manual mode (no API bill); BYOK (credential stored securely server-side); managed (Tervallion pays capped quota only after approval); disabled by default without configuration.

## Controls
Disclose cost; per-user/project/provider quotas; ceilings and kill switch; uploaded content is untrusted; never expose keys in frontend/export/logs; minimize retention; disclose provider data transfers; review output for accuracy, rights, and quality. AI alone does not guarantee copyrightability or exclusive rights.

## Acceptance
Provider can be swapped; manual mode works; invalid structured output rejected/retried within limits; cost cap checked before call; user sees provider/mode and data notice.