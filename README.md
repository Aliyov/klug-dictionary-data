# Klug dictionary data

Bilingual dictionary databases used by **Klug**, an Android app for learning languages by reading books.
They are derived from English and German Wiktionary, with example sentences from other free sources, and published here under **CC BY-SA 4.0**, as the Wiktionary
license requires for derived data.

The databases are in this repository's [Releases](https://github.com/Aliyov/klug-dictionary-data/releases),
one release per language pair and version (tag `<source>-<target>-v<N>`). This repository holds only the
documentation and the license; the files are release assets.

| Release | File | Size | SHA-256 |
|---|---|---|---|
| [`de-en-v3`](https://github.com/Aliyov/klug-dictionary-data/releases/tag/de-en-v3) (current) | `dictionary-de-en-v3.sqlite` | 47,792,128 bytes | `df25778e352ca0bae6e545db84b79d44e92bbdb83d03a86d9c762d311f3cb7ca` |
| [`de-en-v2`](https://github.com/Aliyov/klug-dictionary-data/releases/tag/de-en-v2) | `dictionary-de-en-v2.sqlite` | 39,890,944 bytes | `92f8a9d07779f49addea1fabdce0af254a2a8de24e1feee95feb148dfea5c9b0` |
| [`de-en-v1`](https://github.com/Aliyov/klug-dictionary-data/releases/tag/de-en-v1) | `dictionary-de-en-v1.sqlite` | 39,043,072 bytes | `8bd37e0f491eb6db6fc0e1b004cb1c3e7b007d0d65ce52dae00e835a79d02789` |

Use the newest version. v3 has the same entries and meanings as v2 and adds pronunciations (IPA), synonyms, an
example sentence with its translation for many meanings, and the case and number of noun forms. Its schema is
version 2. For nouns with several genders the usual one mostly comes first (*das Tor* before *der Tor*), and 115
form entries that belonged to another gender of the noun are gone.

v2 fixes a gap in v1: nouns that Wiktionary describes as derived from another word
(agent nouns such as *Lehrer*, female equivalents such as *Lehrerin*, diminutives such as *Blümchen*, verbal
nouns such as *Verkehr*) were only inflected forms of that word in v1; in v2 they are entries of their own.

Each database comes with a manifest named like it (`dictionary-de-en-v3.json`): version, language pair,
schema version, size, SHA-256, counts, source provenance, license and attribution.

Check a download:

```bash
sha256sum dictionary-de-en-v3.sqlite
# df25778e352ca0bae6e545db84b79d44e92bbdb83d03a86d9c762d311f3cb7ca  dictionary-de-en-v3.sqlite
```

## License

The databases are licensed under the
[Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/)
(CC BY-SA 4.0); the full text is in [`LICENSE`](LICENSE). You may share and adapt them, also commercially,
if you credit the sources below, say if you made changes, and distribute your version under the same
license.

Wiktionary text is available under CC BY-SA 4.0 and, for older contributions, also under the GNU Free
Documentation License (GFDL). The word frequency ranks come from wordfreq, whose data is licensed
CC BY-SA 4.0 (its code is Apache-2.0). The example sentences of v3 that do not come from Wiktionary keep the
licenses of their sources, listed below.

## Credits

| Source | Used for | License |
|---|---|---|
| [Wiktionary](https://en.wiktionary.org) contributors | dictionary content: glosses, genders, plurals, principal parts, inflected forms; v3: pronunciations, synonyms, example sentences | CC BY-SA 4.0 and GFDL |
| [German Wiktionary](https://de.wiktionary.org) contributors | v3: pronunciations and synonyms | CC BY-SA 4.0 and GFDL |
| [Wiktextract](https://github.com/tatuylonen/wiktextract) (Tatu Ylonen and contributors) | extraction of Wiktionary into structured data | MIT (software); its output follows the Wiktionary license |
| [kaikki.org](https://kaikki.org) | distribution of the Wiktextract dumps used as input | CC BY-SA 4.0 and GFDL |
| [wordfreq](https://github.com/rspeer/wordfreq) (Robyn Speer) | word frequency ranks | code Apache-2.0, data CC BY-SA 4.0 |
| [Tatoeba](https://tatoeba.org) contributors ([authors](https://tatoeba.org/en/downloads)) | v3: example sentences with their translations | [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/) |
| [NewsPaLM de-en](https://arxiv.org/abs/2408.06537) (Finkelstein, Vilar, Freitag; Google) | v3: example sentences, filtered | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Mozilla Common Voice](https://github.com/common-voice/common-voice) text corpus | v3: example sentences, translated with GLM-5.3-Flash (Z.AI) | CC0 1.0 |
| Public-domain books ([Project Gutenberg](https://www.gutenberg.org)) | v3: example sentences, translated with GLM-5.3-Flash (Z.AI) | public domain |

wordfreq's German frequencies are built from these sources, credited as wordfreq asks:
SUBTLEX-DE (Brysbaert et al.; freely available data), Google Books Ngrams, OpenSubtitles 2018 (OPUS),
the Leeds Internet Corpus, Wikipedia and ParaCrawl.

Suggested attribution when you reuse a database:

> Klug dictionary data (German–English, version 3), https://github.com/Aliyov/klug-dictionary-data,
> derived from English and German Wiktionary (via Wiktextract and kaikki.org) and wordfreq, with example
> sentences from Tatoeba, NewsPaLM, Common Voice and public-domain books, CC BY-SA 4.0.

## How it was made (changes to the source)

Built by Klug's dictionary builder (Python 3.12, SQLite 3.54.1, wordfreq 3.1.1) from
Wiktextract dumps. The builder is part of the Klug app's source and is not published; this section and the
schema below describe everything it does to the data.

| | `de-en-v3` | `de-en-v2` | `de-en-v1` |
|---|---|---|---|
| Input | same dump, and German Wiktionary: `raw-wiktextract-data.jsonl.gz` from <https://kaikki.org/dewiktionary/raw-wiktextract-data.jsonl.gz> | same dump | `kaikki.org-dictionary-German.jsonl` from <https://kaikki.org/dictionary/German/kaikki.org-dictionary-German.jsonl> |
| Input `Last-Modified` | same; Fri, 18 Dec 2026 04:11:57 GMT | same | Fri, 30 Oct 2026 23:13:57 GMT |
| Input size / SHA-256 | same; 313,595,390 bytes / `509e57bd4a92ae2ff7723634bb38d988d3ca86f7d490495b9ffe241aed27a474` | same | 1,095,258,648 bytes / `4fb15662a125085e1eb6b533a210b45edcdffa7b8e72e07634f46e1485e4e715` |
| Builder | 1.2.0, schema version 2 | 1.1.0, schema version 1 | 1.0.0, schema version 1 |
| Result | 92,974 lemmas, 117,799 senses, 469,698 forms; 75,978 lemmas with IPA, 38,228 synonyms, 31,857 meanings with an example, 101,927 forms with case or number | 92,974 lemmas, 117,799 senses, 469,813 forms; 70,571 lemmas with a frequency rank | 89,377 lemmas, 113,911 senses, 464,967 forms; 69,245 lemmas with a frequency rank |
| Compared with the previous version | no entry or meaning added, removed or changed; 115 form rows removed (reports `…-key-diff-from-v1.md`, `…-from-v2.md`) | 3,597 entries added, none removed or changed (`dictionary-de-en-v2-key-diff.md`) | — |

What the builder changes compared with the source:

- **Selection.** Only single-word entries of the source language; multi-word lemmas (idioms, phrases),
  proverbs, affixes, symbols and characters are left out. Entries whose part of speech has no Klug tag are
  skipped. Multi-word inflected forms (*fängt an*, *hat gemacht*) and inflection-table residue are dropped.
  Rare and dialect variants (tagged *archaic*, *nonstandard* and similar) are left out of the verb principal
  parts; they stay in `forms` with their tags. Inflection tags for case, gender, person and declension class
  are not kept in `tags`; v3 has the case and number of a noun form in `grammar`, where it is certain.
- **Derived nouns (v2).** A noun sense that Wiktionary marks as derived from another word (agent noun,
  female or male equivalent, diminutive, verbal noun) is kept as a meaning of the noun itself, whose gloss then
  often only names the base word ("diminutive of Blume"). Gerunds (*das Arbeiten*) and nominalized adjectives
  (*die Deutsche*) stay inflected forms of their base word.
- **Restructuring.** Parts of speech are mapped to a fixed tag set; entries with the same lemma, part of
  speech and gender are merged; genders, plurals and verb principal parts are taken from head lines and
  inflection tables; for each sense only the most specific English gloss is kept (at most 100 per lemma,
  duplicates removed); sense labels such as *colloquial* are not kept.
- **Inflected forms of nouns with several genders (v3).** A form page that names a gender (*Alte m*, "inflection of
  Alter") gives its form only to that gender, or to one whose own table lists it. Abbreviations are left alone.
- **Pronunciations and synonyms (v3).** The first IPA of the English entry, else of the German one. Synonyms are tied
  to a meaning, exist as entries themselves, and are at most three per meaning; a language model (GLM-5.3-Flash)
  checked them, and those it rejected are left out.
- **Example sentences (v3).** At most one per meaning, with its translation: Wiktionary's own first, then Tatoeba,
  then NewsPaLM, Common Voice and public-domain books without a ranking. The German sentences are chosen, not written, by
  the builder's tools; the English of the Common Voice and book sentences is by GLM-5.3-Flash, that of
  NewsPaLM by Google's PaLM 2. GLM-5.3-Flash also
  rejected sentences that do not fit their meaning, and a few more were removed by hand.
- **Additions.** A frequency rank per lemma from wordfreq; for the 286 nouns with several genders the rows of one noun
  are ordered by how often German text uses each gender with an article (v3); 28 of them are ordered by hand, and 37
  without a use or with equal counts keep the alphabetical order of the genders; build provenance in the `meta` table.
- All strings are Unicode NFC.

## Schema (version 2)

SQLite 3, `PRAGMA user_version` = 2 (v1 and v2 of the data: schema 1, see below), `application_id` = `0x4B4C5547`. Simplified DDL (the file holds the exact
one: `SELECT sql FROM sqlite_master`):

```sql
lemmas(id INTEGER PRIMARY KEY, lemma TEXT NOT NULL, lemma_lc TEXT NOT NULL, pos TEXT NOT NULL,
       gender TEXT NOT NULL DEFAULT '', plural TEXT, principal_parts TEXT, frequency_rank INTEGER,
       ipa TEXT, UNIQUE (lemma, pos, gender))                           -- + INDEX lemmas_lemma_lc (lemma_lc)
senses(lemma_id INTEGER, idx INTEGER, gloss TEXT NOT NULL, example TEXT, example_translation TEXT,
       PRIMARY KEY (lemma_id, idx)) WITHOUT ROWID
synonyms(lemma_id INTEGER, idx INTEGER, position INTEGER, synonym TEXT NOT NULL,
         PRIMARY KEY (lemma_id, idx, position)) WITHOUT ROWID
forms(form_lc TEXT, form TEXT, lemma_id INTEGER, tags TEXT NOT NULL DEFAULT '', grammar TEXT,
      PRIMARY KEY (form_lc, form, lemma_id)) WITHOUT ROWID            -- includes the lemma itself
meta(key TEXT PRIMARY KEY, value TEXT NOT NULL) WITHOUT ROWID
key_remap(from_version INTEGER, old_lemma, old_pos, old_gender, new_lemma, new_pos, new_gender,
          PRIMARY KEY (from_version, old_lemma, old_pos, old_gender)) WITHOUT ROWID
```

Schema 1 has no `ipa`, `example`, `example_translation`, `grammar`, `synonyms` and `from_version`; its remap starts from
`meta.key_remap_from_version`.

- **`pos`**: `noun, propn, verb, adj, adv, pron, det, adp, conj, num, intj, part, abbr, contr`.
- **`gender`**: `m`, `f`, `n`, or `''` when the source gives none (plural-only nouns, many names).
- **`plural`**: nominative plural without article; alternatives separated by `|`; `NULL` when none.
- **`principal_parts`**: JSON object or `NULL`. German verbs: `present` (3rd person singular), `preterite`,
  `participle`, `auxiliary` (`haben`/`sein`), `class` (`strong`, `weak`, `irregular`); alternatives joined by `|`.
- **`ipa`**: one pronunciation as the source writes it (`/…/` or `[…]`), or `NULL`.
- **`senses`**: English glosses in source order; `example` and `example_translation` are both set or both `NULL`.
- **`synonyms`**: spellings, best first; look them up as lemmas of the same part of speech.
- **`grammar`**: what a noun form surely is, such as `dative plural`, `plural` or `plural|dative singular`; else `NULL`.
- **`forms`**: every single-word inflected form, the lemma included (`tags` contains `lemma`).
  `form_lc` is the lower-cased form; `tags` are Wiktionary's inflection tags, sorted and space-separated.
- **`frequency_rank`**: 1 = most frequent; per spelling (wordfreq lower-cases), `NULL` when unknown; the genders of
  one noun have neighbouring ranks, mostly the usual one first (v3).
- **`key_remap`**: maps changed (lemma, pos, gender) keys of an older version directly to this one;
  empty so far (no key ever changed).

Example lookup of an inflected word:

```sql
SELECT l.lemma, l.pos, l.gender, s.gloss
FROM forms f JOIN lemmas l ON l.id = f.lemma_id JOIN senses s ON s.lemma_id = l.id
WHERE f.form_lc = 'ging' ORDER BY l.frequency_rank, s.idx;
```

## Known limits

English Wiktionary's German coverage is good but not complete. About 1,070 nouns and proper nouns have no
gender, a few entries carry junk values from the source, and the frequency rank describes a spelling, not
a reading (*das Ich* ranks with *ich*). In blind tests about 1 example in 100 and 7 synonyms in 100 did not fit their
meaning. Corrections belong upstream in
[Wiktionary](https://en.wiktionary.org); they reach a later version of this data.
