---
activity_id: errori-debugging-01
title: 'Il detective del codice: errori e debugging'
methodology: PRIMM
assignment_profile: full
order: 4
version: '2026-11-20'
language: it
components:
  predict_quiz:
    code: |
      #include <iostream>

      int main() {
          std::cout << "Cassa pronta\n";
          return 0;
      }
    items:
      - question: 'Se manca il punto e virgola dopo `std::cout << "Cassa pronta\n"`, quando compare il problema?'
        options:
          - text: 'Durante la compilazione, prima che il programma possa partire'
            correct: true
          - text: 'Solo dopo aver registrato una vendita'
            correct: false
          - text: 'Mai: il compilatore aggiunge automaticamente il punto e virgola'
            correct: false
      - question: 'Qual è il primo passo più utile quando il compilatore segnala un errore?'
        options:
          - text: 'Leggere il messaggio e controllare la riga indicata e quelle immediatamente precedenti'
            correct: true
          - text: 'Cambiare molte righe a caso finché il messaggio scompare'
            correct: false
          - text: 'Cancellare tutto il programma e ricominciare senza leggere'
            correct: false
      - question: 'Un programma compila ma stampa `Cassa pronta` due volte. Che tipo di problema osservi?'
        options:
          - text: 'Un errore logico: il programma esegue istruzioni valide ma il risultato non è quello voluto'
            correct: true
          - text: 'Un errore di sintassi: manca sempre una parentesi'
            correct: false
          - text: 'Un errore del sistema operativo che impedisce la compilazione'
            correct: false
      - question: 'Perché conviene modificare una sola cosa alla volta durante il debugging?'
        options:
          - text: 'Per collegare con chiarezza ogni cambiamento al suo effetto'
            correct: true
          - text: 'Perché C++ permette una sola modifica per programma'
            correct: false
          - text: 'Perché il terminale può eseguire un solo carattere alla volta'
            correct: false
      - question: 'Quale comportamento è più professionale davanti a un errore?'
        options:
          - text: 'Riprodurlo, formulare un’ipotesi, fare una piccola modifica e verificare di nuovo'
            correct: true
          - text: 'Nasconderlo con commenti senza capire perché è comparso'
            correct: false
          - text: 'Ignorarlo se il programma sembra partire una volta'
            correct: false
  investigate_quiz:
    code: |
      #include <iostream>

      int main() {
          std::cout << "Ordine ricevuto\n";
          std::cout << "Etichetta stampata\n";
          return 0;
      }
    items:
      - question: 'Quale istruzione viene eseguita per prima dentro `main`?'
        options:
          - text: 'La stampa di `Ordine ricevuto`'
            correct: true
          - text: 'La stampa di `Etichetta stampata`'
            correct: false
          - text: '`return 0`, perché ogni funzione termina prima di iniziare'
            correct: false
      - question: 'Se il testo della seconda riga è sbagliato ma il programma compila, dove cercheresti per prima?'
        options:
          - text: 'Nella stringa della seconda istruzione `std::cout`'
            correct: true
          - text: 'Nel sistema operativo, senza guardare il codice'
            correct: false
          - text: 'Nel file header, anche se non è stato modificato'
            correct: false
      - question: 'Che cosa indica un errore di compilazione?'
        options:
          - text: 'Il sorgente viola una regola che il compilatore deve controllare prima dell’esecuzione'
            correct: true
          - text: 'Il programma ha già completato tutte le vendite'
            correct: false
          - text: 'Il monitor non è abbastanza luminoso'
            correct: false
      - question: 'Perché una riga indicata dal compilatore non è sempre la vera origine dell’errore?'
        options:
          - text: 'Un simbolo mancante nella riga precedente può confondere l’analisi della riga successiva'
            correct: true
          - text: 'Il compilatore sceglie sempre una riga casuale'
            correct: false
          - text: 'Le righe del programma non hanno alcun ordine'
            correct: false
      - question: 'Quale prova distingue meglio un errore di stampa da un errore di compilazione?'
        options:
          - text: 'Verificare se il programma arriva a essere eseguito e confrontare l’output atteso con quello reale'
            correct: true
          - text: 'Contare i caratteri del nome del file'
            correct: false
          - text: 'Cambiare il colore del terminale'
            correct: false
  modify_quiz:
    code: |
      #include <iostream>

      int main() {
          std::cout << "Ordine ricevuto\n";
          return 0;
      }
    items:
      - question: 'Quale modifica aggiunge una seconda riga mantenendo valido il programma?'
        options:
          - text: 'Inserire un secondo `std::cout` dentro `main`, prima di `return 0;`'
            correct: true
          - text: 'Inserire `std::cout` tra `#include` e `int main` senza punto e virgola'
            correct: false
          - text: 'Sostituire `return 0;` con una stringa senza virgolette'
            correct: false
      - question: 'Se scrivi `std::cout << "Totale: \n"` ma volevi `Totale:`, quale categoria descrive meglio il problema?'
        options:
          - text: 'Errore logico o di specifica: il programma funziona ma comunica un testo non desiderato'
            correct: true
          - text: 'Errore di link: il programma non può trovare il monitor'
            correct: false
          - text: 'Errore di tipo: ogni stringa con `\n` è vietata'
            correct: false
      - question: 'Dopo avere aggiunto una riga, il compilatore segnala un errore. Quale strategia riduce il tempo di ricerca?'
        options:
          - text: 'Controllare prima proprio la nuova riga e poi la riga precedente'
            correct: true
          - text: 'Modificare anche `#include`, `main` e `return` contemporaneamente'
            correct: false
          - text: 'Eseguire il programma senza ricompilarlo'
            correct: false
      - question: 'Quale modifica rende esplicito il messaggio di successo finale?'
        options:
          - text: 'Aggiungere `std::cout << "Operazione conclusa\n";` prima di `return 0;`'
            correct: true
          - text: 'Scrivere il messaggio dopo la parentesi graffa finale di `main`'
            correct: false
          - text: 'Cambiare `return 0;` in `return "Operazione conclusa";`'
            correct: false
      - question: 'Perché è utile conservare una versione che funzionava prima della modifica?'
        options:
          - text: 'Permette di confrontare il cambiamento e tornare a un punto noto'
            correct: true
          - text: 'Perché il compilatore usa il vecchio codice al posto del nuovo'
            correct: false
          - text: 'Perché una versione precedente rende inutili i test'
            correct: false
  make_instructions: >
    Crea `schermata_pos.cpp`: una schermata testuale per un punto vendita con
    almeno quattro `std::cout`, messaggi su righe separate, `return 0` e un
    commento `///` che spieghi perché il messaggio iniziale aiuta l’operatore.
  visualization:
    kind: pythontutor
    note: 'Seguire l’ordine delle istruzioni dentro main e confrontarlo con l’output.'
