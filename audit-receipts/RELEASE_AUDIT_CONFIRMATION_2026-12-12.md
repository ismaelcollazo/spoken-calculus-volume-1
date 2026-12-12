# Release Audit — CONFIRMATION — Calculus Volume 1 (spoken edition) — 2026-12-12

## VERDICT: PASS

Zero confirmed defects. Independent confirmation audit ordered by the
owner on 2026-12-12 after RELEASE_REAUDIT_2026-12-12.md filed PASS the
same morning. Every leg re-ran fresh against the packaged edition
(`package/spoken-calculus-volume-1/`) and the book's canonical
audio/scripts; prior-audit evidence was re-derived, not merely
re-verified, wherever a fresh check was possible. Evidence:
`release_audit_confirmation_2026-12-12/` (legA_census_duplication.md,
legB_followalong_cure.md, legC_owed_packaging.md, legD_listening.md,
plus the Leg A duplication script/results and Leg D clips/transcripts).
This audit posts nothing; the owner's final go remains his.

## 1. Coverage census (PROD R-22) — PASS

Fresh parse of all three manifests: package FINAL_MANIFEST = 754 rows;
packaging_2026-12-12 FINAL_MANIFEST = 754 rows (row-for-row identical);
retrofit PAGE_AUDIO_MANIFEST = 758 rows (754 content + 4 closures).
Folio accounting from disk: 754 content folios + 4 closures (294, 436,
664, 761 — 0-byte, gate text on record) + 3 blank divider folios (6,
104, 676 — named in the assembled book text as blank-in-print,
running-head only) = print folios 1–761 exactly, no gaps, no extras —
front matter, chapters, back matter incl. answer key and index all
mapped. Content total 248,244.4 s (FINAL/ffprobe basis; the
PAGE_AUDIO basis reads 248,245.4 s, the ~1.0 s delta being solely its
0.1 s per-folio rounding). Manifest↔disk: 754/754 package files
present, 0 missing, 0 extra, 0 size mismatches, 0 SHA256 mismatches
(all 754 re-hashed fresh); retrofit source likewise 754/754. Unit
counts fresh-counted: preface 5, ch01 97, ch02 82, ch03 107, ch04 141,
ch05 102, ch06 125, back matter 11, answer key 82, index 2 = 754.

## 2. Cross-folio duplication census (PROD R-12 cl. 4) — PASS

Fresh re-run: corpus 755 scripts, print stream 244,380 words, 8,182
spans ≥20 words across 4,603 folio pairs (max span 498 w; ≥100 w: 141;
50–99 w: 709; 20–49 w: 7,332). The fresh span list is identical to the
prior audit's — a genuine reproduction on unchanged scripts. Largest
spans inspected in every category (body↔body 7,172; body↔answer-key
947; AK↔AK 63): all print-structural — Key Terms/Equations/Concepts
restating body definitions, print-reused figures re-described,
checkpoint answers carried in the print Answer Key. No duplicated
rendition of book content found; no defect charged. Carried caveat:
the uninspected 20–100-word tail carries residual risk; this leg
closes on the exact fresh reproduction + largest-span inspection in
every category + the listening leg (§5), not on the mechanical
print-anchor test alone.

## 3. Follow-along (PROD R-24) — PASS

Fresh re-run of extract_census.py produced a census byte-identical to
the book's stored census; totals match CENSUS.md exactly (45 sections,
195 learning objectives, 72 theorems, 327 examples, 268 checkpoints,
332+6 figures, 2,278 section exercises). Fresh census compare: Key
Terms / Key Equations / Key Concepts sequences, Review Exercise
statement numbers (27/25/25/28/25/26 = 156) and answer numbers all
returned exactly. Sole drift: the Ch 5 Key Concepts section *hash*
only (sequence unchanged) — the exception dispositioned in
CURE_RECORD_2026-12-11 §4 (folio 536's authored note rewrite inside
the census range); no count dropped, no deletion. Spot-verified with
quotes at folios 101, 182, 288, 431, 434, 435, 660, 661.

## 4. Cure persistence (PROD R-44) — PASS, 229/229, 0 regressions

Every folio named in CURE_RECORD_2026-12-09.md,
CURE_RECORD_2026-12-11.md, and CURE_RECORD_2026-12-11_FOLIO339.md
re-verified in its cured form:
- Dec 9 follow-along set (23 folios): 15 byte-identical to the Dec 9
  staged cured scripts; the other 8 (103, 186, 288, 293, 435, 536,
  656, 663) superseded by the Dec 11 cure — all 8 match their Dec 11
  cured hashes, Dec 9 print-order content re-verified.
- Dec 9 Answer Key + Index (85 scripts, folios 677–761): 85/85
  byte-identical to staging.
- Dec 11 production-language set (120 folios): 120/120 live scripts
  byte-identical to staged cured scripts. Census-gap folios verified
  by content: 342 carries the cured header with the pre-cure header
  absent; 669 "Rule 20" absent, plain-language edition note present;
  675 "Method Checklist/Rule 22" absent, "ABOUT THIS EDITION…" header
  present. Accessible text: "ABOUT THIS EDITION" ×8; zero
  "zero-error protocol" / "engine narration" / "CHAPTER_NOTES".
