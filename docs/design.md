# Design

Status: an idea. Nothing is built, and everything here can change.

## The problem

Morpheus (Gregory Crane's analyzer, later maintained by Perseus) is among the most comprehensive tools for Greek
morphology, but it is hard to improve. Its knowledge is stems and ending tables in text files, compiled into a binary
format the program reads. Correcting something means working in that format and rebuilding. And an analysis says what
a form could be, not how often it is that, in which works, or in which period.

## The idea

Build on an open annotated corpus instead. Opera Graeca Adnotata (OGA) v0.2.0 has 1,999 texts and about 40 million
tokens, with lemma, morphology and syntax on every token in CoNLL-U. Load it into SQLite and let a small tool query it.

- Look up a form: its lemmas and analyses, ranked by how often each occurs.
- See provenance: which works and sentences a form occurs in.
- Ask new questions: every ending and what it maps to, by period, genre or work.
- Correct or extend the data without releasing a new tool, because the tool only reads a database file.

## Data model

Store one row per token: work, sentence, token, form, lemma, part of speech, features, syntactic head. Compute the
dictionary from that (form → lemma and analysis → count), so provenance and every breakdown come from one table.

The full database will be several GB. A release could ship only the grouped form table, which is much smaller.

## Corrections

Keep corrections in a version-controlled file and apply them when the database is built. Editing a built database
would lose them at the next rebuild, and a file gives each fix an author and a reason.

## Limits

- **OGA is machine annotated.** Frequency rankings measure the tagger as well as the Greek. One of its files tags
  Χρὴ as a feminine nominative noun. Corrections matter, and results should say what they rest on.
- **A corpus only knows attested forms.** Morpheus generates analyses from rules, so it can analyze forms found in no
  text. The two are complementary: Morpheus for what a form could be, OGA for what it is in real texts, how often and
  where. Lyceum's `morph.db`, from the Morpheus-derived analyses in Diogenes, is the natural first companion.
- **Periods need more data.** OGA's full release has a hand-annotated `work_chronology`, which is not in `workspace/conllu`.

## Relationship to Archeion

Klisis is a tool; [Archeion](https://github.com/lyceum-quest/archeion) is the archive, as with
[apo](https://github.com/lyceum-quest/apo). Archeion would run Klisis to build the database and publish it in its
releases, and the corrections could live there as data. Whether it replaces `morph.db` or sits beside it is open.

No OGA-to-SQL converter exists in Lyceum's projects yet, so the first step is one that writes the token table and the
grouped form table. OGA also ships ANNIS files, which may serve for ad-hoc queries; check them before building a query
language.

## Licensing

The code is UPL-1.0. OGA is CC BY-SA 4.0, so a database built from it is shared under the same license and cites OGA:
Giuseppe G. A. Celano, 2024, Opera Graeca Adnotata (v0.2.0), <https://doi.org/10.5281/zenodo.14206061>.