registro:
  argomenti: 'Classificazione degli errori di compilazione e logici; lettura dei messaggi del compilatore; procedura di debugging: riprodurre, formulare un’ipotesi, modificare una cosa alla volta e verificare. Laboratorio PRIMM su una schermata di cassa.'
  note: 'Verifica formativa sulla diagnosi di errori e sul confronto tra output atteso e reale.'
assessment:
  duration_min: 15
  total_points: 6
  versions: ['A', 'B']
  predict:
    points: 2
    context: 'Distinguere problemi di compilazione da errori logici e scegliere una strategia di debugging.'
  investigate:
    points: 2
    questions:
      - 'Quale istruzione viene eseguita per prima dentro `main`?'
      - 'Se il testo della seconda riga è sbagliato ma il programma compila, dove cercheresti per prima?'
      - 'Che cosa indica un errore di compilazione?'
      - 'Perché una riga indicata dal compilatore non è sempre la vera origine dell’errore?'
      - 'Quale prova distingue meglio un errore di stampa da un errore di compilazione?'
    typical_errors:
      - 'Confondere un errore di compilazione con un risultato logico inatteso'
      - 'Modificare molte righe senza isolare la causa'
    context: 'Leggere il flusso di main, localizzare una stringa errata e interpretare il messaggio del compilatore.'
  modify:
    points: 1
    prompt: 'Aggiungi due messaggi alla schermata del punto vendita senza spostare `return 0;` fuori da `main`; ricompila dopo ogni modifica.'
    code: |
      #include <iostream>

      int main() {
          std::cout << "Ordine ricevuto\n";

          // aggiungi qui i due messaggi

          return 0;
      }
    typical_errors:
      - 'Inserisce le istruzioni fuori da main'
      - 'Dimentica virgolette, punto e virgola o `\n`'
    context: 'Applicare una modifica controllata e verificare il programma dopo ogni passo.'
  make:
    points: 1
    prompt: 'Crea una schermata testuale per un punto vendita con almeno quattro messaggi su righe separate, commento `///` sul perché del primo messaggio e `return 0;`.'
    must_include:
      - std::cout
      - return 0
      - '///'
    typical_errors:
      - 'Scrive output fuori da main'
      - 'Dimentica il punto e virgola'
    context: 'Scrivere un programma minimo completo e controllare autonomamente la correttezza.'
  variants:
    B:
      modify:
        prompt: 'Aggiungi due messaggi alla schermata del magazzino senza spostare `return 0;` fuori da `main`; ricompila dopo ogni modifica.'
        code: |
          #include <iostream>

          int main() {
              std::cout << "Magazzino aperto\n";

              // aggiungi qui i due messaggi

              return 0;
          }