- Folio 339: installed file and package file both hash to
  f66f2a39c400e0dbb3dae51a2cfe0d03bc1a15836d52fb3c21dca58f4956272a,
  6,639,789 bytes, 829.896 s — exactly the cure record's hash, not
  the truncated pre-cure file.

## 5. Listening audit — PASS (with stated coverage)

Untouched premise verified fresh by hashing: of the Dec 11 hearing's
128-file hash set, 127/128 byte-identical today; the sole difference
is folio 339 (truncated hash → the cure record's installed hash).
Package 754/754 hash-exact vs FINAL_MANIFEST; Dec 11 cure chunk
scripts 1,493/1,493 hash-exact installed; Dec 9 Answer Key/Index
chunk scripts 398/398 hash-exact installed. Sign-dash sweep re-run
fresh book-wide: en-dash U+2013 = 349, minus U+2212 = 3,718,
hyphen-minus negatives = 1,466 — numerically identical to the Dec 11
re-audit; no sign-dash defect.
Fresh hearing: the ear of record (Mac MLX large-v3) is not on this VM
and Deepgram is blocked (health check HTTP 401 — the standing dead
credential), so the fresh hearing ran on the VM's local faster-whisper
medium.en over 25 short clips across 17 folios: 12 non-cure folios,
2 per chapter (20, 50, 130, 160, 210, 260, 380, 420, 460, 500, 580,
640) — every head clip heard its script opening verbatim in
substance; mandated folios 288, 291, 536, 660 heard in cured form
(536's note in its cured plain wording); folio 339 heard at 5 loci
with the previously truncated content present and in order. All PASS.
Coverage stated honestly: the fresh hearing is a stratified clip
confirmation sample on a local ear, not a second full-book hearing;
the full-book hearing of record remains the Dec 11 large-v3 hearing,
carried forward by the hash proof above.

## 6. Owed dispositions (step 5 of the brief) — each by name

- The 7 "(computed)"-answer groups — PASS (all 7). "(computed" occurs
  0 times in answer-key scripts (folios 677–758); label sequences
  extracted fresh match print's jumps exactly: §1.3 #147–153 absent
  (145→155, folio 684); §3.5 #205/207 absent (203→209, folio 709);
  Checkpoint 6.6 absent (6.5→6.7, folio 740); §6.2 #59/61 absent
  (57→63, folio 746); §4.2 #87/89 absent (…85, then §4.3 at 91,
  folio 717); §6.7 #343–347 absent (§6.7 ends at 335, folios
  755/756); §6.9 #429–433 absent (…427→Review 435, folio 756).
- Note on folio 291 — PASS. Carries the "KEY CONCEPTS: the printed
  chapter list (book pages 290-292) is the section-by-section
  restatement…" note, quoted verbatim in the Leg C evidence.
  Disclosed edition practice, not a defect.
- Note on folio 536 — PASS. Carries the post-Dec-11-cure wording
  ("…twenty-three bullets across the seven sections… matches them")
  followed by the plain-language edition note; no production
  vocabulary. Disclosed edition practice, not a defect.
- Note on folio 660 — PASS. Carries the "KEY CONCEPTS: the printed
  chapter list (book pages 659-661) is the section-by-section
  restatement…" note, quoted verbatim in the Leg C evidence.
  Disclosed edition practice, not a defect.
- Folio-288 index label — PASS. Book text reads "Print page 288 —
  CHAPTER 3 REVIEW APPARATUS"; verified fresh against print
  (pdftotext, PDF p. 296: "288 — 3 • Chapter Review / Key Terms /
  acceleration is the rate of change of the velocity…") — same
  apparatus, same order. The pre-cure mislabel occurs nowhere as an
  index label.

## 7. Packaging — PASS

Package manifest matches disk: FINAL_MANIFEST.csv independently
parsed = 754 rows, 248,244.408 s, 1,986,613,866 bytes (matches
build_summary.json and the brief's 754 folios / 248,244 s); 754 MP3s
on disk, 0 byte-size mismatches, full SHA256 re-hash 0 mismatches;
player carries 754 distinct pages, 0 network references. Folio-339
package file matches its cure-record hash (§4). Metadata: ffprobe
spot check (pages 1, 291, 339, 536, 660, 758) — encoder tag only on
every file. Full-package scan: on-record safety scan
(release_safety_scan_2026-12-12.txt) = 0 HARD hits; soft hits are
sanctioned reader-facing vocabulary, and the one email hit is the
README feedback line — the owed packaging step, now landed per
PACKAGING_RECORD.md. Independent spot scan for production terms
across all package text files and receipts = 0 hits.

## Defects

None. Zero confirmed defects across all legs; zero cure regressions.

Filed 2026-12-12 by the confirmation-audit crew
(job dispatch-crew-2026-12-12-t-release-reaudit-calculus-volume-1-confirmation).
This audit posts nothing; the owner's final go remains his.
