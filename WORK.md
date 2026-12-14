<!-- this_file: WORK.md -->

## 2026-10-04 — Issue 102 documentation build repair

Removed the missing theme override directory. Rebuild now reaches API rendering and exposes the absent uicu.char.bidirectional_name documentation target; build remains incomplete.

Evidence: `/Users/adam/Developer/vcs3/.mkdocs-build-audit/issue-102/README.md`.

## 2026-10-04 — Issue 102 API build verification

The documentation build passes after unavailable API targets (bidirectional_name, format_date, format_datetime) were labelled explicitly in the API pages. Implemented API directives remain intact. Output: `/Users/adam/Developer/vcs3/.mkdocs-build-audit/issue-102/uicu/`; existing link/navigation warnings remain in `uicu.log`.