files:
  - path: README.md
    action: create
    description: Istruzioni per svolgere la consegna PRIMM
    template_content: |
      # Il detective del codice

      Lavora nell'ordine Predict → Run → Investigate → Modify → Make.
      Durante il debugging modifica una sola cosa alla volta e conserva una versione funzionante.
  - path: student_work/predict/answers.md
    action: create
    phase: predict
    template_content: |
      # Predict – Errori e debugging

      Rispondi prima di compilare.

      1. Quale differenza c'è tra un errore di compilazione e uno logico?
      >

      2. Perché conviene leggere il messaggio del compilatore?
      >
  - path: student_work/run/answers.md
    action: create
    phase: run
    template_content: |
      # Run – Schermata di cassa

      1. Il programma compila al primo tentativo?
      >

      2. L'output coincide con la previsione?
      >
  - path: student_work/investigate/answers.md
    action: create
    phase: investigate
    template_content: |
      # Investigate – Errori e debugging

      Usa il debugger oppure [Python Tutor C++](https://pythontutor.com/cpp.html).

      1. Quale istruzione viene eseguita per prima dentro `main`?
      >

      2. Se il testo della seconda riga è sbagliato ma il programma compila, dove cercheresti per prima?
      >

      3. Che cosa indica un errore di compilazione?
      >

      4. Perché una riga indicata dal compilatore non è sempre la vera origine dell'errore?
      >

      5. Quale prova distingue meglio un errore di stampa da un errore di compilazione?
      >
  - path: student_work/modify/schermata_modificata.cpp
    action: create
    phase: modify
    template_content: |
      #include <iostream>

      int main() {
          std::cout << "Ordine ricevuto\n";

          // aggiungi due messaggi, uno alla volta

          return 0;
      }
    validation_rules:
      min_lines: 8
      must_contain:
        - std::cout
        - return 0
  - path: student_work/make/schermata_pos.cpp
    action: create
    phase: make
    template_content: |
      #include <iostream>

      int main() {
          /// TODO: spiega perché il messaggio iniziale aiuta l'operatore.
          // TODO: quattro std::cout per la schermata del punto vendita
          return 0;
      }
    validation_rules:
      min_lines: 9
      must_contain:
        - std::cout
        - return 0
        - '///'
---
## 💬 Il detective del codice: errori e debugging

> "Gli errori sono inevitabili. Imparare a gestirli è parte della programmazione."

Tra il primo messaggio a video e i dati che userai nel prossimo capitolo c'è
una competenza essenziale: capire che cosa non funziona, invece di cambiare
codice alla cieca. Un errore non è una bocciatura: è un indizio prodotto dal
compilatore o dal comportamento del programma.

> 💡 **Metafora:** Immagina un detective che controlla una ricevuta.
> Il compilatore è il collega che verifica le regole formali prima di aprire
> la cassa; il programma in esecuzione è la prova sul campo; il debugging è
> il metodo con cui cerchi un indizio alla volta fino a trovare la causa.

**In questa lezione non** introduciamo variabili, input da tastiera o
decisioni: impariamo a riconoscere e correggere problemi nel programma minimo.

---

### 🎯 Obiettivo di questo chunk

Alla fine di questa lezione sei in grado di:

- distinguere un errore di compilazione da un risultato logico inatteso;
- leggere il messaggio del compilatore e controllare la zona indicata;
- applicare il ciclo riproduci → ipotizza → modifica una cosa → verifica.

---

### ⚙️ Prima del laboratorio: tre indizi diversi

| Tipo di problema | Quando lo noti | Esempio |
| :--- | :--- | :--- |
| Errore di compilazione | Prima dell'esecuzione | manca `;` oppure `"` |
| Errore di esecuzione | Mentre il programma gira | il programma si interrompe inaspettatamente |
| Errore logico | Dopo aver confrontato il risultato con l'obiettivo | stampa un messaggio sbagliato |

Il compilatore controlla la grammatica del codice. Non può sapere se la frase
che hai scritto è quella giusta per l'azienda: questo richiede una verifica del
risultato e della specifica.

---

### 🧭 Prima del laboratorio: una procedura ripetibile

Quando qualcosa non va, non affidarti alla fortuna:

1. **Riproduci** il problema: esegui di nuovo lo stesso codice.
2. **Leggi** il messaggio e la riga indicata.
3. **Ipotizza** una causa concreta.
4. **Modifica** una sola cosa.
5. **Verifica** compilando ed eseguendo di nuovo.

Se il problema resta, hai un nuovo indizio. Se scompare, sai quale modifica ha
avuto effetto.

---

### 🔬 Laboratorio PRIMM: la schermata della cassa

#### 1. PREDICT (Prevedi)

[[ predict_block() ]]

#### 2. RUN (Esegui)

Digita a mano il programma e confronta l'output con la previsione.

```cpp
/**
 * @file schermata_cassa.cpp
 * @brief Mostra una schermata iniziale per l'operatore di cassa.
 */
#include <iostream>

/**
 * @brief Presenta lo stato iniziale del punto vendita.
 * @return int Codice di uscita: 0 indica terminazione corretta.
 */
int main() {
    /// Il primo messaggio orienta l'operatore prima dell'apertura.
    std::cout << "Cassa pronta\n";
    /// Il secondo messaggio conferma che il dispositivo è disponibile.
    std::cout << "Scanner collegato\n";
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Indaga)

[[ investigate_block() ]]

La tabella mostra il flusso normale. Se compare un errore di compilazione, il
programma non arriva alla prima riga di output.

| Passo | Istruzione | Effetto osservabile |
| :---: | :--- | :--- |
| 1 | entra in `main` | il programma comincia |
| 2 | primo `std::cout` | appare `Cassa pronta` |
| 3 | secondo `std::cout` | appare `Scanner collegato` |
| 4 | `return 0;` | il programma termina con successo |

Apri il codice su [Python Tutor C++](https://pythontutor.com/cpp.html) e
segui l'ordine delle istruzioni. Il debugger non indovina la correzione:
serve a osservare il programma mentre tu formuli un'ipotesi.

Un messaggio come:

```text
error: expected ';' before 'return'
```

significa che il compilatore ha incontrato `return` mentre si aspettava la
chiusura dell'istruzione precedente. Controlla prima la riga sopra quella
indicata: spesso lì manca il `;`.

#### 4. MODIFY (Modifica)

[[ modify_block() ]]

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>

int main() {
    std::cout << "Ordine ricevuto\n";

    // aggiungi qui un messaggio alla volta

    return 0;
}
```

</details>

**Modifica A — conferma l'operazione**
Aggiungi `std::cout << "Pagamento verificato\n";` prima di `return 0;`.
Compila ed esegui.

**Modifica B — crea un errore intenzionale**
Togli il punto e virgola dalla nuova riga. Leggi il messaggio del compilatore,
controlla la riga indicata e poi ripristina il `;`.

**Modifica C — correggi un errore logico**
Cambia solo il testo della seconda riga in
`"Scontrino pronto\n"`. Se il programma compila ma il testo non è quello
richiesto, il problema era nella specifica o nella stringa, non nella sintassi.

#### 5. MAKE (Crea)

**Scenario aziendale:** prepara la schermata iniziale di un punto vendita.

**Requisiti**:

1. Il file si chiama `schermata_pos.cpp`.
2. Usa almeno quattro istruzioni `std::cout`.
3. Ogni messaggio deve terminare con `\n` e apparire su una riga separata.
4. Inserisci un commento `///` che spieghi perché il primo messaggio aiuta l'operatore.
5. Mantieni `return 0;` dentro `main`.
6. Se compare un errore, applica la procedura riproduci → leggi → ipotizza → modifica → verifica.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>

int main() {
    /// TODO: spiega perché il messaggio iniziale aiuta l'operatore.
    // TODO: quattro std::cout per la schermata del punto vendita
    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

- Un errore di compilazione blocca l'esecuzione; un errore logico produce un risultato sbagliato.
- Il messaggio del compilatore è un indizio: controlla la riga indicata e quella precedente.
- Durante il debugging modifica una sola cosa alla volta.
- Dopo ogni correzione ricompila ed esegui di nuovo.
- Un programma che compila non è automaticamente un programma corretto: confronta l'output con l'obiettivo.

---

### ➡️ Prossimo chunk

Ora sai correggere gli indizi più comuni senza cambiare codice alla cieca.
Nel prossimo capitolo darai un nome ai dati del programma con variabili,
costanti e tipi: gli strumenti che servono per costruire una scheda articolo.

<!--#
  Checklist autore / LLM
  [x] Un solo obiettivo osservabile
  [x] Metafora esplicita con scenario aziendale
  [x] predict_quiz.items ~5 concettuali
  [x] investigate_quiz.items ~5 su flusso e diagnosi
  [x] modify_quiz.items ~5 su modifiche controllate
  [x] Macro PRIMM nel corpo
  [x] Run con @LIA.cpp
  [x] Make con requisiti e scaffold
  [x] Commenti /// usati per il perché
  [ ] validate da eseguire
#-->
