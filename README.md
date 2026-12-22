# racat

Unicode normalisation checker: racat finds text that looks identical on screen but differs underneath, in filenames, source code and data.

## A puzzle it solves

A user cannot log in although the username on their ticket matches the database character for character. It doesn't. One side stores `é` as a single code point, U+00E9, and the other as `e` followed by a combining acute, U+0301. Comparison by bytes says they are different people.

## Usage

```sh
racat scan src/ data/users.csv
```

```
data/users.csv:41  not NFC      "Jose\u0301"  -> "Jos\u00e9"
src/auth.js:12     mixed script "pаypal" contains CYRILLIC SMALL LETTER A
src/auth.js:30     bidi control U+202E inside a comment
docs/a.md:7        invisible    U+200B between "no" and "where"
```

## Forms in brief

NFC composes characters and is what most of the web expects. NFD splits them apart, and you meet it in filenames that passed through older Macs. NFKC and NFKD go further and fold compatibility variants, turning a full width `Ａ` into `A` and the ligature `ﬁ` into two letters. That folding loses information, so it suits matching keys and is wrong for stored prose.

## Fixing

```sh
racat fix --form NFC data/users.csv
```

Only the form is changed. Mixed script words, control characters and invisible spaces are reported and left alone, because the right repair depends on intent. Zero width joiners are legitimate inside emoji sequences and several writing systems, and they are not flagged there.

## Installing

Build with `dune build` under OCaml 5. The Unicode tables are compiled in; `racat --unicode` prints which version of the standard they come from.

## Filenames

`racat names ~/Projects` lists entries in a directory whose names collide after normalisation. Those trees cannot be checked out safely on a file system that normalises, and one file of each pair will appear to vanish.

## Flags

| Flag | Effect |
|---|---|
| `--confusables` | compare identifiers against a list you supply |
| `--script Latin,Greek` | allow these together in one word |
| `--only bidi` | run a single category |
| `--stdin-name x.py` | pick comment rules for piped input |

## Exit status

0 when clean, 1 when something was reported, 2 when a file is not valid UTF-8. The last case is listed with the byte offset of the first bad sequence.

## What it leaves alone

Case folding and locale rules, such as the Turkish dotted I, are a separate problem. Binary files are skipped. Normalisation also has to be applied at the boundary where input arrives; cleaning a database once does nothing for the rows that show up tomorrow.

## Trojan source

Bidirectional control characters can reorder how a line is displayed, so a reviewer sees a comment where the compiler sees live code. There is almost no honest reason to have U+202E in a program. If you keep right to left strings in source for localisation, write them as escapes, which review tools display faithfully, or move them to resource files and exclude that folder from the bidi category.

## In a commit hook

`git diff --cached --name-only | xargs racat scan` keeps new problems out while you clean the old ones at your own pace.
