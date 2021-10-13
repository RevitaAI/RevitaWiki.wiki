# FEATURE HIERARCHY for RUSSIAN: feedback for story exercises

- Legend and dimensions of feedback on FIN page:
  - https://github.com/RevitaAI/RevitaWiki/wiki/Deep-Feedback---FIN
  - https://version.helsinki.fi/puls/revita/-/wikis/Three-way-feedback/Deep-Feedback:-FIN
- 🟊🟊🟊 ⇒ DIRECT feedback: for this feature, always give SPECIFIC feedback, 
  - never give "vague" feedback, e.g. `Use a different number` (since there are only two numbers in this language)


## Noun

- Level 1:

  | feature | analyzer   | wrapper        | 1-token  |
  | ------- | ---------- | -------------- | -------- |
  | NUMBER  |            | 🟊🟊🟊 BINARY     |          |
  |         | NUMBER=sg  | Singular       | кот      |
  |         | NUMBER=pl  | Plural         | коты     |
  | CASE    |            |                |          |
  |         | CASE=Nom   | Nominative     | кот      |
  |         | CASE=Gen   | Genitive       | кота     |
  |         | CASE=Dat   | Dative         | коту     |
  |         | CASE=Acc   | Accusative     | кота     |
  |         | CASE=Ins   | Instrumental   | котом    |
  |         | CASE=Loc   | Locative       | коте     |

## Adjective

- Level 1: Notes:
  - **BUG: "Superlative" is broken in RUSSIAN, returns "Positive" with а different lemma...**
  - **NOTE** value "Comparative" is **NOT INFLECTED** (its features stop at level 1, no level 2)
  - **not used:** Advanced names: SHORT=predicative, FULL=descriptive [ похож! похожий? ]

  | feature           | analyzer         | wrapper              | 1-token                 |
  | ----------------- | ---------------- | -------------------- | ----------------------- |
  | DEGREE            |                  | "Kind of adjective"  |                         |
  |                   | COMPAR=Positive  | positive             | добрый, зеленый         |
  |                   | COMPAR=comp      | comparative          | добрее, зеленее         |
  | **BROKEN IN RUS** | COMPAR=sup       | superlative          | добрейший, зеленейший   |
  | SHORT             |                  | 🟊🟊🟊 BINARY           |                         |
  |                   | SHORT=short      | short                | похож                   |
  |                   | SHORT=full       | full                 | похожий                 |

- Level 2:

  | feature | analyzer    | wrapper      | 1-token        |
  | ------- | ----------- | ------------ | -------------- |
  | GENDER  |             |              |                |
  |         | GENDER=M    | masculine    | добрый, добр   |
  |         | GENDER=F    | feminine     | добрая, добра  |
  |         | GENDER=N    | neuter       | доброе, добро  |


- Level 3:

  | feature | analyzer    | wrapper      | 1-token        |
  | ------- | ----------- | ------------ | -------------- |
  | Number  |             | 🟊🟊🟊 BINARY   |                |
  |         | NUMBER=sg   | singular     | добрый, добр   |
  |         | NUMBER=pl   | plural       | добрые, добры  |
  | CASE    |             |              |                |
  |         | CASE=Nom    | nominative   | добрый         |
  |         | CASE=Gen    | genitive     | доброго        |
  |         | CASE=Dat    | dative       | доброму        |
  |         | CASE=Acc    | accusative   | доброго        |
  |         | CASE=Ins    | instrumental | добрым         |
  |         | CASE=Loc    | locative     | добром         |


## Verb

