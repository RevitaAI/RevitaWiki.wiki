_WORK IN PROGRESS_

# FEATURE HIERARCHY for ITALIAN: for exercise feedback


## Noun
- Level 1:

  | feature    | feedback     | wrapper          | 1-token |
  | ---------- | ------------ | ---------------- | ------- |
  | **NUMBER** | 🟊🟊🟊 (BINARY) |                  |         |
  |            | singular     | NUMBER:Singular  | casa    |
  |            | plural       | NUMBER:Plural    | case    |
  | ---------- | ------------ | ---------------- | ------- |
  | **GENDER** | 🟊🟊🟊 (BINARY) |                  |         |
  |            | masculine    | GENDER:Masculine | gatto   |
  |            | feminine     | GENDER:Feminine  | gatta   |


## Determiner

- Level 1 (no feedback on definiteness since hint given already as definite/indefinite base. Could we give as hint "use a determiner"?):

  | feature    | feedback     | wrapper          | 1-token |
  | ---------- | ------------ | ---------------- | ------- |
  | **NUMBER** | 🟊🟊🟊 (BINARY) |                  |         |
  |            | singular     | NUMBER:Singular  | il      |
  |            | plural       | NUMBER:Plural    | i       |
  | **GENDER** | 🟊🟊🟊 (BINARY) |                  |         |
  |            | masculine    | GENDER:Masculine | il      |
  |            | feminine     | GENDER:Feminine  | la      |


## Adjective

- Level 1 (same as noun):

  | feature    | feedback     | wrapper          | 1-token |
  | ---------- | ------------ | ---------------- | ------- |
  | **NUMBER** | 🟊🟊🟊 (BINARY) |                  |         |
  |            | singular     | NUMBER:Singular  | bello   |
  |            | plural       | NUMBER:Plural    | belli   |
  | **GENDER** | 🟊🟊🟊 (BINARY) |                  |         |
  |            | masculine    | GENDER:Masculine | bello   |
  |            | feminine     | GENDER:Feminine  | bella   |


## Verb

