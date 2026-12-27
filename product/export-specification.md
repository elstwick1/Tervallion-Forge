# Export Specification

ZIP package contains deliverables, docs, metadata, and license. Individual PDF/PNG/SVG/WEBP/TXT/MD/JSON or HTML5/source exports only where actual output supports them.

Metadata: product/SKU, title/version, generated time, format, file paths/MIME/size/SHA-256, rights status, license version, non-secret provider/tool metadata, builder version.

Required docs: README, LICENSE, manifest, changelog, third-party notices. Games add launch instructions, browser support, controls, known limitations.

Validation: no path traversal/absolute paths/symlink abuse; no secrets, env files, logs, internal prompts, or private source; supported MIME/size; rights/license match; expected files present; repeatable build for immutable version.

Download uses private R2 and expiring signed URL/authenticated stream. Record download without unnecessary personal data.