- Level 1: artificial "magic" feature = `VERB_FORM` : 
  - if answer wrong on `VERB_FORM`, feedback stops at level 1:
    - feedback (specific) = "you used X, please use Y"
    - (skip Retry-1 of Second dimension, go straight to specific feedback)

  | feature    | analyzer              | Wrapper+Feedback  | Chunker     | 1-token | multi   |
  | ---------- | --------------------- | ----------------- | ----------- | ------- | ------- |
  | VERB_FORM  |                       | 🟊🟊🟊 "Verb Form"   |             |         |         |
  |            | INF=Infinit           | Infinitive        |             | пить    |         |
  |            | MOOD=Ind              | Indicative        |             | пьет    |         |
  |            | MOOD=Imprt            | Imperative        |             | пей     |         |
  |            | (ANALYTIC ONLY)       |                   | Conditional |         | пил бы  |
  |            | VERB_FORM=Participle  | Participle        |             | пивший  |         |
  |            | VERB_FORM=Transgres   | Transgressive     |             | пивши   |         |

  - if `VERB_FORM=Infinitive`
    - **STOP** return level-1 feedback ('Use infinitive form')
    - example: [ побежать! побежал? ]

  - if `VERB_FORM=Indicative`
    - Level 2:
    - *In future*: VOICE: **BINARY:** reflexive/passive : строить ⇒  строил / строился
    - NOTE: morphological forms are only past/non-past, but Crosslator analyzer returns three values for TENSE feature: past, present, future

    | feature | analyzer                   | wrapper | chunker | 1-token              | multi-token  |
    | ------- | -------------------------- | ------- | ------- | -------------------- | ------------ |
    | TENSE   |                            |         |         |                      |              |
    |         | TENSE=Fut  (ASPECT=Perf)   | Future  |         | сделаю               |              |
    |         |                            |         | Future  |                      | буду делать  |
    |         | TENSE=Prеs (ASPECT=Imperf) | Present |         | делаю, беру          |              |
    |         | TENSE=Past                 | Past    |         | сделал, делал, брал  |              |


    - Level 3: **only if** `TENSE=Past & NUMBER=singular`

    | feature | analyzer   | wrapper                     | 1-token          |
    | ------- | ---------- | --------------------------- | ---------------- |
    | NUMBER  |            | 🟊🟊🟊 BINARY                  |                  |
    |         | NUMBER=Sg  | singular                    | брал             |
    |         | NUMBER=Pl  | plural                      | брали            |
    | ------- | ---------- | --------------------------- | ---------------- |
    | GENDER  |            |                             |                  |
    |         | GENDER=M   | masculine                   | брал             |
    |         | GENDER=F   | feminine                    | брала            |
    |         | GENDER=N   | neuter                      | брало            |


    - Level 3: **only if** `TENSE=Past & NUMBER=plural`

    | feature | analyzer   | wrapper                     | 1-token          |
    | ------- | ---------- | --------------------------- | ---------------- |
    | NUMBER  |            | 🟊🟊🟊 BINARY                  |                  |
    |         | NUMBER=Sg  | singular                    | брал             |
    |         | NUMBER=Pl  | plural                      | брали            |


    - Level 3: **only if** `TENSE = {Present | Future}`

    | feature | analyzer   | wrapper                | 1-token          |
    | ------- | ---------- | ---------------------- | ---------------- |
    | NUMBER  |            | 🟊🟊🟊 BINARY             |                  |
    |         | NUMBER=Sg  | singular               | беру             |
    |         | NUMBER=Pl  | plural                 | берем            |
    | PERSON  |            |                        |                  |
    |         | PERSON=1   | 1st person             | беру, берем      |
    |         | PERSON=2   | 2nd person             | берешь, берете   |
    |         | PERSON=3   | 3rd person             | берет, берут     |

  - if `VERB_FORM=Imperative`
    - Level 2:

    | feature | analyzer            | wrapper      | 1-token        |
    | ------- | ------------------- | ------------ | -------------- |
    | NUMBER  |                     | 🟊🟊🟊 BINARY   |                |
    |         | NUMBER=Sg           | Singular     | бери           |
    |         | NUMBER=Pl           | Plural       | берите         |
    | PERSON  | PERSON=2  **ONLY**  | PERSON:2     | бери, берите   |


  - if `VERB_FORM=Participle`
    - **Easy exercise**: `PARTICIPLE_BASE` was given to user, so we know it's a participle, behaves like ADJECTIVE - except no DEGREE/COMPAR feature
      - Level 2:

        | feature | analyzer    | wrapper        | 1-token   |
        | ------- | ----------- | -------------- | --------- |
        | GENDER  |             |                |           |
        |         | GENDER=M    | Masculine      | берущий   |
        |         | GENDER=F    | Feminine       | берущая   |
        |         | GENDER=N    | Neuter         | берущее   |

      - Level 3:

        | feature | analyzer    | wrapper        | 1-token   |
        | ------- | ----------- | -------------- | --------- |
        | NUMBER  |             | 🟊🟊🟊 BINARY     |           |
        |         | NUMBER=Sg   | Singular       | берущий   |
        |         | NUMBER=Pl   | Plural         | берущие   |
        | CASE    |             |                |           |
        |         | CASE=Nom    | Nominative     | берущий   |
        |         | CASE=Gen    | Genitive       | берущего  |
        |         | CASE=Dat    | Dative         | берущему  |
        |         | CASE=Acc    | Accusative     | берущего  |
        |         | CASE=Ins    | Instrumental   | берущим   |
        |         | CASE=Loc    | Locative       | берущем   |

    - **Hard exercise**: VERB_BASE was given, behaves **first** like a verb, then like ADJECTIVE - except for DEGREE:COMPAR feature
      - Level 2:

        | feature | analyzer     | wrapper       | 1-token               |
        | ------- | ------------ | ------------- | --------------------- |
        | VOICE   |              | 🟊🟊🟊 BINARY    |                       |
        |         | VOICE=Act    | active        | любящий, потерявший   |
        |         | VOICE=Pass   | passive       | любимый, потерянный   |
        | TENSE   |              | 🟊🟊🟊 BINARY    |                       |
        |         | TENSE=Pres   | present       | берущий, теряющий     |
        |         | TENSE=Past   | past          | бравший, терявший     |

      - Level 3: **NOTE: this Level is identical to Easy Participle Level 2**

        | feature | analyzer    | wrapper       | 1-token    |
        | ------- | ----------- | ------------- | ---------- |
        | GENDER  |             |               |            |
        |         | GENDER=M    | masculine     | берущий    |
        |         | GENDER=F    | feminine      | берущая    |
        |         | GENDER=N    | neuter        | берущее    |

      - Level 4: **NOTE: this Level is identical to Easy Participle Level 3**

        | feature | analyzer    | wrapper       | 1-token    |
        | ------- | ----------- | ------------- | ---------- |
        | NUMBER  |             | 🟊🟊🟊 BINARY    |            |
        |         | NUMBER=Sg   | singular      | берущий    |
        |         | NUMBER=Pl   | plural        | берущие    |
        | CASE    |             |               |            |
        |         | CASE=Nom    | nominative    | берущий    |
        |         | CASE=Gen    | genitive      | берущего   |
        |         | CASE=Dat    | dative        | берущему   |
        |         | CASE=Acc    | accusative    | берущего   |
        |         | CASE=Ins    | instrumental  | берущим    |
        |         | CASE=Loc    | locative      | берущем    |
  - if `VERB_FORM = Transgressive`
    - Level 2:
    - *In Future: practice VOICE: (harder)* **BINARY:** active / passive
      - example: M-C [ теряя! теряясь? ]

      | feature | analyzer     | wrapper      | 1-token          |
      | ------- | ------------ | ------------ | ---------------- |
      | TENSE   |              | 🟊🟊🟊 BINARY   |                  |
      |         | TENSE=Pres   | present      | теряя            |
      |         | TENSE=Past   | past         | теряв, терявши   |