- Level 1: "MOOD"
  - if answer wrong on MOOD, feedback only level 1:
    - feedback (specific) = "you used X, please use Y"
    - (skip Retry 1 of Second dimension, go straight to specific feedback)

  | feature      | feedback      | wrapper            | chunker            | 1-token    |
  | ------------ | ------------- | ------------------ | ------------------ | ---------- |
  | **MOOD**     | 🟊🟊🟊 "Mood"    |                    |                    |            |
  | (non-finite) | infinito      | MOOD=Infinito      | MOOD:Infinito      | mangiare   |
  | (finite)     | indicativo    | MOOD=Indicativo    | MOOD:Indicativo    | mangio     |
  | (finite)     | congiuntivo   | MOOD=Congiuntivo   | MOOD:Congiuntivo   | mangiassi  |
  | (finite)     | condizionale  | MOOD=Condizionale  | MOOD:Condizionale  | mangerei   |
  | (finite)     | imperativo    | MOOD=Imperativo    | MOOD:Imperativo    | (mangia)   |
  | (non-finite) | participio    | MOOD=Participio    | ——                 | mangiato   |
  | (non-finite) | gerundio      | MOOD=Gerundio      | MOOD:Gerundio      | mangiando  |

  - if `MOOD = Infinito`
    - Level 2:

      | feature   | Feedback     | wrapper        | chunker        | 1-token | multi-token  |
      | --------- | ------------ | -------------- | -------------- | ------- | ------------ |
      | **TENSE** | (BINARY)     |                |                |         |              |
      |           | presente     | TENSE:Presente | TENSE:Presente | amare   | essere amato |
      |           | passato      | ——             | TENSE:Passato  | ——      | avere  amato |
      | ------    | ------       | ------         | ------         | ------  | ------       |
      | **VOICE** | 🟊🟊🟊 (BINARY) |                |                |         |              |
      |           | active       | ——             | VOICE:active   | amare   | avere amato  |
      |           | passive      | ——             | VOICE:passive  | ——      | essere amato |

    - Level 3:

      | feature    | Feedback  | wrapper | chunker          | 1-token | multi-token   |
      | -------    | --------- | ------- | ---------------- | ------- | ------------- |
      | **GENDER** | (BINARY)  |         |                  | ——      |               |
      |            | masculine | ——      | GENDER:Masculine | ——      | avere amato   |
      |            | feminine  | ——      | GENDER:Feminine  | ——      | essere andate |
      | -------    | -------   | ------- | -------          | ------- | -------       |
      | **NUMBER** | (BINARY)  |         |                  |         |               |
      |            | singular  | ——      | NUMBER:Singular  | ——      | avere amato   |
      |            | plural    | ——      | NUMBER:Plural    | ——      | essere andati |

  - if `MOOD = Indicativo`
    - Level 2:

      | feature      | Feedback  | wrapper | chunker            | 1-token | multi-token   |
      | -------      | --------- | ------- | ----------------   | ------- | ------------- |
      | **RELEXIVE** | (BINARY)  |         |                    | ——      |               |
      |              | Reflexive | ——      | RELEXIVE:Reflexive | ——      | amarsi        |
      |              | Regular   | ——      | RELEXIVE:Regular   | ——      | amare         |

    - if `RELEXIVE = Regular`
      - Level 3:
  
        | feature   | feedback            | wrapper              | chunker                   | 1-token | multi-token      |
        | -------   | ------------------- | -------------------- | ------------------------- | ------- | ---------------- |
        | **TENSE** | "tense"             |                      |                           |         |                  |
        |           | presente            | TENSE=Presente       | TENSE:Presente            | amo     | sono amato       |
        |           | imperfetto          | TENSE=Imperfetto     | TENSE:Imperfetto          | amavo   | ero amato        |
        |           | passato prossimo    | ——                   | TENSE:Passato-Prossimo    | ——      | sono stato amato |
        |           | trapassato prossimo | ——                   | TENSE:Trapassato Prossimo | ——      | ero stato amato  |
        |           | passato remoto      | TENSE=Passato-Remoto | TENSE:Passato-Remoto      | amai    | fui amato        |
        |           | trapassato remoto   | ——                   | TENSE:Trapassato-Remoto   | ——      | fui stato amato  |
        |           | futuro semplice     | TENSE=Future         | TENSE:Futuro-Semplice     | amerò   | sarò amato       |
        | -----     | -----               | -----                | ------                    | ------  | -----            |
        | **VOICE** | 🟊🟊🟊 (BINARY)        |                      |                           |         |                  |
        |           | active              | ——                   | VOICE:active              | amo     | ho amato         |
        |           | passive             | ——                   | VOICE:passive             | ——      | sono amato       |
  
      - Level 4:
  
        | feature    | Feedback  | wrapper | chunker          | 1-token | multi-token      |
        | -------    | --------- | ------- | ---------------- | ------- | ---------------- |
        | **GENDER** |           |         |                  |         |                  |
        |            | masculine | ——      | GENDER=Masculine | ——      | sono stati amati |
        |            | feminine  | ——      | GENDER=Feminine  | ——      | sono state amate |
  
      - Level 5:
  
        | feature    | Feedback   | wrapper         | chunker         | 1-token | multi-token   |
        | -------    | ---------- | --------------- | --------------- | ------- | ------------- |
        | **PERSON** |            |                 |                 |         |               |
        |            | 1st person | PERSON=1        | PERSON:1        | amo     | ho amato      |
        |            | 2st person | PERSON=2        | PERSON:2        | ami     | hai amato     |
        |            | 3st person | PERSON=3        | PERSON:3        | ama     | ha amato      |
        | **NUMBER** | (BINARY)   |                 |                 |         |               |
        |            | singular   | NUMBER=Singular | NUMBER:Singular | amo     | ho amato      |
        |            | plural     | NUMBER=Plural   | NUMBER:Plural   | amiamo  | abbiamo amato |

  - if `RELEXIVE = Reflexive`
    - Level 3:

      | feature    | feedback            | wrapper              | chunker                   | 1-token | multi-token      |
      | -------    | ------------------- | -------------------- | ------------------------- | ------- | ---------------- |
      | **TENSE**  | "tense"             |                      |                           |         |                  |
      |            | presente            | TENSE=Presente       | TENSE:Presente            | ——      | mi amo           |
      |            | imperfetto          | TENSE=Imperfetto     | TENSE:Imperfetto          | ——      | mi amavo         |
      |            | passato prossimo    | ——                   | TENSE:Passato-Prossimo    | ——      | mi sono amato    |
      |            | trapassato prossimo | ——                   | TENSE:Trapassato Prossimo | ——      | mi ero amato     |
      |            | passato remoto      | TENSE=Passato-Remoto | TENSE:Passato-Remoto      | ——      | mi amai          |
      |            | trapassato remoto   | ——                   | TENSE:Trapassato-Remoto   | ——      | mi fui amato     |
      |            | futuro semplice     | TENSE=Future         | TENSE:Futuro-Semplice     | ——      | mi amerò         |
      |            | futuro anteriore    | TENSE=Future         | TENSE:Futuro-Anteriore    | ——      | mi sarò amato    |
      | -----      | -----               | -----                | ------                    | ------  | -----            |
      | **GENDER** |                     |                      |                           |         |                  |
      |            | masculine           | ——                   | GENDER=Masculine          | ——      | mi sarei amato   |
      |            | feminine            | ——                   | GENDER=Feminine           | ——      | mi sarei amata   |

    - Level 4:

      | feature    | Feedback   | wrapper         | chunker         | 1-token | multi-token   |
      | -------    | ---------- | --------------- | --------------- | ------- | ------------- |
      | **PERSON** |            |                 |                 |         |               |
      |            | 1st person | PERSON=1        | PERSON:1        | ——      | mi amavo      |
      |            | 2st person | PERSON=2        | PERSON:2        | ——      | ti amavi      |
      |            | 3st person | PERSON=3        | PERSON:3        | ——      | si amava      |
      | **NUMBER** | (BINARY)   |                 |                 |         |               |
      |            | singular   | NUMBER=Singular | NUMBER:Singular | ——      | mi amavo      |
      |            | plural     | NUMBER=Plural   | NUMBER:Plural   | ——      | ci amavamo    |


  - if `MOOD = Congiuntivo`
    - Level 2:
  
      | feature   | feedback        | wrapper          | chunker          | 1-token | multi-token   |
      | -------   | --------------- | ---------------  | ---------------- | ------- | ------------- |
      | **TENSE** | 🟊🟊🟊             |                  |                  |         |               |
      |           | presente        | TENSE=Presente   | TENSE:Presente   | amiate  | siano amati   |
      |           | imperfetto      | TENSE=Imperfetto | TENSE:Imperfetto | amassi  | fossero amati |
      |           | passato         | ——               | TENSE:Passato    | ——      | abbia amato   |
      |           | trapassato      | ——               | TENSE:Trapassato | ——      | avesse amato  |
      | -------   | -------         | -------          | -------          | ------- | -------       |
      | **VOICE** | 🟊🟊🟊 (BINARY)    |                  |                  |         |               |
      |           | active          | ——               | VOICE:active     | amassi  | abbia amato   |
      |           | passive         | ——               | VOICE:passive    | ——      | fossi  amato  |
  
    - Level 3:
  
      | feature    | Feedback  | wrapper | chunker          | 1-token | multi-token  |
      | -------    | --------- | ------- | ---------------- | ------- | ------------ |
      | **GENDER** |           |         |                  |         |              |
      |            | masculine | ——      | GENDER=Masculine | ——      | fossi andato |
      |            | feminine  | ——      | GENDER=Feminine  | ——      | fossi andata |
  
    - Level 4:
  
      | feature    | Feedback   | wrapper         | chunker         | 1-token  | multi-token    |
      | -------    | ---------- | --------------- | --------------- | -------- | -------------- |
      | **PERSON** |            |                 |                 |          |                |
      |            | 1st person | PERSON=1        | PERSON:1        | amassi   | avessi amato   |
      |            | 2st person | PERSON=2        | PERSON:2        | amassi   | avessi amato   |
      |            | 3st person | PERSON=3        | PERSON:3        | amasse   | avesse amato   |
      | **NUMBER** | (BINARY)   |                 |                 |          |                |
      |            | singular   | NUMBER=Singular | NUMBER:Singular | amassi   | abbia amato    |
      |            | plural     | NUMBER=Plural   | NUMBER:Plural   | amassero | avessero amato |
  
  - if `MOOD = Condizionale`
    - Level 2:
  
      | feature   | feedback        | wrapper        | chunker        | 1-token | multi-token |
      | -------   | --------------- | -------------  | -------------- | ------- | ----------- |
      | **TENSE** | 🟊🟊🟊             |                |                |         |             |
      |           | presente        | TENSE=Presente | TENSE:Presente | amerei  | sarei amato |
      |           | passato         | ——             | TENSE:Passato  | ——      | avrei amato |
      | -------   | -------         | -------        | -------        | ------- | -------     |
      | **VOICE** | 🟊🟊🟊 (BINARY)    |                |                |         |             |
      |           | active          | ——             | VOICE:active   | amerei  | avrei amato |
      |           | passive         | ——             | VOICE:passive  | ——      | sarei amato |
  
    - Level 3:
  
      | feature    | Feedback  | wrapper | chunker          | 1-token | multi-token  |
      | -------    | --------- | ------- | ---------------- | ------- | ------------ |
      | **GENDER** |           |         |                  |         |              |
      |            | masculine | ——      | GENDER=Masculine | ——      | sarei andato |
      |            | feminine  | ——      | GENDER=Feminine  | ——      | sarei andata |
  
    - Level 4:
  
      | feature    | Feedback   | wrapper         | chunker         | 1-token  | multi-token   |
      | -------    | ---------- | --------------- | --------------- | -------- | ------------- |
      | **PERSON** |            |                 |                 |          |               |
      |            | 1st person | PERSON=1        | PERSON:1        | amerei   | avrei amato   |
      |            | 2st person | PERSON=2        | PERSON:2        | ameresti | avresti amato |
      |            | 3st person | PERSON=3        | PERSON:3        | amerebbe | avrebbe amato |
      | **NUMBER** | (BINARY)   |                 |                 |          |               |
      |            | singular   | NUMBER=Singular | NUMBER:Singular | amerei   | avrei amato   |
      |            | plural     | NUMBER=Plural   | NUMBER:Plural   | ameremmo | avremmo amato |
  
  - if `MOOD = Imperativo`
    - Level 2:
  
      | feature    | Feedback | wrapper | chunker         | 1-token | multi-token |
      | -------    | -------- | ------- | --------------- | ------- | ----------- |
      | **NUMBER** | (BINARY) |         |                 |         |             |
      |            | singular | ——      | NUMBER:Singular | ama     | ——          |
      |            | plural   | ——      | NUMBER:Plural   | amate   | ——          |
      | ------     | ------   | ------  | ------          | ------  | ------      |
  
  - if `MOOD = Participio`
    - Easy exercise: PARTICIPLE base was given, so we know it's a participle, behaves like ADJECTIVE
    - Level 2:
  
      | feature    | feedback        | wrapper          | 1-token |
      | -------    | --------------- | ---------------- | ------- |
      | **NUMBER** | 🟊🟊🟊 (BINARY)    |                  |         |
      |            | singular        | NUMBER=Singular  | andato  |
      |            | plural          | NUMBER=Plural    | andati  |
      | **GENDER** | 🟊🟊🟊 (BINARY)    |                  |         |
      |            | masculine       | GENDER=Masculine | andato  |
      |            | feminine        | GENDER=Feminine  | andata  |
  
    - Hard exercise: VERB base was given. Same feedback as easy exercise? Risk of double base participle PERSO/PERDUTO (lemma: perdere). Base participle of answer should be compared to target's base participle.
    - Level 2:
  
      | feature    | feedback        | wrapper          | 1-token |
      | -------    | --------------- | ---------------- | ------- |
      | **NUMBER** | 🟊🟊🟊 (BINARY)    |                  |         |
      |            | singular        | NUMBER=Singular  | perso   |
      |            | plural          | NUMBER=Plural    | persi   |
      | **GENDER** | 🟊🟊🟊 (BINARY)    |                  |         |
      |            | masculine       | GENDER=Masculine | perso   |
      |            | feminine        | GENDER=Feminine  | persa   |
  
  - if `MOOD = Gerundio`
    - Level 2:
  
      | feature   | Feedback        | wrapper        | chunker        | 1-token | multi-token   |
      | -------   | --------------- | -------------- | -------------- | ------- | ------------- |
      | **TENSE** | (BINARY)        |                |                |         |               |
      |           | presente        | TENSE:Presente | TENSE:Presente | amando  | essendo amato |
      |           | passato         | ——             | TENSE:Passato  | ——      | avendo amato  |
      | ------    | ------          | ------         | ------         | ------  | ------        |
      | **VOICE** | 🟊🟊🟊 (BINARY)    |                |                |         |               |
      |           | active          | ——             | VOICE:active   | amando  | avendo amato  |
      |           | passive         | ——             | VOICE:passive  | ——      | essendo amato |
  
    - Level 3:
  
      | feature    | Feedback  | wrapper | chunker          | 1-token | multi-token    |
      | -------    | --------- | ------- | ---------------- | ------- | -------------- |
      | **GENDER** | (BINARY)  |         |                  | ——      |                |
      |            | masculine | ——      | GENDER:Masculine | ——      | avendo amato   |
      |            | feminine  | ——      | GENDER:Feminine  | ——      | essendo andate |
      | ------     | ------    | ------  | ------           | ------  | ------         |
      | **NUMBER** | (BINARY)  |         |                  |         |                |
      |            | singular  | ——      | NUMBER:Singular  | ——      | avendo amato   |
      |            | plural    | ——      | NUMBER:Plural    | ——      | essendo andati |

(Needs: VOICE in wrapper?>use default value?)
