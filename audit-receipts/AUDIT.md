# Audit Summary — Calculus Volume 1, Spoken Edition

**Verdict: PASS AT ZERO ERRORS.**

## What was checked

Every one of the 670 page recordings in this edition was listened to end to end by an independent checker that had not made them, and compared against the page's text.

- 670 page recordings checked, end to end.
- 651 recordings were flagged for a closer look by the automated first pass.
- 641 of those were confirmed clean on review — the flags were artifacts of the checking method, not defects in the recordings.
- 10 pages (15 passages) were confirmed defective: in those passages the narration degenerated into garbled, looping speech that did not match the page. Those passages were re-recorded from the unchanged page text, the 10 pages were re-joined, and every re-joined page was checked again end to end and confirmed clean.
- The 110 figure readings were checked the same way when they were made: each reading was verified against the function or data behind its graph, and each recording was checked against its reading before and after joining.

Three print pages (294, 436, 664) are blank in the printed book; they were verified blank and carry no recordings, by design.

## The files in this release

- Page recordings: 670 MP3 files, 246,180 seconds (68 hours 23 minutes) in all.
- Figure readings: 110 MP3 files, 3 hours 38 minutes in all.
- Every recording's SHA-256 hash and byte size are listed in `COLLECTION_SHA256.csv` in this folder — 780 entries. The recordings in this release are byte-identical to the recordings that passed the audit.
- `PAGE_AUDIO_MANIFEST.csv` in this folder lists every page recording, its part of the book, its duration, and its verified status.

## Text and player files (SHA-256)

- Whole-book text, `book/Calculus-Volume-1.txt`: `ffe02798cd53bc0642c6eda70131dc71cce648385b9ad7ecf856ba92032abc3c`
- HTML edition, `book/Calculus-Volume-1-Embedded.html`: `f17f986c724320ae1a393a0018fafe848645db010f34cdd93d277031df6d15d7`
- Offline player, `book/Play-a-Page-Range.html`: `ff2aee17837b498b1a26106494cdc8044be79a949959253a24814b6ebf4f1fa4`
- Listening player page, `docs/index.html`: `c908401a1fb280b087a977e79b3a34895f65bf275946ce774dcb04e2c73873ec`

The text edition was checked against the publisher's source: every section, theorem, worked example, checkpoint, table, and exercise is carried, and every even-numbered exercise answer computed for this edition was verified by an independent second computation. Source defects found in the book are disclosed in the text where they occur, never silently fixed.