## PRONOUN

- Level 1:
  - if `PRON_TYPE=pron_adj`

  | feature | analyzer   | wrapper       | 1-token                            |
  | ------- | ---------- | ------------- | ---------------------------------- |
  | GENDER  |            |               |                                    |
  |         | GENDER=M   | Masculine     | свой, который, такой               |
  |         | GENDER=F   | Feminine      | своя, которая, такая               |
  |         | GENDER=N   | Neuter        | свое, которое, такое               |

  - Level 2

  | feature | analyzer   | wrapper       | 1-token                            |
  | ------- | ---------- | ------------- | ---------------------------------- |
  | CASE    |            |               |                                    |
  |         | CASE=Nom   | Nominative    | свой, который, такой               |
  |         | CASE=Gen   | Genitive      | своего, которого, такого           |
  |         | CASE=Dat   | Dative        | своему, которому, такому           |
  |         | CASE=Acc   | Accusative    | свой / своего, который / которого |
  |         | CASE=Ins   | Instrumental  | своим, которым, таким              |
  |         | CASE=Loc   | Locative      | своем, котором, таком              |
  | NUMBER  |            | 🟊🟊🟊 BINARY    |                                    |
  |         | NUMBER=sg  | Singular      | свой, который, такой               |
  |         | NUMBER=pl  | Plural        | свои, которые, такие               |

  - if `Pron_Type=Pron_Noun`
    - comment: **inflects only for CASE**

  | feature | analyzer   | wrapper        | 1-token  |
  | ------- | ---------- | -------------- | -------- |
  | CASE    |            |                |          |
  |         | CASE=Nom   | Nominative     | кот      |
  |         | CASE=Gen   | Genitive       | кота     |
  |         | CASE=Dat   | Dative         | коту     |
  |         | CASE=Acc   | Accusative     | кота     |
  |         | CASE=Ins   | Instrumental   | котом    |
  |         | CASE=Loc   | Locative       | коте     |



## NUMERAL

