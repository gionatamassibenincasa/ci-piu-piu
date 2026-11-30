<!--
author:               Gionata Massi
email:                gionata.massi@savoiabenicasa.it
version:              2026-11-20
language:             it
narrator:             IT Italian Male
comment:              Appunti delle lezioni di Informatica - Classi terze ITE SIA - Anno Scolastico 26/27
import:               https://raw.githubusercontent.com/LiaScript/CodeRunner/master/README.md
import:               https://raw.githubusercontent.com/liascript-templates/plantUML/master/README.md
import:               https://raw.githubusercontent.com/gionata/PythonTutor/main/README.md
-->
[← Prec.](https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/lessons/03_ciao-mondo-01.md) · [Indice](https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/lessons/index.md) · [Corso](https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/README.md) · [Succ. →](https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/lessons/05_variabili-tipi-01.md)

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

```cpp
#include <iostream>

int main() {
    std::cout << "Cassa pronta\n";
    return 0;
}
```

**Domanda 1**

Se manca il punto e virgola dopo `std::cout << "Cassa pronta\n"`, quando compare il problema?

[( )] Solo dopo aver registrato una vendita
[(X)] Durante la compilazione, prima che il programma possa partire
[( )] Mai: il compilatore aggiunge automaticamente il punto e virgola

**Domanda 2**

Qual è il primo passo più utile quando il compilatore segnala un errore?

[( )] Cancellare tutto il programma e ricominciare senza leggere
[(X)] Leggere il messaggio e controllare la riga indicata e quelle immediatamente precedenti
[( )] Cambiare molte righe a caso finché il messaggio scompare

**Domanda 3**

Un programma compila ma stampa `Cassa pronta` due volte. Che tipo di problema osservi?

[( )] Un errore di sintassi: manca sempre una parentesi
[(X)] Un errore logico: il programma esegue istruzioni valide ma il risultato non è quello voluto
[( )] Un errore del sistema operativo che impedisce la compilazione

**Domanda 4**

Perché conviene modificare una sola cosa alla volta durante il debugging?

[( )] Perché il terminale può eseguire un solo carattere alla volta
[( )] Perché C++ permette una sola modifica per programma
[(X)] Per collegare con chiarezza ogni cambiamento al suo effetto

**Domanda 5**

Quale comportamento è più professionale davanti a un errore?

[( )] Ignorarlo se il programma sembra partire una volta
[( )] Nasconderlo con commenti senza capire perché è comparso
[(X)] Riprodurlo, formulare un’ipotesi, fare una piccola modifica e verificare di nuovo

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

```cpp
#include <iostream>

int main() {
    std::cout << "Ordine ricevuto\n";
    std::cout << "Etichetta stampata\n";
    return 0;
}
```

**Domanda 1**

Quale istruzione viene eseguita per prima dentro `main`?

[(X)] La stampa di `Ordine ricevuto`
[( )] `return 0`, perché ogni funzione termina prima di iniziare
[( )] La stampa di `Etichetta stampata`

**Domanda 2**

Se il testo della seconda riga è sbagliato ma il programma compila, dove cercheresti per prima?

[( )] Nel file header, anche se non è stato modificato
[(X)] Nella stringa della seconda istruzione `std::cout`
[( )] Nel sistema operativo, senza guardare il codice

**Domanda 3**

Che cosa indica un errore di compilazione?

[(X)] Il sorgente viola una regola che il compilatore deve controllare prima dell’esecuzione
[( )] Il programma ha già completato tutte le vendite
[( )] Il monitor non è abbastanza luminoso

**Domanda 4**

Perché una riga indicata dal compilatore non è sempre la vera origine dell’errore?

[(X)] Un simbolo mancante nella riga precedente può confondere l’analisi della riga successiva
[( )] Il compilatore sceglie sempre una riga casuale
[( )] Le righe del programma non hanno alcun ordine

**Domanda 5**

Quale prova distingue meglio un errore di stampa da un errore di compilazione?

[( )] Cambiare il colore del terminale
[(X)] Verificare se il programma arriva a essere eseguito e confrontare l’output atteso con quello reale
[( )] Contare i caratteri del nome del file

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

```cpp
#include <iostream>

int main() {
    std::cout << "Ordine ricevuto\n";
    return 0;
}
```

**Domanda 1**

Quale modifica aggiunge una seconda riga mantenendo valido il programma?

[( )] Sostituire `return 0;` con una stringa senza virgolette
[(X)] Inserire un secondo `std::cout` dentro `main`, prima di `return 0;`
[( )] Inserire `std::cout` tra `#include` e `int main` senza punto e virgola

**Domanda 2**

Se scrivi `std::cout << "Totale: \n"` ma volevi `Totale:`, quale categoria descrive meglio il problema?

[( )] Errore di link: il programma non può trovare il monitor
[( )] Errore di tipo: ogni stringa con `\n` è vietata
[(X)] Errore logico o di specifica: il programma funziona ma comunica un testo non desiderato

**Domanda 3**

Dopo avere aggiunto una riga, il compilatore segnala un errore. Quale strategia riduce il tempo di ricerca?

[(X)] Controllare prima proprio la nuova riga e poi la riga precedente
[( )] Eseguire il programma senza ricompilarlo
[( )] Modificare anche `#include`, `main` e `return` contemporaneamente

**Domanda 4**

Quale modifica rende esplicito il messaggio di successo finale?

[(X)] Aggiungere `std::cout << "Operazione conclusa\n";` prima di `return 0;`
[( )] Cambiare `return 0;` in `return "Operazione conclusa";`
[( )] Scrivere il messaggio dopo la parentesi graffa finale di `main`

**Domanda 5**

Perché è utile conservare una versione che funzionava prima della modifica?

[( )] Perché una versione precedente rende inutili i test
[( )] Perché il compilatore usa il vecchio codice al posto del nuovo
[(X)] Permette di confrontare il cambiamento e tornare a un punto noto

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

---

# Navigazione

Continua da qui:

- <a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/lessons/index.md">Indice delle lezioni</a>
- <a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/lessons/03_ciao-mondo-01.md">Lezione precedente (3 — Il Primo Dialogo con la Macchina: std::cout e il programma minimo)</a>
- <a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/lessons/05_variabili-tipi-01.md">Lezione successiva (5 — Gli sportelli della memoria: variabili, costanti e tipi)</a>
