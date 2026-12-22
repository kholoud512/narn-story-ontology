# Story Plot Ontology

> *"Narn i Chîn Húrin"* means **Tale of the Children of Húrin**
> in Sindarin (an invented language by J.R.R. Tolkien).

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![OWL](https://img.shields.io/badge/format-OWL%2FTurtle-blue)](https://www.w3.org/TR/turtle/)
[![Protégé](https://img.shields.io/badge/tool-Protégé-orange)](https://protege.stanford.edu)
[![WIDOCO](https://img.shields.io/badge/docs-WIDOCO-green)](https://github.com/dgarijo/Widoco)
[![Java](https://img.shields.io/badge/java-21-red)](https://www.java.com)

---

## Overview

This repository contains a formal **OWL ontology** for modelling
**story plots**, applied to the *Narn i Chîn Húrin*
by J.R.R. Tolkien.

The ontology enables:
- Identification and retrieval of story elements
- Reconstruction of event timelines from partial information
- Detection of inconsistencies
  (e.g., a character appearing in two places at the same time)
- Narrative analysis from a literary perspective
- Answering competency questions via SPARQL

| Field            | Value                                        |
|------------------|----------------------------------------------|
| **Ontology IRI** | `http://emse.fr/narn/ontology`               |
| **Format**       | OWL 2 / Turtle (.ttl)                        |
| **License**      | CC BY 4.0                                    |

---

## Use Case

The *Narn i Chîn Húrin* was chosen as the use case because it:

- Has characters of **very different types** (humans, elves,
  dwarves, orcs, dragons, divine beings)
- Has events that **overlap in time** and happen at
  **different places**
- Has **plot twists** (e.g., Nienor is Turin's sister)
- Has **complex causal chains**
  (Morgoth's curse causes all tragedies)
- Extrapolates well to **real historical knowledge bases**

---

## Repository Structure
```text
narn-ontology/
│
├── main.ttl                  ← Master file (imports all modules)
├── places.ttl                ← Places + RCC8 spatial relations
├── events.ttl                ← Events + Allen's temporal algebra
├── social.ttl                ← Characters + family + social
├── plot.ttl                  ← Narrative plot structure
├── actions.ttl               ← Intentional actions + goals
├── instances.ttl             ← Concrete Narn story examples
│
├── catalog-v001.xml          ← Protégé IRI → file mapping
├── widoco.jar                ← WIDOCO documentation generator
├── documentation.html        ← Hand-written HTML documentation
├── README.md                 ← This file
│
└── docs/                     ← WIDOCO auto-generated documentation
    ├── places/
    │   └── index-en.html     ← Places module docs
    ├── events/
    │   └── index-en.html     ← Events module docs
    ├── social/
    │   └── index-en.html     ← Social module docs
    ├── plot/
    │   └── index-en.html     ← Plot module docs
    ├── actions/
    │   └── index-en.html     ← Actions module docs
    └── instances/
        └── index-en.html     ← Instances docs
```
---

## Modules Description

---

### `places.ttl` — Places Module
**IRI:** `http://emse.fr/narn/places`
**References:** RCC Ontology 

Models **WHERE** things happen in the story.

#### Class Hierarchy
```text
Place
├── Settlement   (disjoint from WildArea)
│   ├── City
│   ├── Village
│   ├── Fortress        ← Nargothrond, Angband
│   └── HiddenRealm     ← Doriath, Gondolin
│
├── WildArea     (disjoint from Settlement)
│   ├── Forest          ← Brethil
│   ├── Mountain
│   ├── Plain           ← Anfauglith
│   └── River           ← Teiglin
│
└── Underground           ← Angband, Nargothrond
```

#### Spatial Properties
| Property       | Type                    | Description          |
|----------------|-------------------------|----------------------|
| `isPartOf`     | Transitive, Irreflexive | A is part of B       |
| `hasPart`      | Transitive              | Inverse of isPartOf  |
| `isAdjacentTo` | Symmetric, Irreflexive  | Share a border       |
| `isLocatedIn`  | Transitive              | Physically inside    |
| `isNearTo`     | Symmetric               | Geographically close |

#### RCC8 Relations
| Relation | Description               | Example                     |
|---------|----------------------------|-----------------------------|
| `DC`    | Disconnected               | Angband DC Doriath          |
| `EC`    | Externally Connected       | Anfauglith EC Angband       |
| `PO`    | Partially Overlapping      | Two overlapping zones       |
| `EQ`    | Spatially Equal            | Same region, two names      |
| `TPP`   | Tangential Proper Part     | Brethil TPP Beleriand       |
| `TPPi`  | Tangentially Contains      | Beleriand TPPi Brethil      |
| `NTPP`  | Non-Tangential Proper Part | Nargothrond NTPP Beleriand  |
| `NTPPi` | Non-Tangentially Contains  | Beleriand NTPPi Nargothrond |

#### Key Axioms
```turtle
# Settlement and WildArea are DISJOINT
# HiddenRealm must be NTPP inside a Place
# Every Settlement has at least one name
# DC is disjoint from EC, PO, TPP, NTPP, EQ
```

---

### `events.ttl` — Events Module
**IRI:** `http://emse.fr/narn/events`
**Imports:** places module
**Extends:** BBC Event Ontology, W3C Time Ontology, Schema.org

Models **WHAT** happens and **WHEN**.

#### Event Hierarchy
```text
Event
├── MilitaryEvent
│   ├── Battle       ← Battle of Unnumbered Tears
│   ├── War
│   ├── Siege        ← Siege of Angband
│   └── Ambush
│
├── PersonalEvent
│   ├── Birth        ← Birth of Turin
│   ├── Death        ← Death of Turin
│   ├── Marriage
│   ├── Exile        ← Exile of Turin from Doriath
│   ├── Capture      ← Capture of Hurin
│   ├── Curse        ← Morgoth's curse
│   └── Meeting
│
├── PoliticalEvent
│   ├── Betrayal     ← Mim betrays Turin
│   └── Alliance
│
├── JourneyEvent
│   ├── Quest
│   └── Escape
│
└── NaturalEvent
    └── Destruction  ← Fall of Nargothrond
```

#### Allen's 13 Temporal Relations
| Symbol | Property       | Condition                        |
|----|--------------------|----------------------------------|
| b  | `isBefore`         | end(X) < start(Y)                |
| bi | `isAfter`          | end(Y) < start(X)                |
| m  | `meets`            | end(X) = start(Y)                |
| mi | `isMetBy`          | end(Y) = start(X)                |
| o  | `overlaps`         | start(X)<start(Y), end(X)<end(Y) |
| oi | `isOverlappedBy`   | inverse of overlaps              |
| s  | `starts`           | start(X)=start(Y), end(X)<end(Y) |
| si | `isStartedBy`      | inverse of starts                |
| d  | `isDuring`         | start(Y)<start(X), end(X)<end(Y) |
| di | `contains`         | inverse of isDuring              |
| f  | `finishes`         | end(X)=end(Y), start(Y)<start(X) |
| fi | `isFinishedBy`     | inverse of finishes              |
| eq | `temporallyEquals` | same start and end               |

#### Key Axioms
```turtle
# War must contain at least one Battle
# Marriage involves exactly 2 participants
# Birth involves exactly 1 character
# Death involves exactly 1 character
# isBefore is Asymmetric + Irreflexive
# Every Event must occur at at least one Place
```

---

### `social.ttl` — Social Relations Module
**IRI:** `http://emse.fr/narn/social`
**Imports:** places module

Models **WHO** the characters are and how they relate.

#### Character Hierarchy
```text
Character
├── MortalCharacter     (disjoint from ImmortalCharacter)
│   ├── Human           ← Turin, Hurin, Morwen, Nienor
│   ├── Dwarf           ← Mim
│   ├── Dragon          ← Glaurung
│   └── Orc
│
└── ImmortalCharacter   (disjoint from MortalCharacter)
    ├── Elf             ← Thingol, Beleg, Finduilas
    └── Ainur
        ├── Valar       ← Morgoth
        └── Maiar       ← Melian
```

#### Family Relations
| Property        | Characteristics         | Example                         |
|-----------------|-------------------------|---------------------------------|
| `hasParent`     | Asymmetric, Irreflexive | Turin hasParent Hurin           |
| `hasChild`      | Inverse of hasParent    | Hurin hasChild Turin            |
| `hasMother`     | Functional (at most 1)  | Turin hasMother Morwen          |
| `hasFather`     | Functional (at most 1)  | Turin hasFather Hurin           |
| `hasSibling`    | Symmetric, Irreflexive  | Turin hasSibling Nienor         |
| `hasSpouse`     | Symmetric, Irreflexive  | Hurin hasSpouse Morwen          |
| `hasAncestor`   | Transitive, Asymmetric  | Transitive closure of hasParent |
| `hasDescendant` | Transitive              | Inverse of hasAncestor          |

#### Social Relations
| Property       | Characteristics               | Example                  |
|----------------|-------------------------------|--------------------------|
| `isLordOf`     | Asymmetric ↔ isVassalOf       | Thingol isLordOf Turin   |
| `isAllyOf`     | Symmetric, disjoint isEnemyOf | Turin isAllyOf Beleg     |
| `isEnemyOf`    | Symmetric, disjoint isAllyOf  | Turin isEnemyOf Morgoth  |
| `isFriendOf`   | Symmetric                     | Turin isFriendOf Beleg   |
| `isMentorOf`   | Asymmetric ↔ isStudentOf      | Beleg isMentorOf Turin   |
| `isCaptorOf`   | Asymmetric ↔ isCaptiveOf      | Morgoth isCaptorOf Hurin |
| `isBetrayerOf` | Asymmetric ↔ isBetrayedBy     | Mim isBetrayerOf Turin   |

#### Key Axioms
```turtle
# MortalCharacter DISJOINT ImmortalCharacter
# Human, Dwarf, Dragon, Orc are all DISJOINT
# isAllyOf DISJOINT isEnemyOf
# hasMother DISJOINT hasFather
# ImmortalCharacter always isAlive = true
# Dragon always isEnemyOf some Elf
# livesAt is FunctionalProperty
```

---

### `plot.ttl` — Plot Structure Module
**IRI:** `http://emse.fr/narn/plot`
**Imports:** events + social modules

Models the **NARRATIVE STRUCTURE** from a literary view.

#### Story Structure
```text
Story
├── hasStoryPart
│   ├── Prologue
│   ├── Chapter          ← has chapter number
│   ├── Act
│   ├── Scene            ← must describe ≥ 1 event
│   └── Epilogue
│
└── hasNarrativeElement
    ├── Exposition
    ├── RisingAction
    ├── Climax            ← Turin kills Glaurung
    ├── FallingAction
    ├── Resolution        ← Death of Turin
    ├── PlotTwist         ← Nienor is Turin's sister!
    ├── Foreshadowing      ← Morgoth's curse
    ├── Flashback
    ├── Theme             ← fate vs free will
    └── Conflict
        ├── InternalConflict  ← Turin's pride
        └── ExternalConflict  ← vs Morgoth's curse
```

#### Key Axioms
```turtle
# Every Story must have at least one Climax
# Every Story must have a Resolution
# Every Story has exactly one startsWith event
# Every Story has exactly one endsWith event
# hasProtagonist DISJOINT hasAntagonist
# Every Scene must describe at least one Event
# Every Chapter has exactly one chapter number
# PlotTwist must reveal at least one event
# Foreshadowing must point to at least one future event
```

---

### `actions.ttl` — Actions Module
**IRI:** `http://emse.fr/narn/actions`
**Imports:** events + social modules

Models **INTENTIONAL ACTIONS** performed by characters.

#### Key Difference: Action vs Event

|                     | Event                  | Action                       |
|---------------------|------------------------|------------------------------|
| **Definition**      | Something that happens | Something intentionally done |
| **Requires agent?** | No                     | Yes — always                 |
| **Has goal?**       | No                     | Yes                          |
| **Has instrument?** | No                     | Yes                          |
| **Example**         | Death of Glaurung      | Turin stabbing Glaurung      |

#### Action Hierarchy
```text
Action
├── PhysicalAction
│   ├── CombatAction
│   │   ├── Killing       ← Turin kills Glaurung
│   │   ├── Attacking
│   │   └── Defending     ← Beleg defends Turin
│   │
│   ├── TravelAction
│   │   ├── Fleeing       ← Turin flees Doriath
│   │   └── Following     ← Beleg follows Turin
│   │
│   └── GivingAction
│
├── VerbalAction
│   ├── Commanding
│   ├── Cursing           ← Morgoth curses Hurin
│   ├── Promising
│   ├── Deceiving         ← Glaurung deceives Nienor
│   └── Warning
│
├── MentalAction
│   ├── Deciding          ← Turin's fatal decisions
│   └── Planning
│
└── SocialAction
    ├── Betraying         ← Mim betrays Turin
    ├── Allying
    └── Rescuing          ← Beleg rescues Turin
```

#### Key Axioms
```turtle
# Every Action must have at least one agent
# Killing must use a Weapon as instrument
# Only Ainur can perform Cursing actions
# hasAgent is DISJOINT from hasPatient
# AchievedGoal DISJOINT FailedGoal
# Rescuing must have agent + patient
# Betraying must have at least one patient
```

---

### `instances.ttl` — Instances File
**IRI:** `http://emse.fr/narn/instances`
**Imports:** all 5 modules
**Individual count:** 52

#### Instances by Category

| Category           | Count | Examples                                           |
|--------------------|-------|----------------------------------------------------|
| Places             | 8     | Doriath, Nargothrond, Angband, Brethil, Anfauglith |
| Characters         | 10    | Turin, Hurin, Morwen, Nienor, Morgoth, Glaurung    |
| Items              | 3     | Gurthang, Beleg's Bow, Girdle of Melian            |
| Events             | 10    | BirthOfTurin → ... → DeathOfTurin                  |
| Actions            | 6     | ActionKillGlaurung, ActionMorgothCurses            |
| Goals              | 3     | GoalKillGlaurung, GoalFreePeople, GoalBetrayTurin  |
| Story parts        | 4     | NarnStory, Chapter1, Chapter2, Chapter3            |
| Narrative elements | 6     | NarnClimax, NarnResolution, NarnPlotTwist          |
| Items              | 3     | Gurthang, BelegsBow, GirdleOfMelian                |

#### Complete Event Timeline
BirthOfTurin
→ isBefore → BattleOfUnnumberedTears
→ isBefore → CaptureOfHurin
isDuring → CurseOfMorgoth
→ isBefore → ExileOfTurin
→ isBefore → FallOfNargothrond
→ isBefore → SlayingOfGlaurung
→ isBefore → DeathOfNienor
→ isBefore → DeathOfTurin

---

## Ontology Metrics

Measured in Protégé with HermiT reasoner:

| Metric                    | Value          |
|---------------------------|----------------|
| Total Axioms              | **1,455**      |
| Logical Axiom Count       | **795**        |
| Declaration Axioms        | **206**        |
| Class Count               | **99**         |
| Object Property Count     | **89**         |
| Data Property Count       | **20**         |
| Individual Count          | **52**         |
| Annotation Property Count | **6**          |
| SubClassOf Axioms         | **124**        |
| DisjointClasses           | **10**         |
| EquivalentClasses         | **0**          |
| GCI Count                 | **0**          |
| Reasoner Result           | **Consistent** |

---

## External Ontologies Used

| Ontology              | URI                                  | Used in    | How                      |
|-----------------------|--------------------------------------|------------|--------------------------|
| BBC Event Ontology    | `http://purl.org/NET/c4dm/event.owl` | events.ttl | Extends Event, agent, place, factor |
| W3C Time Ontology     | `http://www.w3.org/2006/time`        | events.ttl | time:Interval, time:Instant  |
| Schema.org            | `http://schema.org`                  | events.ttl | startDate, endDate |
| RCC Ontology          | KRR                                  | places.ttl | DC, EC, PO, EQ, TPP, NTPP |
| Middle-earth Ontology | Teacher provided                     | social.ttl | Character races           |
| Family Relations      | Teacher provided (Session 3)         | social.ttl | Family properties         |

---

## How to Open in Protégé

Download Protégé:
https://protege.stanford.edu
Open Protégé
File → Open → select main.ttl
Protégé loads all modules automatically
via catalog-v001.xml
Go to: Reasoner → Start HermiT
Check: no red classes = consistent 
Explore:

Entities tab → Classes → see hierarchy
Individuals by class → see instances
DL Query → run queries




---

## How to Generate Documentation

### Requirements
```bash
# Check Java is installed (need version 11+)
java -version
```

### Run WIDOCO on All Modules
```powershell
# In PowerShell or VS Code terminal
# Navigate to project folder first:
cd C:\Users\pc\OneDrive\Documents\Desktop\narn-ontology

# Generate docs for each module:
java -jar widoco.jar -ontFile places.ttl  -outFolder docs\places  -rewriteAll -lang en
java -jar widoco.jar -ontFile events.ttl  -outFolder docs\events  -rewriteAll -lang en
java -jar widoco.jar -ontFile social.ttl  -outFolder docs\social  -rewriteAll -lang en
java -jar widoco.jar -ontFile plot.ttl    -outFolder docs\plot    -rewriteAll -lang en
java -jar widoco.jar -ontFile actions.ttl -outFolder docs\actions -rewriteAll -lang en
java -jar widoco.jar -ontFile instances.ttl -outFolder docs\instances -rewriteAll -lang en
```

### View Generated Documentation
```powershell
# Open in browser:
start docs\places\index-en.html
start docs\events\index-en.html
start docs\social\index-en.html
start docs\plot\index-en.html
start docs\actions\index-en.html
```

---

## How to Query with SPARQL

Open Protégé → DL Query tab, or use any SPARQL endpoint:
```sparql
# Q1: Who are Turin's parents?
SELECT ?parent WHERE {
    :Turin :hasParent ?parent .
}

# Q2: Where did Turin go during the story?
SELECT DISTINCT ?place WHERE {
    ?event :involvesCharacter :Turin ;
           :occursAt ?place .
}

# Q3: What happened before the Death of Turin?
SELECT ?event ?name WHERE {
    ?event :isBefore+ :DeathOfTurin ;
           :hasEventName ?name .
}

# Q4: Who was involved in the Fall of Nargothrond?
SELECT ?character WHERE {
    :FallOfNargothrond :involvesCharacter ?character .
}

# Q5: What weapon was used to slay Glaurung?
SELECT ?item WHERE {
    :SlayingOfGlaurung :usesItem ?item .
}

# Q6: What event ends the Narn story?
SELECT ?event WHERE {
    :NarnStory :endsWith ?event .
}

# Q7: What actions did Morgoth perform?
SELECT ?action ?name WHERE {
    ?action :hasAgent :Morgoth ;
            :hasActionName ?name .
}

# Q8: What are all events caused by Morgoth's curse?
SELECT ?event WHERE {
    :CurseOfMorgoth :causes+ ?event .
}
```

---

## AI Tool Usage

The AI assistant **gpt (Anthropic — gpt.ai)** was used
throughout the project for:

### Sample Conversation

**Student:** What is the difference between an Event and an
Action in ontology design?

**gpt:** The key distinction is intentionality. An Event is
something that occurs — it may have causes but does not require
an intentional agent. An Action is deliberately performed by an
agent who has a goal in mind. In your story, Turin's death is an
Event, but his choice to stab Glaurung is an Action.

Full conversation logs are in `documentation.html`.

---

## Design Choices

### 1. Modular Architecture
The ontology is split into 5 separate modules
(places, events, social, plot, actions) to:
- Separate concerns clearly
- Allow reuse of individual modules
- Make maintenance easier

### 2. Rich Axioms over Extensive Coverage
Following the professor's guidance, we chose
**depth over breadth** — fewer classes but with
complex and meaningful axioms.

### 3. Allen's Algebra for Time
Instead of absolute timestamps (unknown in fiction),
we use **relative temporal relations** — much more
appropriate for narrative stories.

### 4. RCC8 for Space
We use the **Region Connection Calculus** for spatial
relations, enabling precise statements like
"Nargothrond is non-tangentially inside Beleriand."

### 5. Actions as Separate from Events
We model actions separately from events to capture
**intentionality, motivation, and goals** — giving
richer representation than treating everything as events.

### 6. Reusing Established Ontologies
We extend the **BBC Event Ontology**, **W3C Time Ontology**,
and **Schema.org** rather than reinventing them.

---

## License

This ontology is released under the
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
license.

---