- Level 1:
  - if `NUM_CLASS=Cardinal`

  | feature       | analyzer   | wrapper       | 1-token                                       |
  | -------       | ---------- | ------------- | ----------------------------------            |
  | GENDER        |            |               |                                               |
  |               | GENDER=0   | ANY           | три, сто, ...                                 |
  |               | GENDER=М   | Masculine     | !!! **один**, два                             |
  |               | GENDER=F   | Feminine      | !!! две                                       |
  |               | GENDER=N   | Neuter        | !!! **одно**, два                             |
  | CASE          |            |               |                                               |
  |               | CASE=Nom   | Nominative    | три, шесть, одиннадцать, сто, шестьсот        |
  |               | CASE=Gen   | Genitive      | трех, шести, одиннадцати, ста, шестиста       |
  |               | CASE=Dat   | Dative        | трем, шести, одиннадцати, ста, шестистам      |
  |               | CASE=Acc   | Accusative    | три/трех, шесть, одиннадцать, сто, шестьсот   |
  |               | CASE=Ins   | Instrumental  | тремя, шестью, одиннадцатью, ста, шестьюстами |
  |               | CASE=Loc   | Locative      | трех, шести, одиннадцати, ста, шестистах      |
  | **NO NUMBER** |            |               |                                               |

  - if `NUM_CLASS=Ordinal`

  | feature | analyzer   | wrapper       | 1-token                                      |
  | ------- | ---------- | ------------- | ----------------------------------           |
  | GENDER  |            |               |                                              |
  |         | GENDER=M   | Masculine     | шестой, одиннадцатый, сотый, шестисотый      |
  |         | GENDER=F   | Feminine      | шестая, одиннадцатая, сотая, шестисотая      |
  |         | GENDER=N   | Neuter        | шестое, одиннадцатое, сотое, шестисотое      |

  - Level 2

  | feature | analyzer   | wrapper       | 1-token                                      |
  | ------- | ---------- | ------------- | ----------------------------------           |
  | CASE    |            |               |                                              |
  |         | CASE=Nom   | Nominative    | шестая, одиннадцатая, сотая, шестьсотая      |
  |         | CASE=Gen   | Genitive      | шестой, одиннадцатой, сотой, шестисотой      |
  |         | CASE=Dat   | Dative        | шестой, одиннадцатой, сотой, шестисотой      |
  |         | CASE=Acc   | Accusative    | шестую, одиннадцатую, сотую, шестьсотую      |
  |         | CASE=Ins   | Instrumental  | шестой, одиннадцатой, сотой, шестисотой      |
  |         | CASE=Loc   | Locative      | шестой, одиннадцатой, сотой, шестисотой      |
  | NUMBER  |            | 🟊🟊🟊 BINARY    |                                              |
  |         | NUMBER=sg  | Singular      | седьмую, одиннадцатую, сотую, шестьсотую     |
  |         | NUMBER=pl  | Plural        | седьмыми, одиннадцатыми, сотыми, шестисотыми |

  - if `NUM_CLASS=Collective`

  | feature       | analyzer   | wrapper       | 1-token                            |
  | -------       | ---------- | ------------- | ---------------------------------- |
  | GENDER        |            |               |                                    |
  |               | GENDER=0   | ANY           | двое / шестеро                     |
  |               | GENDER=M   | Masculine     | !!! оба                            |
  |               | GENDER=N   | Neuter        | !!! оба                            |
  |               | GENDER=F   | Feminine      | !!! обе                            |
  | CASE          |            |               |                                    |
  |               | CASE=Nom   | Nominative    | обе, двое / шестеро                |
  |               | CASE=Gen   | Genitive      | обеих, двоих / шестерых            |
  |               | CASE=Dat   | Dative        | обеим, двоим / шестерым            |
  |               | CASE=Acc   | Accusative    | обеих, двоих / шестерых            |
  |               | CASE=Ins   | Instrumental  | обеими, двоими / шестерыми         |
  |               | CASE=Loc   | Locative      | обеих, двоих / шестерых            |
  | **NO NUMBER** |            |               |                                    |


### Numerals: Problems/Errors + Notes + TODOs

