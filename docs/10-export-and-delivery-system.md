# Export & Delivery System

## Formats
ZIP; PDF/PNG/SVG/WEBP/TXT/Markdown/JSON where applicable; HTML5 package with HTML/CSS/JS/assets/config/README; source-code package only under its license. Do not claim Canva-native or proprietary editable formats unless actually produced.

## Package structure
product-slug/version/README.md, LICENSE.md, manifest.json, product.json, CHANGELOG.md, THIRD_PARTY_NOTICES.md, preview/, assets/, source/ (when licensed), build/ (runnable output).

## Manifest
Product ID/SKU, title, version, generated time, format, paths, MIME, sizes, SHA-256, rights status, license version, non-secret provider/tool metadata, export builder version.

## Pipeline
Check project and rights; validate file type/size/path; assemble deterministic structure; add docs/license/notices; hash files; archive safety validation; store private R2 object; record export and expiry; generate authorized short-lived download; allow regeneration from immutable version.

## Safety
No ZIP traversal, absolute paths, symlink abuse, env files, secrets, logs, internal prompt context, or private source. Set size/time limits; async jobs for large exports; idempotent retries. Source files remain private unless user explicitly shares.