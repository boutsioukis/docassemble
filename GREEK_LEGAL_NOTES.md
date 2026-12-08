# Greek legal notes (greek-legal branch)

This repository is a fork of [jhpyle/docassemble](https://github.com/jhpyle/docassemble).
docassemble is written and maintained by Jonathan Pyle and its contributors.
The licence is unchanged: MIT, see `LICENSE.txt` (and the `LICENSE.txt` file in
each package). Nothing upstream was removed or renamed.

## What this branch adds

All changes are additions. No existing file was modified.

| File | Purpose |
| --- | --- |
| `docassemble_base/docassemble/base/data/sources/el-words.yml` | Partial Greek (`el`) translation of 81 common interview-screen phrases (Continue, Back, Yes, No, validation messages, download links). Keys are copied exactly from `base-words.yml`; anything not listed falls back to English. |
| `docassemble_demo/docassemble/demo/data/questions/greek-authorization.yml` | Synthetic Greek interview that assembles a simple private authorisation (Εξουσιοδότηση) as DOCX. |
| `docassemble_demo/docassemble/demo/data/questions/greek-engagement-letter.yml` | Synthetic Greek interview that assembles a simple lawyer-client engagement and fee agreement (Συμφωνητικό ανάθεσης εντολής) as DOCX. |
| `GREEK_LEGAL_NOTES.md` | This file. |

**The two document templates are synthetic examples. They are not legal advice
and must be reviewed by a lawyer before any real use.**

## How to use

1. Enable the Greek phrases by adding the file to the `words` directive of the
   docassemble configuration (keep `us-words.yml` if you already use it):

   ```yaml
   words:
     - docassemble.base:data/sources/us-words.yml
     - docassemble.base:data/sources/el-words.yml
   ```

2. Open an example interview:
   - `/interview?i=docassemble.demo:data/questions/greek-authorization.yml`
   - `/interview?i=docassemble.demo:data/questions/greek-engagement-letter.yml`

Each interview calls `set_language('el')` in an `initial` block, so the Greek
phrases from `el-words.yml` are used for the screen.

## Greek dates and numbers

- Dates: `format_date()` formats through Babel with the current language as the
  locale. The examples call `format_date(date, format='d MMMM y')`, which with
  language `el` is expected to give e.g. `8 Δεκεμβρίου 2026`. A per-language
  default can also be set with `date format` under `metadata`.
- Money: docassemble's `currency()` follows the server's OS locale, so the
  engagement example formats the fee with plain string operations instead
  (`1500` becomes `1.500,00 €`). This needs no locale on the server.

## Limits and what was not tested

Nothing in this branch was run: no install, no build, no server, no tests.
Checks done by reading only, plus small standalone scripts outside the repo:

- every key in `el-words.yml` exists in `base-words.yml`;
- the top-level keys of both interviews are in docassemble's list of allowed
  block keys (from `parse.py`);
- the fee formatting expression gives the expected output for a few values.

Not verified:

- that the interviews load and run in a live docassemble server;
- that the DOCX files render correctly (Greek text, headings, lists);
- the exact Greek date output from Babel;
- PDF output. The examples offer DOCX only, because PDF from Markdown goes
  through LaTeX and Greek font support there was not checked;
- the quality of the Greek translations by a native legal reviewer.