- **From analyzer**:
  - FULL SET of lemmas: `много, немного, мало, немало, сколько, несколько, столько`
  - ??? Analyzer says: `NUM_CLASS = Cardinal`
    - really these are **QUANTIFIERS** indefinite ⇒ new class: INDEFINITE_CARDINAL 
    - **WE want chunks** (so government will work with NPs that are included )
    - "Неопределённо-количественное числительное" (https://ru.wikipedia.org/wiki/имя_числительное)
      - gender = 0


## Possible EXERCISES with numerals

- Challenge: the difficult skill for student: convert digits ⇒ words
  - even if can't write the words: must be able to READ out loud — in the correct case !
  - **💡💡💡** new type of exercise: DIGITS⇒WORDS
    - find WRITTEN numbers in text — one, two (probably very rarely 3) tokens
    - convert words to DIGITS: use package djbaldey https://pypi.org/project/russian-numerals/
    - offer user a CLOZE with digits as hint, he must fill in words (1,2, ...)
    - check answer and give feedback as for normal word-based cloze !

- ? use TTS: listening exercises (how?)

- Analytic: need chunk rules: time: `без двадцати пяти минут`, 
  - nominative (subject) + short number
    - два [КОТ] сидели на дворе

- NB: single-token numbers ALWAYS written in words (almost never in digits)
  - simple CLOZE exercise: given numeral's lemma ⇒ **inflect** numeral into correct form
  - **💡💡💡** complex CLOZE exercise: given numeral + LEMMA of governee (Adj+) Noun
    - ⇒ **inflect** governee (Adj+) Noun into correct form !
  - (we don't use gubernator for numerals: implement using chunker)

    | REGEX       | Number+Case         | example          | comments                            |
    | ----------- | ------------------- | ---------------- | ----------------------------------- |
    | .*1[0-9]    | Plural+Genitive     | 10 коз, котов    | десять, одиннадцать ... - ALL TEENS |
    | 1           | Singular+Nominative | 1 коза, кот      | !!! один/одна/одно                  |
    | .*[^1]1     | Singular+Nominative | 21 коза, кот     | одна, ...  - exclude teens          |
    | .*[^1][234] | Singular+Genitive   | 2 козы, кота     | 22,33,44 ... козы                   |
    | .*[05-9]    | Plu+Genitive        | сто коз, котов   | all others: 20,25,26 ... коз        |

  - with government: need a chunk to have government — with a governor outside the NumeralPhrase
    - government ⇒ *OBLIQUE case* (no nominative) ⇒ difference only in:
      - * ОДИН X ⇒ singular + GOV_CASE
      - * not-ОДИН X ⇒ plural + GOV_CASE
        - горжусь ⇒ [ ДВУМЯ / ДЕСЯТЬЮ козами ]
        - горжусь ⇒ [ ОДНОЙ козой ]

- **CHUNK RULES**: NOMINATIVE must take into account **FINAL DIGITS** controls ⇒ number+case of NP HEAD
  - must work with *DIGITS AND with numerals WRITTEN in WORDS* for nominative case
  - cannot use simple rule: NOT "ends in [1234]" must handle TEENS separately:

FIXED:
- Wrapper: remove idiotic **NOUN** readings:
  - `ШЕСТАЯ;noun;gender=f,number=sg,case=r,animate=inan|`
  - 2,3,4,5,6,8,9,10,100, but not 7,11,...
```
[Russian-analyser]> одни
{'analyses': {'Russian': [[{'base': 'один',
                            'pos': 'Numeral',
                            'NUM_CLASS': 'Ordinal',
                            'GENDER': 'ANY',
                            'NUMBER': 'Plural',
                            'CASE': 'Nominative',
                            'zcode': '1*в'}],
                          [{'base': 'один',
                            'pos': 'Numeral',
                            'NUM_CLASS': 'Ordinal',
                            'GENDER': 'ANY',
                            'NUMBER': 'Plural',
                            'CASE': 'Accusative',
                            'zcode': '1*в'}],
                          [{'base': 'один',
                            'pos': 'Pronoun',
                            'PRON_CLASS': 'Indefinite',
                            'GENDER': 'ANY',
                            'NUMBER': 'Plural',
                            'CASE': 'Nominative',
                            'zcode': '1*в'}],
                          [{'base': 'один',
                            'pos': 'Pronoun',
                            'PRON_CLASS': 'Indefinite',
                            'GENDER': 'ANY',
                            'NUMBER': 'Plural',
                            'CASE': 'Accusative',
                            'zcode': '1*в'}]]},
}

[Russian-analyser]> двое
{'analyses': {'Russian': [[{'base': 'двое',
                            'pos': 'Numeral',
                            'NUM_CLASS': 'Collective',
                            'GENDER': 'ANY',
                            'CASE': 'Nominative'}],
                          [{'base': 'двое',
                            'pos': 'Numeral',
                            'NUM_CLASS': 'Collective',
                            'GENDER': 'ANY',
                            'CASE': 'Accusative'}]]},
}

```


## TODO

1. Chunk for:

   - **future tense** (буду делать, ...)
   - **conditional mood** (сделала бы, ...)

2. split GENDER off into its own level from other features (NUMBER + CASE):
   - Adjective
   - Verb: `VERB_FORM = Indicative` + `TENSE=Past`
   - Verb: `VERB_FORM=Participle` : easy + hard
   - Numeral: `NUM_CLASS=Ordinal`
