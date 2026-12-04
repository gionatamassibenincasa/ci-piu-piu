# PRIMM — Guida operativa per Ci Più Più

Riferimento: [PRIMM Portal](https://primmportal.com/) e ricerca di Sue Sentance & Jane Waite.  
Materiali scolastici di esempio (Python, 2018): [PRIMM materials 2018](https://primmportal.com/2018/08/23/primm-materials-2018/).

PRIMM = **P**redict → **R**un → **I**nvestigate → **M**odify → **M**ake  
È il modo in cui strutturiamo **ogni** nuovo concetto di programmazione.

## Perché PRIMM

Gli studenti principianti tendono a:
- copiare codice senza capirlo;
- scrivere prima di aver letto;
- concentrarsi sulla sintassi invece che sul comportamento.

PRIMM inverte l’ordine: prima si legge e si discute codice funzionante, poi si modifica, infine si crea.

## Le cinque fasi — cosa fare concretamente

### 1. PREDICT (Prevedi)

- Mostra un programma **già funzionante** (o un frammento significativo).
- Chiedi cosa farà **prima** di eseguirlo.
- Preferisci un quiz single-choice LiaScript (sintassi `[(X)]`).
- Obiettivo: far emergere modelli mentali e misconception.

**Buone domande Predict:**

- “Cosa verrà stampato?”
- “Quante volte verrà eseguito il corpo del ciclo?”
- “Il programma compilerà? Se no, perché?”

**Evitare:** domande generiche tipo “Cosa fa questo codice?”.

### 2. RUN (Esegui)

- Lo studente digita il codice **a mano** (no copia-incolla) nel blocco `@LIA.cpp` o in VS Code.
- Esegue e confronta l’output con la previsione.
- Discrepanza = momento didattico d’oro.

### 3. INVESTIGATE (Investiga)

- Guida l’analisi del *perché*.
- Strumenti obbligatori quando c’è manipolazione di variabili/memoria:
  - Tabella di traccia (valori delle variabili passo-passo).
  - Link a [Python Tutor C++](https://pythontutor.com/cpp.html).
  - Diagramma plantUML se il flusso è non banale.
- Domande tipiche: “Cosa succede allo stack quando…?”, “Perché quella variabile vale X dopo il ciclo?”.

### 4. MODIFY (Modifica)

- Piccole modifiche guidate e progressive.
- Ogni modifica ha uno scopo chiaro e non introduce costrutti nuovi.
- Fornisci sempre uno **scaffold** (scheletro) dentro `<details>`.
- Trasferisce gradualmente la proprietà del codice (“non è più del docente, è un po’ mio”).

Esempi di progressione:
1. Cambia un letterale.
2. Sostituisci un valore hardcoded con `std::cin`.
3. Aggiungi un secondo `if` o un contatore.

### 5. MAKE (Crea)

- Nuovo programma da zero su uno **scenario aziendale** diverso ma che riusa gli stessi costrutti.
- Fornisci requisiti chiari (3-5 punti) e, se utile, uno scaffold minimo.
- Non dare la soluzione completa a vista; nascondila o non fornirla affatto se è compito valutato.

## Anatomia di un’attività PRIMM

Questa sezione fissa **che pezzi** deve avere un’attività completa, ispirata alla grana dei materiali scolastici PRIMM (starter, activity sheet, lesson plan) ma **adattata** a Ci Più Più: C++, 3ª SIA, chunk 15–25 min, LiaScript / Classroom50 / Paper Pack.

Riferimento concreto nel repo: golden sample [`chapters/03_ciao_mondo.md`](../chapters/03_ciao_mondo.md)  
(`docs/GOLDEN_SAMPLE.md`, `docs/template_primm.md`, `docs/quiz_design.md`).

### Pezzi dell’attività (mappa)

| Pezzo | Dove vive da noi | Ruolo |
|-------|------------------|--------|
| **Gancio + metafora** | Apertura del capitolo | Motiva e ancora il concetto |
| **Micro-teoria** | “Prima del laboratorio” (tabella / 5–8 righe) | Solo ciò che serve al lab |
| **Codice di partenza (starter)** | Blocco del laboratorio + `@LIA.cpp` | Programma *funzionante* da leggere |
| **Predict** | `components.predict_quiz` + `[[ predict_block() ]]` | Domande *prima* del Run |
| **Run** | Stesso codice, esecuzione | Confronto previsione / output |
| **Investigate** | `investigate_quiz` + tabella / Python Tutor | *Perché* e tracing |
| **Modify** | `modify_quiz` + 2–3 edit guidati | Cambi piccoli, un costrutto alla volta |
| **Make** | Scenario SIA + requisiti + scaffold | Trasferimento di proprietà |
| **Chiavi / rubric** | `assessment` + Paper Pack (docente) | Non nel pack studente Classroom50 |

Nei materiali 2018 tipicamente compaiono anche *Do Now*, *lesson plan* e *slides*: da noi il **lesson plan** è implicito nel template PRIMM; il *Do Now* può essere la prima domanda Predict o un mini-frammento in apertura.

### Grana consigliata (un chunk)

| Fase | Quanto | Nota |
|------|--------|------|
| Micro-teoria | ≤ ~1 schermo | Niente secondo argomento |
| Starter | 5–25 righe tipiche | Completo e compilabile in Run |
| Predict | ~3–5 MC (o 3 se chunk corto) | Una idea cognitiva per item |
| Investigate | ~3–5 MC + traccia | Dopo il Run |
| Modify | 2–3 passi | Es. letterale → input → piccolo ramo |
| Make | 1 consegna chiusa | 3–5 requisiti osservabili |

### Pattern di consegna (fedeli a PRIMM, non al Python UK)

1. **Starter leggibile** — nomi chiari *dopo* il Predict se serve nascondere l’intento; in Predict si può usare un frammento o nomi neutri.
2. **Predict chiuso** — non “spiega tutto il listing”; meglio output, compilazione, numero di iterazioni, ruolo di una riga.
3. **Run senza spoiler** — lo studente scopre se aveva ragione; il tutor/docente non anticipa l’output.
4. **Investigate contrastiva** — “cosa succede se sposti l’inizializzazione?”, “perché serve `const`?”.
5. **Modify a scalini** — ogni passo resta nello stesso file mentale; vietato introdurre un costrutto del capitolo successivo.
6. **Make su altro scenario** — stesso *strumento*, contesto aziendale diverso (ordini, IVA, badge, magazzino…).

### Cosa non è un’attività PRIMM

- Solo teoria + “scrivi un programma” (manca Predict/Investigate sul codice dato).
- Make uguale al codice del Run con i nomi cambiati.
- Un’unica MC che fonde tre domande in un testo solo (vedi `quiz_design.md`).
- Modify che richiede un argomento non ancora insegnato.

### Per autori e LLM

Quando generi o revisioni un capitolo `methodology: PRIMM`:

1. Usa questa anatomia + [`template_primm.md`](template_primm.md).
2. Allinea le domande a [`quiz_design.md`](quiz_design.md).
3. Confronta struttura e densità con [`chapters/03_ciao_mondo.md`](../chapters/03_ciao_mondo.md).
4. I worksheet 2018 del portal sono **modelli di grana**, non da tradurre riga per riga (linguaggio e contesti diversi).

## Come integrare PRIMM nel template

Il file `docs/template_primm.md` (e il puntatore in `docs/template_lezione.md`) contiene le cinque sezioni nell’ordine corretto.  
Non saltare fasi. Non fondere Predict e Investigate. Non mettere il Make prima del Modify.

## Productive Failure + PRIMM

Prima di un concetto “potente” (array, funzioni, struct) si può inserire un mini-chunk di Productive Failure:
1. Problema apparentemente risolvibile con gli strumenti attuali.
2. Gli studenti falliscono in modo produttivo (tempo e fatica eccessivi).
3. Solo allora si introduce il nuovo costrutto con un ciclo PRIMM completo.

## Qualità Investigate e Predict (richiamo)

- Predict: preferire **perché** e **tracing** rispetto al solo output (vedi `docs/SPEC.md` e `docs/quiz_design.md`).
- Investigate su memoria/processo: obbligatorio almeno uno tra tabella di traccia, Python Tutor, diagramma plantUML.
- Item stabili e Paper Pack: `docs/products.md`, `docs/paper_pack.md`.

## Checklist PRIMM

- [ ] Predict ha quiz/domande chiuse **prima** di qualsiasi esecuzione (`[[ predict_block() ]]`)
- [ ] Run usa codice funzionante e `@LIA.cpp`
- [ ] Investigate contiene domande *perché*/tracing e tabella e/o Python Tutor se c’è stato
- [ ] Modify ha almeno 2–3 modifiche progressive (+ quiz effetto modifica se presente)
- [ ] Make è uno scenario aziendale nuovo con requisiti espliciti
- [ ] Nessuna fase introduce costrutti non ancora insegnati
- [ ] Anatomia rispettata: starter + cinque fasi + micro-teoria sobria (vedi sopra)
