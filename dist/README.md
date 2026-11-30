<!--
author:   Gionata Massi
email:    gionata.massi@savoiabenicasa.it
version:  2026-11-12
language: it
narrator: IT Italian Male
comment:  Appunti delle lezioni di Informatica - Classi terze ITE SIA - Anno Scolastico 26/27
          Alcune frasi sono tratte da: Bjarne Stroustrup - Programming Principles and Practice Using C++
import:   https://raw.githubusercontent.com/LiaScript/CodeRunner/master/README.md
import:   https://raw.githubusercontent.com/liascript-templates/plantUML/master/README.md
-->

# 🚀 C++ - AS 2026-27 - 3ze SIA

> "Programmare è capire."
> — *Kristen Nygaard*

Benvenuto nel corso! Questo non è un semplice libro di testo: è un **laboratorio interattivo**.  
Se non vedi le animazioni o i blocchi di codice eseguibili, assicurati di visualizzare questa pagina su LiaScript:

🔗 [Apri il corso su LiaScript](https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/refs/heads/main/dist/README.md)
🔗 [Apri l'indice delle attività](https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/refs/heads/main/dist/lessons/index.md)

---


## 🧭 Guida allo Studio: come imparare a programmare

> [...] il calcolatore era (ed è ancora) un nuovo e meraviglioso concetto *filosofico*
> e matematico. Il calcolatore è ancora più rivoluzionario come idea che come
> congegno pratico che modifica la società -- e tutti sappiamo quanto abbia
> cambiato la nostra vita.
> Perché lo dico? Perché il calcolatore cambia l'epistemologia, modifica il
> significato del verbo «comprendere».
> A mio giudizio, si capisce qualcosa solo se si è capaci -- noi, non altri! --
> di scriverne il programma.
> Altrimenti non si ha una vera comprensione, si *crede* soltanto di capire.
> -- Gregory Chaitin, *Alla ricerca di Omega*, Adelphi Edizioni

Imparare a programmare non significa memorizzare comandi a memoria: significa sviluppare un **metodo di lavoro mentale**.

Questa guida raccoglie due strumenti metodologici complementari pensati per accompagnarti lungo tutto il corso:

1. **La visione d'insieme:** come studiare e assimilare i contenuti di ogni capitolo (metodo di lettura tecnica).
2. **Il lavoro pratico:** come affrontare ogni singolo programma ed esercizio di codice (metodo PRIMM).

---

### 🎯 Obiettivo

Alla fine della guida sai pianificare lo studio di un capitolo e affrontare un
programma seguendo il ciclo PRIMM.

---

### 📖 Consigli per ottenere il massimo da un testo tecnico

> 💡 *Traduzione e adattamento per la classe del saggio di Sebastian Raschka: [How to Read Technical Books](https://sebastianraschka.com/blog/2025/reading-books.html).*

Ti suggeriamo vivamente di affrontare il materiale **in ordine**, poiché ogni capitolo costruisce sulle basi di quello precedente. Per ogni capitolo, ti raccomandiamo di seguire questi 5 passaggi:

#### 1. Prima lettura (offline e panoramica)

- Leggi il capitolo dall'inizio alla fine **senza ancora scrivere codice**. L'obiettivo è ottenere una visione d'insieme del quadro generale.
- Se possibile, leggi lontano dalle distrazioni del computer (una copia stampata o uno schermo senza notifiche, browser o social).
- Mantieni questa sessione breve e mirata (circa **20 minuti**): non bloccarti sui dettagli e non fare ricerche esterne adesso. Annota o evidenzia semplicemente i punti che ti incuriosiscono o ti sembrano confusi.

#### 2. Seconda lettura (con il codice tra le mani)

- Rileggi il capitolo, ma questa volta **digita ed esegui il codice**.
- **Regola d'oro:** riscrivere il codice a mano richiede più tempo rispetto al fare copia-incolla, ma costringe la mente a riflettere su ogni singola istruzione, sintassi e punteggiatura.
- Se ottieni un risultato inatteso o un errore del compilatore, cerca di capirne il motivo. Se dopo averci riflettuto non trovi la causa, confrontati con i compagni o chiedi al docente.

#### 3. Esercizi (mettersi alla prova)

- Dopo aver digitato e compreso il codice base, affronta gli esercizi proposti.
- Gli esercizi servono a consolidare la comprensione in modo guidato.
- Se un esercizio ti sembra troppo difficile, consulta i suggerimenti o la soluzione, ma **solo dopo aver fatto un tentativo serio**.

#### 4. Revisione delle note e approfondimenti

- Torna alle parti che avevi annotato o evidenziato durante le prime due letture: ci sono ancora dubbi irrisolti?
- Questo è il momento perfetto per consultare la documentazione, approfondire o chiedere chiarimenti in classe.
- Riporta sul tuo quaderno (o nella tua app di note) le intuizioni più importanti, gli schemi o i frammenti di codice riutilizzabili.

#### 5. Applicare le idee in un progetto personale

- I passaggi precedenti servono ad assorbire la conoscenza. Ora prova a chiederti: *"Come posso usare questo concetto in un progetto mio?"*
- Costruisci un piccolo programma partendo dagli esempi del capitolo. A volte basta una piccola idea per consolidare una grande competenza!

> 💬 **Considerazioni aggiuntive:**  
> Questo approccio non è scolpito nella pietra: se un argomento ti è già del tutto familiare, puoi velocizzare la lettura per dedicare più tempo ai concetti nuovi. Nei capitoli puramente concettuali, concentrati sulla comprensione logica senza forzare la scrittura di codice.

---

### 🔬 Il Metodo PRIMM: Come affrontare ogni programma

> 💡 *Adattato dalle linee guida pedagogiche di [primmportal.com](https://primmportal.com/).*

Ogni volta che incontri un programma nel libro di testo, negli appunti o durante le lezioni in laboratorio, non limitarti a guardarlo passivamente. Segui rigorosamente queste 5 tappe:

```
[ 1. Predict ]  ──►  [ 2. Run ]  ──►  [ 3. Investigate ]  ──►  [ 4. Modify ]  ──►  [ 5. Make ]
 (Prevedi & Traccia)  (Digita a mano)    (Debug & Memoria)     (Piccoli cambi)   (Crea da zero)
```

#### Prima del Predict: orientati

- Leggi la teoria che presenta parole, struttura e regole indispensabili.
- Non cercare ancora la risposta del quiz: prepara soltanto gli strumenti per ragionare sul codice.

#### 1. PREDICT (Prevedi)

- Prima di eseguire il programma, esamina attentamente il codice sorgente e **ipotizza cosa farà**.
- Se il codice contiene condizioni, cicli o variabili che cambiano, costruisci sul quaderno una **tabella di traccia** (colonne con i valori assunti dalle variabili passo dopo passo).

#### 2. RUN (Esegui)

- Copia il programma nel tuo ambiente di sviluppo (VS Code o un IDE online).
- **Attenzione:** **non fare copia e incolla!** Digitare il codice parola per parola è indispensabile per memorizzare la sintassi e accorgersi dei dettagli.
- Esegui il programma e confronta l'output ottenuto con la previsione che avevi fatto al passo 1.

#### 3. INVESTIGATE (Indaga)

- Quando il programma usa variabili o memoria, copialo su [Python Tutor (C++ Visualizer)](https://pythontutor.com/cpp.html) ed eseguilo **passo dopo passo**.
- Osserva come evolve lo stato della memoria e confrontalo con la tabella di traccia.

#### 4. MODIFY (Modifica)

- Modifica il codice sorgente procedendo a piccoli passi, per fare tuo il programma:
  - *Esempio 1:* se il programma usa valori prefissati (hardcoded), modificalo per chiedere i dati all'utente tramite istruzioni di input (`std::cin`).
  - *Esempio 2:* se usa numeri interi (`int`), prova a convertirli in numeri a virgola mobile (`double`) o viceversa, osservando come cambia il comportamento della divisione.
- Più modifichi il codice con cognizione di causa, più ne diventi padrone.

#### 5. MAKE (Crea)

- Scrivi un **nuovo programma autonomo** partendo da zero.
- Puoi prendere in prestito frammenti o strutture logiche dal programma appena studiato, applicandoli per risolvere un problema diverso o per realizzare una funzione nuova.
- Questo è il momento in cui passi da "lettore di codice" a "creatore di software".

---

### 📝 Riepilogo tascabile

- Prima leggi il contesto, l'obiettivo e la teoria: poi fai una previsione.
- Digita il codice a mano, senza *copia-e-incolla*, e confronta sempre output e Predict.
- Usa una tabella di traccia e [Python Tutor](https://pythontutor.com/cpp.html#mode=edit) quando cambiano variabili o memoria.
- Modifica poco alla volta; nel Make riusa l'idea in uno scenario nuovo.

---

### ➡️ Da dove si comincia

Prima di scrivere programmi, allestiamo l’**officina**: editor, compilatore e debugger.  
È una sessione di laboratorio, non una lettura di 20 minuti: senza utensili collaudati il resto del corso non parte.

## 🛠️ Prepara la tua Officina di Sviluppo: VS Code, MSYS2 e MinGW-w64

> "I programmi sono fatti per essere letti dagli esseri umani e solo incidentalmente per essere eseguiti dai computer."
> -- Donald Knuth

Questo non è un capitolo da leggere in 20 minuti.  
È una **sessione di laboratorio**: allestire l’officina richiede tempo, pazienza e qualche tentativo. In classe può occupare un’ora intera (o più, se qualcuno ha imprevisti). Non correre.

Alla fine di questa sessione avrai:

- Visual Studio Code configurato come banco di lavoro;
- l'estensione C/C++ installata e riconosciuta;
- il compilatore **g++** e il debugger **gdb** disponibili nel PATH;
- un programma minimo compilato, eseguito e fermato su un breakpoint.

> 💡 **Metafora:**  
>
> - **VS Code** = il tuo banco di lavoro (dove organizzi i pezzi e lavori)  
> - **Estensione C/C++** = le lampade e gli utensili specifici per il C++  
> - **MSYS2 + MinGW-w64** = il magazzino di pezzi di ricambio e il banco prove  
> - **PATH** = l’etichetta che dice a Windows “i tuoi utensili sono in *questo* cassetto”  
> - **Compilatore (g++)** = l’operaio che traduce il progetto in un pezzo finito (l’eseguibile)  
> - **Debugger (gdb)** = il tecnico che ti fa vedere cosa succede *dentro* il pezzo mentre funziona

---

**In questa sessione non** studiamo ancora la sintassi dei costrutti C++, la
catena di compilazione né la correzione degli algoritmi. Il risultato è avere
un ambiente verificato e un flusso di lavoro pronto per il laboratorio.

---

### 🎯 Obiettivi di questa sessione

Alla fine sei in grado di:

- installare e verificare VS Code, MSYS2, MinGW-w64, `g++` e `gdb`;
- configurare il PATH di Windows e leggere gli errori quando il terminale non trova un comando;
- compilare ed eseguire `prova.cpp` da terminale;
- avviare il debug in VS Code e fermare il programma su un breakpoint.

---

### ⚠️ Prima di iniziare — casi particolari

**Se sei in laboratorio a scuola** e i computer hanno già VS Code + MinGW installati:  
salta i passi di installazione e vai direttamente al **Passo 6** (programma di prova). Chiedi al docente il percorso corretto se `g++` non viene riconosciuto.

**Se a casa non hai diritti di amministratore** o l’antivirus / le policy bloccano l’installazione:

1. Prova comunque i passi (molte operazioni non richiedono admin).
2. Se fallisci, usa temporaneamente un compilatore online (es. [Online CPPC](https://www.online-cpp.com/) o [Online GDB](https://www.onlinegdb.com/)) per seguire le lezioni successive.
3. Segnala il problema al docente: troveremo una soluzione (immagine di laboratorio, chiavetta, ecc.).

Hai bisogno di **connessione Internet** per i download iniziali.

---

### 📋 Checklist di lavoro (segui l’ordine)

Ogni passo ha un **punto di controllo**.  
Se il controllo fallisce, **fermati** e risolvi prima di proseguire.

#### Passo 1 — Crea la cartella di lavoro del corso
Apri il Prompt dei comandi e digita:

```bat
mkdir %USERPROFILE%\Documenti\Cpp-3SIA
cd %USERPROFILE%\Documenti\Cpp-3SIA
```

(Se preferisci un altro percorso, va bene: l’importante è averne uno dedicato e ricordartelo.)

**Controllo:** il comando `cd` ti porta dentro la cartella senza errori.

#### Passo 2 — Installa Visual Studio Code
1. Vai su [https://code.visualstudio.com/](https://code.visualstudio.com/) e scarica la versione per Windows.
2. Esegui l’installer. Accetta le opzioni consigliate (in particolare “Aggiungi a PATH” se proposta).
3. Avvia VS Code almeno una volta.

**Controllo:** vedi la schermata di benvenuto di VS Code.

#### Passo 3 — Installa l’estensione C/C++
1. In VS Code apri la vista Extensions (`Ctrl+Shift+X`).
2. Cerca `C++` e installa l’estensione ufficiale **C/C++** di Microsoft (`ms-vscode.cpptools`).
3. (Consigliato) Installa anche **C/C++ Extension Pack**.

**Controllo:** nell’elenco delle estensioni installate compare “C/C++”.

#### Passo 4 — Installa MSYS2
1. Scarica l’installer più recente da [https://www.msys2.org/](https://www.msys2.org/).
2. Esegui l’installer. Lascia il percorso predefinito `C:\msys64` se non hai motivi particolari per cambiarlo.
3. Alla fine seleziona **Run MSYS2 now** e premi Finish. Si apre un terminale MSYS2.

**Controllo:** hai una finestra di terminale MSYS2 aperta.

#### Passo 5 — Installa la toolchain MinGW-w64 (ucrt)
Nel terminale MSYS2 digita **esattamente**:

```bash
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
```

- Premi `Invio` per accettare il numero predefinito di pacchetti.
- Digita `Y` e premi `Invio` quando chiede conferma.
- Attendi la fine (può richiedere diversi minuti).

**Controllo:** il comando termina senza messaggi di errore in rosso.

#### Passo 6 — Aggiungi MinGW al PATH di Windows (il punto più delicato)
1. Nella barra di ricerca di Windows digita:  
   **“Modifica le variabili di ambiente per l’account”** e aprilo.
2. Nella sezione **Variabili utente** seleziona la riga `Path` → clicca **Modifica**.
3. Clicca **Nuovo** e scrivi (o incolla):
   ```
   C:\msys64\ucrt64\bin
   ```
   (Se hai installato MSYS2 altrove, adatta il percorso.)
4. Premi **OK** su tutte le finestre.
5. **Chiudi completamente** ogni Prompt dei comandi o PowerShell già aperti.  
   Il PATH viene letto solo all’avvio del terminale.

**Controllo (fondamentale):** apri un **nuovo** Prompt dei comandi e digita:

```bat
g++ --version
gdb --version
```

Devi vedere le versioni. Se compare “non è riconosciuto come comando…” il PATH non è ancora corretto: ricontrolla il percorso e riavvia il terminale.

#### Passo 7 — Primo programma di prova

Crea il file `prova.cpp` nella cartella del corso (`Documenti\Cpp-3SIA`) con questo contenuto:

```cpp
#include <iostream>

int main() {
    std::cout << "Ambiente C++ pronto!\n";
    return 0;
}
```

##### 1. Prevedi
Prima di compilare, rispondi:

Cosa pensi che succeda quando eseguirai il programma?

[( )] Comparirà una finestra grafica con un messaggio
[(X)] Nel terminale apparirà la scritta "Ambiente C++ pronto!"
[( )] Il computer si riavvierà
[( )] Comparirà un errore perché manca qualcosa

##### 2. Esegui da terminale
Nel Prompt dei comandi (sempre dentro la cartella del progetto):

```bat
g++ prova.cpp -o prova.exe
prova.exe
```

**Controllo:** deve comparire esattamente `Ambiente C++ pronto!`.

##### 3. Modifica
Cambia il messaggio stampato (es. metti il tuo nome o la tua classe) e ricompila.  
Verifica che la nuova frase appaia correttamente. Puoi usare il bottone "Esegui" sotto la finestra del codice sorgente per eseguire il codice.

```cpp
#include <iostream>

int main() {
    std::cout << "Ambiente C++ pronto!\n";
    return 0;
}
```
@LIA.cpp

---

### ▶️ Esecuzione e Debug da Visual Studio Code

Ora che il compilatore funziona da terminale, usiamo il banco di lavoro completo.

1. Dalla cartella del progetto digita:
   ```bat
   code .
   ```
   (Si apre VS Code con la cartella già caricata.)

2. Apri il file `prova.cpp`.

3. **Esecuzione semplice**  
   - Clicca il pulsante **Run** (play) in alto a destra,  
     oppure premi `Ctrl+F5`.  
   - La prima volta ti chiederà il compilatore: scegli **C/C++: g++.exe build and debug active file** (o simile).  
   - VS Code creerà automaticamente i file di configurazione nella cartella `.vscode`.

4. **Debug (il vero potere del banco di lavoro)**  
   - Clicca nel margine sinistro accanto a una riga di codice per mettere un **breakpoint** (pallino rosso).  
   - Premi `F5` (o scegli “Debug C/C++ File”).  
   - L’esecuzione si ferma sul breakpoint.  
   - A sinistra vedi le variabili, il call stack e i controlli per andare avanti passo-passo (`F10` = Step Over, `F11` = Step Into).

**Controllo finale:** riesci a far fermare il programma su un breakpoint e a vedere le variabili.  
Se sì, l’officina è completamente operativa.

> 🔗 Guida ufficiale di riferimento:  
> [Using GCC with MinGW – Visual Studio Code](https://code.visualstudio.com/docs/cpp/config-mingw)

---

### 🔬 Cosa abbiamo costruito?

| Componente              | Ruolo nella “officina”                          | Come si verifica              |
|-------------------------|--------------------------------------------------|-------------------------------|
| Cartella del corso      | Il tuo laboratorio personale                     | `cd` nella cartella           |
| VS Code                 | Banco di lavoro                                  | `code .`                      |
| Estensione C/C++        | Utensili specializzati + IntelliSense            | Extensions view               |
| MSYS2 + MinGW-w64       | Compilatore `g++` e debugger `gdb`               | `g++ --version`               |
| Variabile PATH          | Dice a Windows dove sono gli utensili            | `where g++`                   |
| `prova.cpp`             | Primo pezzo prodotto e collaudato                | Compila ed esegue             |
| Breakpoint + F5         | Ispezione interna del programma in esecuzione    | Il programma si ferma         |

---

### 📝 Riepilogo tascabile
- [ ] Questa è una **sessione di laboratorio**, non una lettura veloce.
- [ ] Senza compilatore non esiste programma eseguibile.
- [ ] Il PATH contiene `C:\msys64\ucrt64\bin` e va verificato in un **nuovo** terminale.
- [ ] `g++` traduce il codice sorgente in eseguibile; `gdb` permette il debug.
- [ ] `prova.cpp` compila, stampa il messaggio atteso e si ferma su un breakpoint.
- [ ] Il terminale resta utile anche quando VS Code o l'estensione non trovano il toolchain.

---

### ⚠️ Problemi frequenti e soluzioni rapide

| Sintomo                                      | Causa più probabile                          | Cosa fare                                              |
|----------------------------------------------|----------------------------------------------|--------------------------------------------------------|
| `g++` non è riconosciuto                     | PATH non aggiornato o terminale vecchio      | Chiudi **tutti** i terminali, ricontrolla Path, riapri |
| `pacman` non trova i pacchetti               | Connessione o mirror MSYS2                   | `pacman -Syu` e riprova più tardi                      |
| VS Code non trova il compilatore             | Estensione assente o PATH non visto          | Reinstalla estensione C/C++ e riavvia VS Code          |
| Messaggio su `miDebuggerPath`                | manca gdb                                    | Reinstalla il gruppo toolchain da MSYS2                |
| Antivirus blocca `g++.exe` o `ridotto.exe`   | Falso positivo                               | Aggiungi un’eccezione per la cartella del corso        |
| Non hai diritti di amministratore            | Policy di scuola o account limitato          | Usa il laboratorio o un compilatore online temporaneo  |

---

### ➡️ Prossimo passo nel percorso

Ora che l'officina è allestita e collaudata, nel prossimo capitolo del
percorso Fondamenti, `02_il_motore_sotto_il_cofano`, seguirai la trasformazione
da sorgente C++ a eseguibile: pre-elaborazione, compilazione, assemblaggio e
linking.


## ⚙️ Il motore sotto il cofano: dalla sorgente all'eseguibile

> "La programmazione è l'arte di esprimere soluzioni ai problemi in modo che un computer possa eseguirle."
>
> -- Bjarne Stroustrup

Hai appena allestito l'officina con VS Code e `g++`. Ora apri il cofano: quando
premi il pulsante di compilazione, il file che scrivi non diventa subito un
programma. Attraversa più stazioni, proprio come un ordine che passa da
controllo, preparazione e spedizione.

> 💡 **Metafora:** Immagina una catena di montaggio aziendale. Il file `.cpp` è
> il progetto dell'ordine; pre-elaboratore, compilatore, assemblatore e linker
> sono reparti specializzati; il file `.exe` è il prodotto finito pronto per il
> cliente. Se un reparto trova un problema, la catena si ferma e ricevi un
> messaggio d'errore.

**In questa lezione non** correggiamo ancora gli errori del sorgente né
entriamo in dettagli sul linguaggio Assembly. Osserviamo la catena di
compilazione e il codice di uscita restituito da `main`.

---

### 🎯 Obiettivo di questo chunk

Alla fine di questa lezione sei in grado di:

- seguire il percorso di un programma C++ dal file `.cpp` all'eseguibile,
  riconoscere il ruolo dei file intermedi creati da `g++ -save-temps`.
- distinguere pre-elaborazione, compilazione, assemblaggio e linking;
- spiegare perché `return N;` comunica un codice al sistema operativo senza
  stampare `N` a video.

---

### ⚙️ Prima del laboratorio: le stazioni essenziali

| Stazione | Che cosa trasforma | File tipico |
| :--- | :--- | :--- |
| Pre-elaboratore | Espande le direttive `#include` e prepara il sorgente | `.ii` |
| Compilatore | Traduce il C++ in Assembly | `.s` |
| Assemblatore | Traduce l'Assembly in codice oggetto | `.o` |
| Linker | Collega codice oggetto, librerie e codice di avvio | `.exe` |

Il comando che useremo è:

```bat
g++ -save-temps -O0 -fverbose-asm ridotto.cpp -o ridotto.exe
```

| Opzione | Effetto pratico |
| :--- | :--- |
| `-save-temps` | Conserva i file intermedi invece di eliminarli |
| `-O0` | Riduce le ottimizzazioni: l'Assembly è più facile da leggere |
| `-fverbose-asm` | Aggiunge indicazioni utili per collegare Assembly e C++ |
| `-o ridotto.exe` | Sceglie il nome dell'eseguibile finale |

---

### 🧭 Prima del laboratorio: il flusso

```text @plantUML
@startuml
skinparam monochrome true
skinparam shadowing false
skinparam defaultTextAlignment center
skinparam ArrowColor #000000
top to bottom direction

rectangle "ridotto.cpp\nsorgente" as SRC
rectangle "Pre-elaboratore\nridotto.ii" as PRE
rectangle "Compilatore\nridotto.s" as COMP
rectangle "Assemblatore\nridotto.o" as ASM
rectangle "Linker + librerie\nridotto.exe" as LINK

SRC --> PRE
PRE --> COMP
COMP --> ASM
ASM --> LINK
@enduml
```

Prima dell'esecuzione, prova a prevedere che cosa troverai nella cartella e
perché il file `.o` non può ancora essere avviato da solo.

---

### 🔬 Laboratorio PRIMM: l'ordine notturno

Un importatore di ordini deve comunicare al sistema operativo se il lavoro è
terminato correttamente. Per ora non stampa nulla: osserviamo solo la catena.

```cpp
int main() {
    return 0;
}
```

#### 1. PREDICT (Prevedi)

```cpp
g++ -save-temps -O0 ridotto.cpp -o ridotto.exe
```

**Domanda 1**

Quale risultato principale vuoi ottenere con questo comando?

[( )] Un file `.cpp` con il programma scritto automaticamente
[( )] Solo una stampa a video, senza creare file
[(X)] Un eseguibile `ridotto.exe` pronto da avviare

**Domanda 2**

Perché `-save-temps` è utile mentre studi la compilazione?

[( )] Rende il programma più veloce durante l'esecuzione
[( )] Salva automaticamente una copia del programma su Internet
[(X)] Chiede a `g++` di conservare i file temporanei intermedi

**Domanda 3**

Dopo la pre-elaborazione, quale file contiene ancora codice testuale vicino al C++?

[( )] Il file `.o`, già composto solo da testo Assembly
[( )] Il file `.exe`, che contiene il sorgente originale leggibile
[(X)] Il file `.ii`, con direttive espanse e commenti rimossi

**Domanda 4**

Quale sequenza descrive meglio il percorso verso l'eseguibile?

[(X)] `.cpp` → `.ii` → `.s` → `.o` → `.exe`
[( )] `.cpp` → `.exe` → `.ii` → `.o` → `.s`
[( )] `.cpp` → `.o` → `.ii` → `.exe` → `.s`

**Domanda 5**

Perché il linker deve intervenire anche dopo la traduzione del tuo file?

[( )] Per correggere i punti e virgola dimenticati nel C++
[( )] Per trasformare l'eseguibile di nuovo nel file sorgente
[(X)] Per collegare il codice oggetto con librerie e codice di avvio

#### 2. RUN (Esegui)

Digita il programma nel tuo editor oppure usa il bottone. Poi esegui il comando
dal terminale nella cartella del file:

```cpp
int main() {
    return 0;
}
```
@LIA.cpp

```bat
g++ -save-temps -O0 -fverbose-asm ridotto.cpp -o ridotto.exe
ridotto.exe
echo %ERRORLEVEL%
```

Con `-save-temps` dovresti trovare almeno:

- `ridotto.ii`
- `ridotto.s`
- `ridotto.o`
- `ridotto.exe`

Confronta il valore mostrato da `echo %ERRORLEVEL%` con la tua previsione.

#### 3. INVESTIGATE (Indaga)

Ora che hai eseguito il comando, rispondi alle domande sul *perché* e
sull'ordine, non soltanto sull'elenco dei file.

```cpp
int main() {
    return 0;
}
```

**Domanda 1**

Perché `ridotto.o` non è ancora l'eseguibile finale?

[(X)] È codice oggetto: può avere ancora collegamenti da risolvere con librerie e avvio
[( )] È soltanto una copia del file `.cpp` con un'altra estensione
[( )] È già l'eseguibile, ma Windows gli nasconde l'estensione

**Domanda 2**

Quale trasformazione avviene quando il compilatore produce il file `.s`?

[(X)] Il C++ viene tradotto in Assembly, un linguaggio a basso livello ancora leggibile
[( )] I file `.cpp` vengono compressi in un archivio di testo
[( )] Il programma viene eseguito e il risultato viene salvato in `.s`

**Domanda 3**

Quale ordine di osservazione è coerente con la catena di compilazione?

[( )] `.ii` e `.exe` vengono creati soltanto dopo l'esecuzione
[(X)] Prima `.ii`, poi `.s`, poi `.o`, infine `.exe`
[( )] Prima `.exe`, poi `.o`, poi `.s`, infine `.ii`

**Domanda 4**

Nel file Assembly, perché puoi trovare un'istruzione che prepara il valore `0`?

[(X)] Perché `return 0;` deve consegnare al sistema operativo un codice di uscita
[( )] Perché ogni programma deve stampare almeno uno zero
[( )] Perché `-save-temps` sostituisce ogni istruzione con il numero zero

**Domanda 5**

Se il compilatore segnala un errore di sintassi nel `.cpp`, perché la catena non arriva al linker?

[( )] Il linker lavora solo sui commenti e quindi ignora il programma
[(X)] Senza una traduzione valida non esiste un file oggetto affidabile da collegare
[( )] Il linker viene eseguito prima del compilatore e non può ripartire

| File | Che cosa contiene | Perché ti serve |
| :--- | :--- | :--- |
| `ridotto.ii` | Sorgente preparato dal pre-elaboratore | Mostra il risultato delle direttive iniziali |
| `ridotto.s` | Istruzioni Assembly testuali | Fa vedere una traduzione a basso livello |
| `ridotto.o` | Codice oggetto binario | È un pezzo compilato, ma non ancora completo |
| `ridotto.exe` | Programma eseguibile | È il prodotto finale della catena |

Apri `ridotto.s` con un editor. Cerca un'istruzione che prepara il valore
`0`: è il collegamento visibile tra `return 0;` e il codice di uscita che hai
letto con `echo %ERRORLEVEL%`.

> 🔗 **Ispezione facoltativa:** puoi incollare il programma in
> [Python Tutor C++](https://pythontutor.com/cpp.html) per seguire l'ingresso in
> `main` e l'esecuzione di `return`.

#### 4. MODIFY (Modifica)

Prima di modificare, prevedi l'effetto di una sola modifica per volta.

```cpp
int main() {
    return 0;
}
```

**Domanda 1**

Se cambi `return 0;` in `return 7;`, quale effetto vuoi verificare?

[( )] Il compilatore salta la fase di assemblaggio
[( )] Il programma stampa automaticamente il numero `7`
[(X)] Il codice di uscita del programma cambia da `0` a `7`

**Domanda 2**

Quale modifica permette di ottenere il file finale con il nome `importazione.exe`?

[(X)] Sostituire il nome dopo `-o` con `importazione.exe`
[( )] Scrivere `importazione.exe` dentro `return`
[( )] Cambiare l'estensione di `ridotto.cpp` in `.exe` prima di compilare

**Domanda 3**

Se togli `-save-temps`, quale cambiamento è più probabile?

[( )] Il programma viene trasformato direttamente in Assembly e non in `.exe`
[( )] Il C++ non può più essere compilato
[(X)] Ottieni comunque l'eseguibile, ma i file intermedi possono essere rimossi

**Domanda 4**

Quale modifica rende l'Assembly più facile da collegare al sorgente durante l'ispezione?

[(X)] Aggiungere `-fverbose-asm` al comando
[( )] Sostituire `-O0` con `return 0`
[( )] Rinominare il file `.o` in `.cpp` dopo la compilazione

**Domanda 5**

Perché conviene modificare una sola cosa alla volta nel comando o nel codice?

[( )] Perché `g++` accetta una sola modifica per ogni esecuzione
[(X)] Per collegare con chiarezza ogni effetto alla modifica che lo ha causato
[( )] Perché i file intermedi non possono contenere più di una riga cambiata

Applica ora le modifiche in ordine e ricompila ogni volta.

**Modifica A — cambia il codice di uscita**

Sostituisci `return 0;` con `return 7;`. Esegui di nuovo il programma e
controlla `echo %ERRORLEVEL%`. Cerca nel file `.s` il nuovo valore.

**Modifica B — cambia il nome del prodotto**

Ricompila con:

```bat
g++ -save-temps -O0 -fverbose-asm ridotto.cpp -o importazione.exe
```

Controlla che l'eseguibile finale si chiami `importazione.exe`.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
int main() {
    return 0;
}
```

</details>

#### 5. MAKE (Crea)

**Scenario aziendale:** un programma automatico importa gli ordini notturni.
Un altro programma deve poter leggere un codice numerico per capire l'esito.

Crea `codice_uscita.cpp` rispettando tutti i requisiti:

1. Usa solo `main`; non aggiungere ancora `#include` o `std::cout`.
2. Restituisci un codice tra `1` e `99`, diverso da `0` e `42`.
3. Inserisci un commento `///` che spieghi il significato aziendale del codice.
4. Compila con `-save-temps -O0 -fverbose-asm`.
5. Verifica lo stesso numero con `echo %ERRORLEVEL%`.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
int main() {
    /// TODO: spiega l'esito dell'importazione per il sistema che lo riceve.
    return 7;
}
```

</details>

---

### 📝 Riepilogo tascabile

- [ ] Il file `.cpp` è il progetto; il `.exe` è il prodotto eseguibile.
- [ ] Il percorso osservabile è `.cpp` → `.ii` → `.s` → `.o` → `.exe`.
- [ ] Il linker collega il codice oggetto con librerie e codice di avvio.
- [ ] `-save-temps` conserva i file intermedi per poterli ispezionare.
- [ ] `return N;` comunica un codice di uscita al sistema operativo: non stampa `N`.

---

### ➡️ Prossimo passo nel percorso

Il programma sa già comunicare un esito al sistema, ma non parla ancora con la
persona che lo usa. Il prossimo capitolo del percorso Fondamenti,
`03_ciao_mondo`, introduce il primo output testuale con `std::cout` e completa
il programma minimo con `#include <iostream>`.

## 💬 Il Primo Dialogo con la Macchina: `std::cout` e il programma minimo

> "L'unico modo per imparare un nuovo linguaggio di programmazione è scrivere programmi in quel linguaggio."
>
> -- Brian Kernighan

Questa lezione apre il **modulo Fondamenti**: impariamo a far comunicare un programma C++ con chi lo usa, in modo controllato e ripetibile. Il computer non indovina: esegue **esattamente** quello che gli scrivi, con una grammatica rigida.

In laboratorio e in verifica ti chiederemo le stesse cose in forme diverse (codice da prevedere, da modificare, da scrivere; domande sul *perché*). L'obiettivo non è memorizzare una ricetta, ma riconoscere le parti di un programma minimo e usarle con intenzione.

> 💡 **Metafora: messaggio all'operatore**
>
> - Il **programma** è la prima schermata di un piccolo gestionale: deve dire *cosa sta facendo* e *che il sistema è pronto*.
> - Il **computer** esegue le istruzioni nell'ordine scritto; se manca un pezzo obbligatorio, non "completa lui" il messaggio: segnala errore o si ferma.
> - L'**essere umano** (tu tra sei mesi, un collega, il docente) legge lo stesso codice: serve ordine e commenti per poterlo mantenere.

**In questa lezione non** introduciamo ancora variabili, input da tastiera né decisioni. Solo output testuale e struttura minima del programma.

---

### 🎯 Obiettivi di apprendimento

Alla fine di questa lezione sei in grado di:

- scrivere un programma C++ minimo con `#include <iostream>`, `main`, `std::cout` e `return 0;`;
- compilare ed eseguire il programma e riconoscere un messaggio di errore di sintassi frequente (punto e virgola, nome non dichiarato);
- spiegare, a parole tue, il ruolo di ciascuna delle quattro parti del programma minimo.

---

### 📚 Idea chiave

Un programma C++ minimo non è una frase isolata: è un messaggio con indirizzo,
inizio e fine. Leggilo per blocchi, senza cercare di memorizzare tutto subito.

| Parte | Idea pratica | Perché c'è |
| :--- | :--- | :--- |
| `#include <iostream>` | Prendi in prestito gli strumenti per parlare con lo schermo. | Senza questa libreria il compilatore non conosce `std::cout`. |
| `int main() { ... }` | Il punto d'ingresso del programma. | L'esecuzione parte sempre da qui. |
| `std::cout << "..."` | Invia un messaggio al monitor. | `std::` indica che usi uno strumento della libreria standard. |
| `return 0;` | Comunica che il lavoro è terminato bene. | Il sistema operativo riceve un esito di successo. |

Non serve ancora capire ogni dettaglio di `std::`: per ora ricordati di copiarlo
sempre insieme a `cout`.

---

### 🧭 Prima del laboratorio: come scorre l'esecuzione

Immagina l'avvio di un piccolo gestionale: il sistema apre `main`, esegue le
istruzioni dall'alto verso il basso, mostra il messaggio e poi chiude il lavoro.

| Ordine | Cosa avviene |
| :---: | :--- |
| 1 | Il sistema operativo entra in `main`. |
| 2 | `std::cout` invia i caratteri tra virgolette allo schermo. |
| 3 | `\n` sposta il cursore alla riga successiva. |
| 4 | `return 0;` conclude il programma senza errori. |

Adesso puoi fare una previsione: se cambia il testo tra virgolette, quale parte
del risultato cambierà a video?

---

### 🔬 Laboratorio PRIMM: Il Programma “Ciao, Mondo!”

Il laboratorio segue il metodo **PRIMM** (Predict → Run → Investigate → Modify → Make).
Le stesse abilità possono ripresentarsi nel compito su GitHub e in una verifica scritta: allenati a *prevedere*, *spiegare* e *modificare*, non solo a far comparire una riga a schermo.

```cpp
#include <iostream>

int main() {
    std::cout << "Ciao, Mondo!\n";

    return 0;
}
```

#### 1. PREDICT (Prevedi)

```cpp
std::cout << "Ciao, Mondo!\n";
```

**Domanda 1**

Cosa fa l’istruzione `std::cout << "Ciao, Mondo!\n";` quando viene eseguita all’interno di un programma completo?

[(X)] Scrive il testo Ciao, Mondo! sullo schermo e va a capo
[( )] Legge da tastiera la stringa Ciao, Mondo!
[( )] Compila il file sorgente in un eseguibile

**Domanda 2**

Perché questo frammento, da solo, non è un programma C++ completo?

[( )] Perché il testo non è in inglese
[( )] Perché non usa la parola chiave `program`
[(X)] Manca il punto di ingresso (`main`) e in genere le dichiarazioni necessarie (es. `#include`)

**Domanda 3**

Cosa fa il carattere speciale `\n` all’interno della stringa?

[(X)] Inserisce un’andata a capo nell’output
[( )] Termina il programma
[( )] Apre una nuova finestra del terminale

**Domanda 4**

Quale affermazione spiega meglio il ruolo di `std::` davanti a `cout`?

[( )] `std::` è obbligatorio solo in Windows
[(X)] `std::` indica il namespace della libreria standard dove si trova `cout`
[( )] `std::` converte il testo in maiuscolo

**Domanda 5**

Se togli le virgolette e scrivi `std::cout << Ciao, Mondo!\n;` (senza `"`), perché il programma non è accettabile?

[( )] Perché `cout` funziona solo con numeri
[(X)] Senza virgolette il compilatore non tratta il testo come stringa letterale
[( )] Perché `\n` non può stare fuori dalle virgolette mai

#### 2. RUN (Esegui)

Digita il codice sotto nel tuo editor oppure eseguilo con il bottone.
Confronta l'output con la previsione: la differenza, se c'è, ti dice cosa investigare.

```cpp
/**
 * @file ciao_mondo.cpp
 * @brief Il primo programma in C++ che stampa un messaggio a video.
 */
#include <iostream>

/**
 * @brief Punto di ingresso del programma.
 * @return int 0 se tutto è andato bene.
 */
int main() {
    /// Il saluto rende riconoscibile l'avvio del programma.
    std::cout << "Ciao, Mondo!\n";

    return 0; /// 0 = successo per il sistema operativo
}
```
@LIA.cpp

#### 3. INVESTIGATE (Indaga)

Dopo aver eseguito il programma, rispondi a queste domande (*perché* e *ordine*, non solo “cosa stampa”).

```cpp
#include <iostream>

int main() {
    std::cout << "Ciao, Mondo!\n";
    return 0;
}
```

**Domanda 1**

Perché serve `#include <iostream>` in questo programma?

[( )] Perché stampa da sola “Ciao, Mondo!”
[(X)] Perché dichiara gli strumenti di input/output (come `std::cout`) usati dopo
[( )] Perché avvia automaticamente la funzione `main`

**Domanda 2**

Perché ogni programma eseguibile ha bisogno di una funzione `main`?

[( )] Perché è solo un commento per il programmatore
[(X)] Perché è il punto di ingresso: da lì parte l’esecuzione
[( )] Perché sostituisce il compilatore

**Domanda 3**

Osserva l’ordine di esecuzione. Quale sequenza è corretta?

[( )] Esegue `return 0;` → poi stampa → poi entra in `main`
[( )] Stampa prima ancora di entrare in `main`
[(X)] Entra in `main` → esegue `std::cout` → esegue `return 0;`

**Domanda 4**

Cosa comunica `return 0;` al sistema operativo?

[( )] Che deve riavviare `main` da capo
[(X)] Che il programma è terminato con successo (codice di uscita 0)
[( )] Che deve stampare il numero 0 a video

**Domanda 5**

Se scrivi `cout` senza `std::`, perché compare un errore del tipo `cout was not declared in this scope`?

[(X)] Il nome `cout` non è visibile senza indicare il namespace `std` (o un using)
[( )] Perché `cout` esiste solo in Python
[( )] Perché manca il file `main.cpp`

Poi rivedi le tabelle di traccia qui sotto e confrontale con le tue risposte.


Analizziamo il codice riga per riga come detective.

| Fase | Cosa osservi a video |
| :--- | :--- |
| Il sistema operativo avvia `main` | Ancora niente: il programma è pronto a eseguire. |
| `std::cout` invia la stringa | Compare `Ciao, Mondo!` e `\n` porta il cursore alla riga successiva. |
| `return 0;` termina `main` | Nessun nuovo testo: il sistema riceve il segnale di successo. |

| Codice | Cosa fa (spiegazione brain-friendly) | A cosa serve |
| :--- | :--- | :--- |
| `#include <iostream>` | Il pre-elaboratore “incolla” qui le istruzioni necessarie per l’input/output. Senza di essa il compilatore non conosce `cout`. | È il passaporto per parlare con lo schermo (e con la tastiera). |
| `int main() { ... }` | Punto di partenza obbligatorio. Ogni programma C++ ha **esattamente una** funzione `main`. L’esecuzione inizia sempre da qui. | Senza `main` non c’è programma. |
| `std::cout << ...` | `cout` (si legge “si-out”) è il megafono del programma. `std::` è lo **spazio dei nomi**: dice “cerca `cout` nella libreria standard”. | Ti permette di scrivere testo a video. |
| `"Ciao, Mondo!\n"` | Una **stringa letterale**. `\n` è un carattere speciale che forza l’andata a capo. | Controlla esattamente cosa e come viene stampato. |
| `return 0;` | Dice al sistema operativo: “Ho finito e tutto è andato bene”. | Convenzione universale di successo. |

> 🔗 **Ispezione memoria (opzionale ma utile):**  
> Copia il codice su [Python Tutor C++](https://pythontutor.com/cpp.html) e osserva come viene eseguita riga per riga.

#### 4. MODIFY (Modifica)

Prima di mettere mano al codice, verifica di saper prevedere **l’effetto di una modifica** (stesso spirito del Predict, ma sul cambiamento).

```cpp
#include <iostream>

int main() {
    std::cout << "Ciao, Mondo!\n";
    return 0;
}
```

**Domanda 1**

Cosa succede all’output se cambi solo il testo tra virgolette in `"Gestionale pronto\n"`?

[( )] Viene stampato due volte Ciao, Mondo!
[(X)] A video compare Gestionale pronto (e va a capo); il resto della struttura resta valido
[( )] Il programma non compila più

**Domanda 2**

Se rimuovi `\n` dalla stringa, quale effetto osservi?

[( )] Il programma non parte
[( )] Viene aggiunto automaticamente un secondo messaggio
[(X)] Il testo appare, ma il cursore non va a capo dopo il messaggio

**Domanda 3**

Vuoi una seconda riga di output. Quale modifica è corretta?

[(X)] Aggiungere un’altra istruzione `std::cout << "...\n";` dentro `main`, senza togliere la prima
[( )] Scrivere il secondo messaggio fuori da `main`
[( )] Sostituire `#include` con il secondo messaggio

**Domanda 4**

Se cancelli la riga `return 0;`, in un programma così semplice cosa succede di solito?

[( )] Il programma stampa necessariamente “errore”
[( )] È sempre un errore di compilazione obbligatorio
[(X)] Spesso compila comunque (return implicito da `main` in C++), ma è buona pratica lasciare `return 0;` esplicito

**Domanda 5**

Perché, in Modify, conviene cambiare **una cosa alla volta** e ricompilare?

[( )] Perché il compilatore accetta al massimo una modifica al giorno
[( )] Perché altrimenti `std::cout` smette di funzionare
[(X)] Per isolare causa ed effetto: se qualcosa si rompe, sai quale modifica l’ha provocato

Ora applica **una modifica alla volta** sul programma completo e ricompila.


Apporta queste modifiche **una alla volta** e osserva cosa succede.  
Dopo ogni modifica ricompila/esegui.

<details>
<summary>💡 Scaffold di partenza per tutte le modifiche</summary>

```cpp
#include <iostream>

int main() {
    std::cout << "Ciao, Mondo!\n";
    return 0;
}
```

</details>

**Modifica A — Il punto e virgola traditore**

1. Togli il `;` alla fine della riga di `std::cout`.
2. Compila.

Cosa ti aspetti?

[( )] Funziona comunque
[(X)] Il compilatore segnala un errore di sintassi
[( )] Il programma stampa comunque il messaggio
[( )] Si crea un file eseguibile vuoto

Un compilatore come g++ può segnalare:

```text
error: expected ';' before 'return'
```

<details>
<summary>💡 Spiegazione</summary>
Leggi la parola chiave `expected`: il compilatore si aspettava un punto e virgola
prima di arrivare a `return`. Il testo preciso può cambiare, ma riga e parola
`error` sono il punto da cui iniziare.
</details>

**Modifica B — Lo spazio dei nomi**

1. Ripristina il `;`.
2. Cambia `std::cout` in solo `cout` (togli `std::`).
3. Compila.

Cosa succede?

[( )] Funziona lo stesso
[(X)] Errore: `'cout' was not declared in this scope`
[( )] Il programma stampa uno spazio vuoto
[( )] Stampa “Ciao, Mondo!” due volte

Un compilatore come g++ può segnalare:

```text
error: 'cout' was not declared in this scope; did you mean 'std::cout'?
```

<details>
<summary>💡 Spiegazione</summary>
Senza <code>std::</code> il compilatore cerca <code>cout</code> nel tuo programma
e non lo trova. Il suggerimento finale ti indica anche la correzione: per ora
scrivi sempre <code>std::cout</code> per intero.
</details>

**Modifica C — Più messaggi**
Aggiungi una seconda riga di output: `Gestionale ordini pronto`.
Verifica che appaiano su due righe separate.

#### 5. MAKE (Crea)

Scrivi da zero un nuovo programma chiamato `presentazione.cpp`.

**Scenario aziendale:** la tua classe sta preparando la prima schermata di un
piccolo gestionale ordini. Prima che l'operatore inizi a lavorare, il programma
deve comunicare con chiarezza dove si trova.

**Requisiti:**

1. Includi la libreria corretta.
2. Hai una funzione `main` ben formattata.
3. Stampa **tre righe separate** con tre istruzioni `std::cout`:
   - riga 1 → nome del gestionale;
   - riga 2 → reparto o funzione, per esempio “Gestione ordini”;
   - riga 3 → messaggio utile per l'operatore.
4. Usa un commento `///` per spiegare **perché** una riga aiuta l'operatore.
5. Termina con `return 0;`.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>

int main() {
    /// Fa capire subito all'operatore quale strumento sta usando.
    std::cout << "....................\n";

    std::cout << "....................\n";

    std::cout << "....................\n";

    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

Prima di chiudere, verifica di saper fare (o spiegare) quanto segue:

- [ ] Ogni programma eseguibile parte da `int main()`.
- [ ] `#include <iostream>` abilita l'input/output a console.
- [ ] `std::cout <<` scrive sullo schermo; `\n` va a capo.
- [ ] Scrivo sempre `std::cout` per intero (niente `using namespace std;` in questo modulo).
- [ ] `return 0;` comunica esito di successo al sistema operativo.
- [ ] Il codice ha **due lettori**: compilatore (sintassi) e essere umano (chiarezza); i commenti servono al secondo.
- [ ] Un messaggio di errore di compilazione si legge da riga e parola `error`, non si ignora.

---

### ➡️ Prossimo passo nel percorso

Dopo questa lezione, nel percorso Fondamenti, si lavora sulla **qualità del codice leggibile** (documentazione leggera con Doxygen) e poi sulle **variabili** e sull'input (`std::cin`): il programma non si limita a parlare, ma inizia a ricordare e ad ascoltare dati di lavoro.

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


## 📦 Gli sportelli della memoria: variabili, costanti e tipi

Finora hai scritto programmi con messaggi fissi. Nel laboratorio di oggi
configuri uno sportello per ogni dato gestito da un programma: il prezzo di
un articolo, la sua giacenza o il saldo di un conto.

Userai variabili e costanti per ricordare dati diversi senza confonderne il
tipo o il significato.

> 💡 **Metafora:** Immagina la memoria RAM come una parete di sportelli
> automatici. Il nome della variabile è l'etichetta che leggi tu; il tipo
> indica quale merce può entrare nello sportello; il valore è la merce
> conservata. Uno sportello `const` è sigillato: dopo averlo riempito non puoi
> cambiare il contenuto.

**In questa lezione non** leggiamo ancora dati dalla tastiera e non introduciamo
operatori aritmetici avanzati o strutture dati: ci concentriamo sulla
dichiarazione, inizializzazione e modifica controllata dei singoli dati.

---

### 🎯 Obiettivi di apprendimento

Alla fine di questa lezione sei in grado di:

- scegliere `int`, `double`, `char`, `bool` o `std::string` in base al significato
  di un dato aziendale;
- dichiarare e inizializzare una variabile o una costante con una sintassi valida;
- distinguere troncamento da arrotondamento quando assegnazioni e tipi sono incompatibili;
- modificare un dato a una volta e riconoscere l'errore prodotto da una
  successiva assegnazione a `const`.

---

### ⚙️ Prima del laboratorio: i tipi fondamentali

| Tipo | Che cosa contiene | Esempio aziendale |
| :--- | :--- | :--- |
| `int` | Numeri interi | `int giacenza = 42;` |
| `double` | Numeri con parte decimale | `double prezzo = 19.50;` |
| `char` | Un solo carattere | `char reparto = 'A';` |
| `bool` | Uno tra due stati | `bool inPromozione = true;` |
| `std::string` | Testo di lunghezza variabile | `std::string nome = "Mouse";` |
| `const T` | Valore non modificabile | `const double IVA = 0.22;` |

Per usare `std::string` inserisci `#include <string>`.

> ⚠️ **Trappola classica:** `int pezzi = 7.85;` non arrotonda a `8`.
> Conserva `7`, perché `int` non può contenere la parte decimale. Per prezzi,
> saldi e aliquote usa `double`.

---

### 🧭 Prima del laboratorio: dichiarare e sigillare

Una dichiarazione unisce tipo, nome e valore iniziale:

| Scrittura | Come leggerla |
| :--- | :--- |
| `int giacenza = 42;` | Uno sportello per un conteggio intero |
| `double prezzo = 19.50;` | Uno sportello per un valore con centesimi |
| `const double IVA = 0.22;` | Uno sportello sigillato con un valore decimale |

Il tipo non è una decorazione: stabilisce quali valori possono essere
conservati e quali operazioni hanno senso.

---

### 🔬 Laboratorio PRIMM: la scheda articolo

Un magazzino deve mostrare i dati di un articolo: descrizione, reparto,
giacenza, prezzo e garanzia. Ogni dato usa uno sportello adatto.

#### 1. PREDICT (Prevedi)

```cpp
int pezzi = 7.85;
double prezzo = 19.50;
const double IVA = 0.22;
```

**Domanda 1**

Perché `int pezzi = 7.85;` non conserva tutti i decimali?

[( )] Perché ogni numero con la virgola produce un errore obbligatorio
[( )] Perché il compilatore arrotonda sempre i prezzi per difetto
[(X)] Perché `int` rappresenta numeri interi e la parte decimale viene troncata

**Domanda 2**

Quale tipo è più adatto per memorizzare un prezzo con i centesimi?

[( )] `char`, perché ogni prezzo è una singola cifra
[( )] `int`, perché i prezzi sono sempre conteggi di pezzi
[(X)] `double`, perché può rappresentare valori con parte decimale

**Domanda 3**

Perché `IVA` dovrebbe essere dichiarata `const`?

[(X)] Per impedire che il valore venga cambiato accidentalmente durante il programma
[( )] Per permettere al programma di modificarla più velocemente
[( )] Perché `const` trasforma automaticamente il numero in una stringa

**Domanda 4**

Quale tipo descrive meglio il codice di reparto `'A'`?

[(X)] `char`, perché contiene un solo carattere
[( )] `bool`, perché il reparto può essere vero o falso
[( )] `std::string`, perché ogni carattere è sempre una frase

**Domanda 5**

Che cosa indica la dichiarazione `bool haFido = true;`?

[(X)] Un dato con due stati possibili, qui impostato sul valore vero
[( )] Un numero decimale uguale a 1.0
[( )] Un testo composto dalle lettere `true`

#### 2. RUN (Esegui)

Digita il programma completo oppure usa il bottone. Prima di eseguirlo, indica
accanto a ogni variabile quale tipo riconosci.

```cpp
/**
 * @file scheda_articolo.cpp
 * @brief Memorizza e mostra i dati di un articolo di magazzino.
 */
#include <iostream>
#include <string>

/**
 * @brief Mostra una scheda articolo con tipi di dato diversi.
 * @return int Codice di uscita: 0 indica terminazione corretta.
 */
int main() {
    /// L'aliquota di legge deve restare uguale durante il calcolo.
    const double ALIQUOTA_IVA = 0.22;
    /// Il nome commerciale può cambiare tra articoli.
    std::string nomeArticolo = "Mouse Wireless Ottico";
    /// Un reparto aziendale può essere rappresentato da un codice breve.
    char codiceReparto = 'A';
    /// La giacenza conta pezzi interi presenti in magazzino.
    int pezziInMagazzino = 42;
    /// Il prezzo richiede i centesimi.
    double prezzoNetto = 19.50;
    /// La garanzia estesa ha soltanto due stati.
    bool haGaranziaEstesa = true;

    std::cout << "=== SCHEDA ARTICOLO MAGAZZINO ===\n";
    std::cout << "Descrizione : " << nomeArticolo << "\n";
    std::cout << "Reparto     : " << codiceReparto << "\n";
    std::cout << "Giacenza    : " << pezziInMagazzino << " pezzi\n";
    std::cout << "Prezzo netto: " << prezzoNetto << " euro\n";
    std::cout << "Garanzia    : " << haGaranziaEstesa << "\n";
    std::cout << "Aliquota IVA: " << ALIQUOTA_IVA << "\n";

    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Indaga)

Ora collega ogni sportello al suo ruolo. Rispondi alle domande sul *perché*,
non solo sul valore stampato.

```cpp
const double ALIQUOTA_IVA = 0.22;
int pezzi = 42;
double prezzoNetto = 19.50;
```

**Domanda 1**

Perché `pezzi` è un `int` mentre `prezzoNetto` è un `double`?

[( )] `double` serve solo per dati più importanti di `int`
[(X)] I pezzi sono conteggi interi, mentre il prezzo può contenere centesimi
[( )] I nomi delle variabili decidono automaticamente il tipo

**Domanda 2**

Quale sequenza descrive la dichiarazione `double prezzoNetto = 19.50;`?

[( )] Il programma stampa subito 19.50 senza bisogno di `std::cout`
[( )] Il valore viene sigillato e non potrà mai cambiare
[(X)] Il compilatore riserva un dato decimale, gli assegna un nome e gli dà un valore iniziale

**Domanda 3**

Perché `ALIQUOTA_IVA` non può essere assegnata di nuovo?

[( )] Un `double` può essere assegnato una sola volta
[(X)] La parola `const` la rende di sola lettura dopo l'inizializzazione
[( )] I nomi scritti in maiuscolo sono sempre immutabili in C++

**Domanda 4**

Quale valore viene memorizzato in `int pezzi = 7.85;`?

[( )] `7.85`, perché il tipo dichiarato non influenza il valore
[(X)] `7`, perché la parte decimale non appartiene al tipo `int`
[( )] `8`, perché C++ arrotonda al numero intero più vicino

**Domanda 5**

Perché il programma ha bisogno di `#include <string>` quando usa `std::string`?

[( )] Per permettere a `int` di contenere più cifre
[( )] Per convertire automaticamente tutti i numeri in testo
[(X)] Per rendere disponibile la definizione del tipo per il testo

| Nome | Tipo | Perché quel tipo? | Si può cambiare? |
| :--- | :--- | :--- | :--- |
| `ALIQUOTA_IVA` | `const double` | È un valore di legge | No |
| `nomeArticolo` | `std::string` | Contiene testo variabile | Sì |
| `codiceReparto` | `char` | Contiene un carattere | Sì |
| `pezziInMagazzino` | `int` | Conta pezzi interi | Sì |
| `prezzoNetto` | `double` | Contiene centesimi | Sì |
| `haGaranziaEstesa` | `bool` | Rappresenta sì/no | Sì |

Apri il programma su [Python Tutor C++](https://pythontutor.com/cpp.html):
osserva come ogni variabile entra nello stack con un tipo e un valore.

Ricorda: senza `std::boolalpha`, `true` viene normalmente mostrato come `1` e
`false` come `0`.

#### 4. MODIFY (Modifica)

Prima di modificare, prevedi l'effetto di una sola modifica per volta.

```cpp
const double ALIQUOTA_IVA = 0.22;
double prezzoNetto = 19.50;
```

**Domanda 1**

Quale modifica permette di calcolare l'importo dell'IVA?

[(X)] Dichiarare `double importoIva = prezzoNetto * ALIQUOTA_IVA;`
[( )] Cambiare `const` in `std::string` senza eseguire un calcolo
[( )] Dichiarare `int importoIva = prezzoNetto + ALIQUOTA_IVA;`

**Domanda 2**

Che cosa succede se aggiungi `ALIQUOTA_IVA = 0.10;`?

[( )] Il programma ignora sempre la nuova assegnazione e compila
[(X)] Il compilatore segnala un errore perché la costante è di sola lettura
[( )] L'aliquota cambia solo per la riga successiva

**Domanda 3**

Quale modifica è corretta se la giacenza deve diventare 100 pezzi?

[( )] Cambiare il tipo in `char` e lasciare il valore `100`
[( )] Dichiarare la giacenza come `const` per poterla aggiornare
[(X)] Cambiare il valore iniziale in `int pezziInMagazzino = 100;`

**Domanda 4**

Quale effetto ha cambiare `bool haGaranziaEstesa = true;` in `false`?

[(X)] Il dato rappresenta l'assenza della garanzia estesa e l'output numerico diventa `0`
[( )] Il programma non può più compilare perché `bool` accetta solo `true`
[( )] La variabile diventa automaticamente una stringa vuota

**Domanda 5**

Perché conviene modificare un tipo o un valore alla volta?

[( )] Perché il compilatore non sa leggere due righe consecutive
[(X)] Per distinguere quale modifica ha prodotto il nuovo comportamento o l'errore
[( )] Perché ogni programma C++ può avere una sola variabile

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>

int main() {
    const double ALIQUOTA_IVA = 0.22;
    double prezzoNetto = 19.50;
    return 0;
}
```

</details>

**Modifica A — calcola l'IVA**

Dichiara una nuova variabile:

```cpp
double importoIva = prezzoNetto * ALIQUOTA_IVA;
```

Poi stampa `importoIva` e il prezzo lordo, ottenuto sommando
`prezzoNetto + importoIva`.

**Modifica B — prova il lucchetto**

Aggiungi questa riga dopo la dichiarazione della costante:

```cpp
ALIQUOTA_IVA = 0.10;
```

Ricompila e osserva l'errore:

```text
error: assignment of read-only variable 'ALIQUOTA_IVA'
```

La parola `const` ha impedito un'assegnazione successiva: il compilatore
protegge il valore sigillato.

**Modifica C — cambia il dato aziendale**

Sostituisci `19.50` con `125.75`, ricompila e osserva come cambiano IVA e
prezzo lordo senza cambiare il tipo.

#### 5. MAKE (Crea)

**Scenario aziendale:** devi preparare una scheda sintetica di un conto
corrente aziendale.

Scrivi `conto_corrente.cpp` rispettando tutti i requisiti:

1. Memorizza banca e IBAN con `std::string`.
2. Memorizza saldo e interesse con `double`.
3. Usa `const double` per il tasso annuo.
4. Usa `bool` per indicare se il conto ha un fido.
5. Usa `char` per la classe di rating.
6. Stampa tutti i dati e calcola `saldo * tasso`.
7. Non modificare la costante del tasso dopo l'inizializzazione.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
/**
 * @brief Scheda sintetica di un conto corrente aziendale.
 */
#include <iostream>
#include <string>

int main() {
    /// Il tasso è costante perché rappresenta la condizione del conto.
    // TODO: dichiara banca, IBAN, saldo, tasso, fido e rating.
    // TODO: stampa i dati e l'interesse annuo stimato.
    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

- [ ] Una variabile è uno sportello con nome, tipo e valore.
- [ ] `int` serve per conteggi interi; `double` per valori con decimali.
- [ ] `char` contiene un carattere; `bool` rappresenta due stati; `std::string` contiene testo.
- [ ] `const` sigilla un valore dopo l'inizializzazione.
- [ ] Scegli il tipo in base al significato aziendale del dato.
- [ ] Prima di modificare una dichiarazione, prevevo l'effetto e ricompilo.

---

### ➡️ Prossimo passo nel percorso

Ora che sai memorizzare dati con il tipo corretto, il prossimo capitolo
introduce `std::cin` per ricevere valori dall'operatore e usare quelli
memorizzati in un programma interattivo.


## 🧾 Chiedere informazioni: leggere dati con `std::cin`

Un gestionale non può lavorare soltanto con dati scritti in anticipo. Al POS
l'operatore inserisce una quantità; in un preventivo inserisce un prezzo; in
magazzino comunica quanti pezzi sono arrivati.

Con `std::cin` il tuo programma può aspettare un dato dalla tastiera e
conservarlo in una variabile.

> 💡 **Metafora:** Immagina un addetto allo sportello. `std::cout` è la voce
> con cui l'addetto fa una domanda; `std::cin` è il modulo su cui annota la
> risposta; la variabile è il campo del modulo destinato a quel dato. Se
> chiedi prima la quantità e poi il prezzo, devi registrare le risposte nello
> stesso ordine.

**In questa lezione non** correggiamo ancora gli input errati, non controlliamo
se i dati appartengono a un intervallo valido e non prendiamo decisioni con
`if`. Prima impariamo il percorso normale dalla tastiera alle variabili e al
calcolo.

---

### 🎯 Obiettivi di apprendimento

Alla fine di questa lezione sei in grado di:

- usare `std::cin >>` per assegnare dati inseriti dall'operatore alle variabili;
- coordinare prompt `std::cout`, ordine delle letture e tipi delle variabili;
- distinguere la direzione dei dati con `std::cin`, `std::cout`, `>>` e `<<`;
- calcolare un totale solo dopo aver letto quantità e prezzo unitario.

---

### ⚙️ Prima del laboratorio: input e output

| Istruzione | Direzione del dato | Esempio |
| :--- | :--- | :--- |
| `std::cout << valore` | Dal programma allo schermo | Mostra una richiesta o un risultato |
| `std::cin >> variabile` | Dalla tastiera alla variabile | Conserva ciò che l'utente inserisce |
| `int quantita;` | Prepara uno spazio per interi | Pezzi o confezioni |
| `double prezzo;` | Prepara uno spazio per decimali | Prezzi o importi |

La variabile deve esistere prima della lettura:

```cpp
int quantita;
std::cin >> quantita;
```

Il simbolo `>>` indica che il dato viaggia dalla tastiera verso la variabile.
Non confonderlo con `<<`, che usa la direzione opposta.

---

### 🧭 Prima del laboratorio: l'ordine del dialogo

Un dialogo utile segue questo percorso:

1. `std::cout` spiega quale dato inserire.
2. `std::cin` aspetta la risposta.
3. La variabile conserva il valore.
4. Il programma usa il valore nel calcolo o nel riepilogo.

Se il prezzo viene letto dopo la quantità, anche l'utente deve inserire prima la
quantità e poi il prezzo. Il computer non indovina l'ordine che avevi in mente.

---

### 🔬 Laboratorio PRIMM: un ordine al POS

Il POS deve leggere quantità e prezzo unitario per calcolare il totale di una
riga di vendita.

#### 1. PREDICT (Prevedi)

```cpp
int quantita;
double prezzo;
std::cin >> quantita;
std::cin >> prezzo;
```

**Domanda 1**

Che cosa fa `std::cin >> quantita;` quando il programma arriva a questa riga?

[(X)] Attende un valore da tastiera e lo memorizza nella variabile `quantita`
[( )] Assegna automaticamente a `quantita` il valore zero
[( )] Stampa il nome `quantita` sullo schermo

**Domanda 2**

Perché una variabile deve essere dichiarata prima di essere usata con `std::cin`?

[( )] La tastiera può inviare dati solo a variabili dichiarate come `const`
[( )] Senza dichiarazione `std::cin` stampa sempre un messaggio di errore a video
[(X)] Il compilatore deve conoscere nome e tipo dello spazio in cui conservare il dato

**Domanda 3**

Se il programma esegue prima `std::cin >> quantita;` e poi `std::cin >> prezzo;`, che cosa deve inserire l'utente?

[( )] Prima il prezzo, perché `double` viene sempre letto per primo
[(X)] Prima un valore compatibile con `quantita`, poi uno compatibile con `prezzo`
[( )] Un solo testo che contiene contemporaneamente nome e prezzo

**Domanda 4**

Perché il messaggio `Inserisci la quantità:` va scritto prima di `std::cin`?

[(X)] Per spiegare all'utente quale dato deve digitare prima che il programma attenda
[( )] Per trasformare automaticamente un intero in una stringa
[( )] Perché `std::cin` legge solo dopo aver stampato almeno tre righe

**Domanda 5**

Quale tipo è coerente con una quantità intera di prodotti?

[( )] `char`, perché la quantità è sempre un singolo carattere
[( )] `double`, perché ogni dato inserito da tastiera contiene decimali
[(X)] `int`, perché una quantità di confezioni può essere un numero intero

#### 2. RUN (Esegui)

Digita il programma completo. Quando compare una richiesta, inserisci un valore
e premi `Invio`; poi inserisci il valore successivo.

```cpp
/**
 * @file ordine_pos.cpp
 * @brief Legge quantità e prezzo per calcolare una riga di vendita.
 */
#include <iostream>

/**
 * @brief Acquisisce i dati di un ordine e calcola il totale.
 * @return int Codice di uscita: 0 indica terminazione corretta.
 */
int main() {
    /// La quantità conta confezioni intere vendute.
    int quantita;
    /// Il prezzo deve conservare i centesimi dell'articolo.
    double prezzoUnitario;

    std::cout << "Quantita: ";
    std::cin >> quantita;

    std::cout << "Prezzo unitario: ";
    std::cin >> prezzoUnitario;

    double totale = quantita * prezzoUnitario;
    std::cout << "Totale: " << totale << " euro\n";

    return 0;
}
```
@LIA.cpp

Prova, per esempio, con:

```text
3
12.50
```

Il programma dovrebbe calcolare `37.5` euro.

#### 3. INVESTIGATE (Indaga)

Dopo il Run, ricostruisci il percorso di ciascun dato. Concentrati sul
*perché* e sull'ordine, non soltanto sul totale.

```cpp
int quantita;
double prezzoUnitario;

std::cout << "Quantita: ";
std::cin >> quantita;
std::cout << "Prezzo: ";
std::cin >> prezzoUnitario;
```

**Domanda 1**

Qual è l'ordine corretto quando l'utente inserisce `3` e poi `12.50`?

[(X)] Il `3` entra in `quantita`, poi `12.50` entra in `prezzoUnitario`
[( )] Entrambi i valori entrano nella stessa variabile `quantita`
[( )] `12.50` viene letto per primo perché è un numero decimale

**Domanda 2**

Perché `std::cin` non mostra da solo la richiesta "Quantita:"?

[( )] La tastiera non permette di visualizzare messaggi
[( )] Ogni variabile deve contenere il testo della richiesta
[(X)] `std::cin` legge dati; il messaggio per l'utente deve essere scritto con `std::cout`

**Domanda 3**

Che cosa succede se inserisci `3` quando `std::cin` sta leggendo un `double`?

[( )] Il programma si chiude sempre senza leggere nulla
[( )] Il numero viene trasformato in una parola composta da tre caratteri
[(X)] Il valore può essere letto come `3.0`, perché un intero è compatibile con un numero decimale

**Domanda 4**

Perché l'istruzione `double totale = quantita * prezzoUnitario;` deve venire dopo le due letture?

[( )] `std::cin` cancella i valori se il calcolo viene scritto prima
[(X)] Prima di quel punto le variabili potrebbero non contenere ancora i dati inseriti dall'utente
[( )] Le moltiplicazioni in C++ sono permesse solo nell'ultima riga di `main`

**Domanda 5**

Se inserisci testo come `tre` quando `std::cin` attende un `int`, perché il calcolo successivo è inaffidabile?

[( )] C++ converte sempre automaticamente ogni parola nel numero corretto
[(X)] La lettura fallisce e la variabile non riceve il numero atteso
[( )] Il testo viene memorizzato nell'intero come se fosse un carattere

| Passo | Istruzione | Stato importante |
| :---: | :--- | :--- |
| 1 | `int quantita;` | Esiste uno spazio per un intero |
| 2 | `double prezzoUnitario;` | Esiste uno spazio per un decimale |
| 3 | `std::cin >> quantita;` | Il primo input entra in `quantita` |
| 4 | `std::cin >> prezzoUnitario;` | Il secondo input entra in `prezzoUnitario` |
| 5 | `double totale = ...` | Il calcolo usa i due valori letti |

`std::cin` non crea il messaggio per l'utente: legge soltanto. Per questo
`std::cout` deve precedere ogni lettura con una richiesta chiara.

Se inserisci `tre` quando il programma attende un `int`, la lettura non riceve
il numero previsto. Per ora non gestiamo ancora l'errore: impariamo prima il
percorso normale dei dati.

> 🔗 **Ispezione facoltativa:** copia il programma in
> [Python Tutor C++](https://pythontutor.com/cpp.html) e osserva come i valori
> inseriti sostituiscono il contenuto iniziale delle variabili.

#### 4. MODIFY (Modifica)

Prima di modificare, prevedi l'effetto di una sola modifica per volta.

```cpp
int quantita;
double prezzoUnitario;

std::cout << "Quantita: ";
std::cin >> quantita;
std::cout << "Prezzo: ";
std::cin >> prezzoUnitario;
```

**Domanda 1**

Quale modifica permette di leggere anche uno sconto percentuale?

[( )] Cambiare `quantita` in `const double` per ricevere un nuovo dato
[(X)] Dichiarare `double sconto;` e aggiungere `std::cin >> sconto;` dopo il prezzo
[( )] Scrivere `std::cin << sconto;` senza dichiarare la variabile

**Domanda 2**

Se vuoi leggere prima il prezzo e poi la quantità, quale modifica è necessaria?

[( )] Cambiare solo i nomi delle variabili, lasciando invariato il codice
[( )] Usare `std::cout` al posto di entrambe le istruzioni di lettura
[(X)] Invertire sia i messaggi sia l'ordine delle due istruzioni `std::cin`

**Domanda 3**

Che effetto ha aggiungere `std::cout << " euro\n";` dopo il totale?

[( )] Converte il totale in un intero arrotondato
[(X)] Aggiunge l'unità di misura all'output, senza cambiare il calcolo
[( )] Fa inserire un altro prezzo all'utente

**Domanda 4**

Quale modifica conserva i centesimi del prezzo inserito?

[( )] Leggere il prezzo in un `char` e poi moltiplicarlo
[( )] Dichiarare il prezzo come `int` perché è più semplice
[(X)] Dichiarare il prezzo come `double` e leggerlo con `std::cin`

**Domanda 5**

Perché conviene aggiungere una sola lettura o modifica alla volta?

[( )] Perché `std::cin` può leggere una sola variabile in tutta la funzione
[( )] Perché ogni nuova variabile cancella automaticamente la precedente
[(X)] Per capire quale passaggio ha causato un errore o un ordine di input inatteso

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>

int main() {
    int quantita;
    double prezzoUnitario;

    std::cout << "Quantita: ";
    std::cin >> quantita;

    std::cout << "Prezzo unitario: ";
    std::cin >> prezzoUnitario;

    double totale = quantita * prezzoUnitario;
    std::cout << "Totale: " << totale << " euro\n";
    return 0;
}
```

</details>

**Modifica A — aggiungi uno sconto**

Dichiara `double sconto;`, mostra una richiesta e leggi la percentuale dopo il
prezzo unitario. Per ora stampa il valore inserito senza cambiare il totale.

**Modifica B — cambia l'ordine**

Fai chiedere prima il prezzo e poi la quantità. Inverti sia i messaggi sia le
istruzioni `std::cin`, così il dialogo resta coerente.

**Modifica C — aggiungi l'unità di misura**

Completa la stampa del totale con il testo `euro`. Il testo cambia l'output,
non il calcolo.

#### 5. MAKE (Crea)

**Scenario aziendale:** l'ufficio commerciale deve creare un piccolo
preventivo per un cliente.

Crea `preventivo.cpp` rispettando tutti i requisiti:

1. Dichiara `int quantita` e `double prezzoUnitario` prima delle letture.
2. Chiedi e leggi quantità e prezzo con `std::cin`.
3. Mantieni lo stesso ordine tra messaggi, input e variabili.
4. Calcola `totale = quantita * prezzoUnitario`.
5. Stampa quantità, prezzo unitario e totale.
6. Usa un commento `///` per spiegare perché il prezzo è `double`.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>

int main() {
    /// TODO: spiega perché il prezzo deve conservare i centesimi.
    // TODO: dichiara quantità e prezzo, leggili e calcola il totale.
    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

- [ ] `std::cout <<` porta dati dal programma allo schermo.
- [ ] `std::cin >>` porta dati dalla tastiera a una variabile.
- [ ] Dichiaro una variabile prima di usarla per la lettura.
- [ ] L'ordine di prompt e letture corrisponde all'ordine degli input.
- [ ] Uso `int` per quantità intere e `double` per prezzi con centesimi.
- [ ] Calcolo il totale solo dopo aver letto i dati necessari.

---

### ➡️ Prossimo passo nel percorso

Ora il programma sa chiedere dati. Nel prossimo capitolo del percorso
Fondamenti, `09_espressioni_e_operatore_ternario`, trasformi i valori letti in
risultati intermedi con espressioni aritmetiche e operatori. La selezione con
`if` e `else` viene affrontata nel capitolo successivo.


## 🏢 Nomi senza omonimie: usare i namespace

In un'azienda, il reparto POS e il reparto magazzino possono avere entrambi
una procedura chiamata “stampa”. Il nome breve è uguale, ma il contesto è
diverso. In C++ quel contesto si chiama **namespace**.

> 💡 **Metafora:** Un namespace è come l'insegna di un reparto. `stampa` è il
> nome della procedura sul cartellino; `cassa::stampa` significa “la stampa
> del reparto cassa”, mentre `magazzino::stampa` indica l'altra.

### 🎯 Obiettivo

Alla fine della lezione sai:

- leggere `std::cout` come nome qualificato;
- creare un namespace con funzioni dai nomi riutilizzabili;
- chiamare una funzione con l'operatore `::`;
- spiegare perché il contesto evita omonimie.

### ⚙️ Il nome completo

```cpp
namespace cassa {
    void stampa() {
        std::cout << "Totale POS\n";
    }
}

cassa::stampa();
```

Il simbolo `::` si legge “appartiene a”. Il nome completo è più lungo, ma
comunica subito il reparto responsabile.

### 🔬 Laboratorio PRIMM: due reparti, una procedura

#### 1. PREDICT (Prevedi)

```cpp
#include <iostream>

int main() {
    std::cout << "Cassa pronta\n";
    return 0;
}
```

**Domanda 1**

Che cosa indica `std::` davanti a `cout`?

[( )] Il tipo numerico usato da `cout`
[(X)] Il namespace `std`, che raccoglie il nome `cout` della libreria standard
[( )] Un comando che stampa automaticamente due volte

**Domanda 2**

Perché due aziende possono avere entrambe una funzione chiamata `stampa()` senza creare per forza un conflitto?

[( )] Perché una funzione con lo stesso nome viene cancellata
[( )] Perché C++ ignora sempre i nomi ripetuti
[(X)] Possono collocarla in namespace diversi e usare il nome completo

**Domanda 3**

Quale nome identifica senza ambiguità la funzione `stampa` del namespace `magazzino`?

[( )] `stampa::magazzino`
[(X)] `magazzino::stampa`
[( )] `namespace.magazzino.stampa`

**Domanda 4**

Che cosa aggiunge l'operatore `::`?

[(X)] Separa il namespace dal nome che contiene
[( )] Esegue due volte la funzione
[( )] Trasforma il nome in una variabile

**Domanda 5**

Quale scelta rende più esplicito da dove arriva `cout`?

[(X)] Scrivere `std::cout`
[( )] Scrivere solo `output`
[( )] Scrivere `cout::std`

#### 2. RUN (Esegui)

```cpp
#include <iostream>

namespace cassa {
    void stampa() {
        std::cout << "Totale POS\n";
    }
}

namespace magazzino {
    void stampa() {
        std::cout << "Scorte aggiornate\n";
    }
}

int main() {
    cassa::stampa();
    magazzino::stampa();
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Indaga)

```cpp
#include <iostream>

namespace cassa {
    void stampa() {
        std::cout << "Totale POS\n";
    }
}

namespace magazzino {
    void stampa() {
        std::cout << "Scorte aggiornate\n";
    }
}

int main() {
    cassa::stampa();
    magazzino::stampa();
    return 0;
}
```

**Domanda 1**

Quale messaggio compare per primo?

[(X)] `Totale POS`, perché viene chiamata prima `cassa::stampa()`
[( )] `Scorte aggiornate`, perché `magazzino` viene dichiarato per ultimo
[( )] Nessun messaggio, perché i namespace impediscono le chiamate

**Domanda 2**

Perché le due funzioni `stampa()` non sono lo stesso nome completo?

[(X)] Il namespace fa parte del nome completo: `cassa::stampa` e `magazzino::stampa` sono diversi
[( )] Perché una stampa testo e l'altra no
[( )] Perché una è scritta prima dell'altra

**Domanda 3**

Che cosa succede se scrivi solo `stampa();` in `main`?

[( )] Chiama sempre la funzione del primo namespace
[(X)] Il compilatore non sa quale delle due funzioni scegliere
[( )] Chiama entrambe le funzioni in ordine alfabetico

**Domanda 4**

Quale parte del codice appartiene al namespace `cassa`?

[( )] Solo l'istruzione `std::cout`
[(X)] La funzione racchiusa tra `namespace cassa {` e la parentesi graffa corrispondente
[( )] Tutto il file, anche ciò che viene dopo

**Domanda 5**

Perché `std::cout` resta esplicito anche dentro `cassa`?

[(X)] Per distinguere il nome della libreria standard da eventuali nomi locali
[( )] Perché `std` indica sempre una variabile
[( )] Perché un namespace può contenere solo numeri

| Passo | Istruzione | Perché è importante |
|---:|---|---|
| 1 | `namespace cassa` | Apre il contesto del reparto POS |
| 2 | `cassa::stampa()` | Seleziona la procedura della cassa |
| 3 | `namespace magazzino` | Apre un contesto distinto |
| 4 | `magazzino::stampa()` | Seleziona la procedura del magazzino |

Il compilatore non confonde le due funzioni perché il nome completo contiene
anche il namespace. Puoi osservare il flusso passo-passo in
[Python Tutor C++](https://pythontutor.com/cpp.html).

#### 4. MODIFY (Modifica)

```cpp
namespace cassa {
    void stampa() {
        std::cout << "Totale POS\n";
    }
}

namespace magazzino {
    void stampa() {
        std::cout << "Scorte aggiornate\n";
    }
}
```

**Domanda 1**

Quale modifica aggiunge un terzo reparto senza cambiare i due esistenti?

[(X)] Creare `namespace clienti` con una propria funzione `stampa()`
[( )] Cancellare i namespace già presenti
[( )] Rinominare tutte le funzioni in `stampa1`

**Domanda 2**

Come chiami il nuovo reparto `clienti` da `main`?

[( )] `stampa::clienti();`
[( )] `clienti.stampa();`
[(X)] `clienti::stampa();`

**Domanda 3**

Quale modifica mantiene chiari i nomi se aggiungi una funzione `totale` alla cassa?

[(X)] Chiamarla con `cassa::totale()` dal punto di utilizzo
[( )] Metterla nel namespace `std`
[( )] Usare sempre solo `totale()`

**Domanda 4**

Perché non devi aggiungere funzioni personali dentro `namespace std`?

[(X)] `std` è riservato alla libreria standard; i tuoi nomi devono stare in namespace tuoi
[( )] Perché il compilatore non riconosce le parentesi graffe
[( )] Perché `std` può contenere solo stringhe

**Domanda 5**

Quale scelta riduce il rischio di usare la funzione del reparto sbagliato?

[(X)] Scrivere il namespace in modo esplicito nelle chiamate importanti
[( )] Dare a tutte le funzioni lo stesso corpo
[( )] Eliminare i nomi dei reparti

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>

namespace cassa {
    void stampa() { std::cout << "Totale POS\n"; }
}

int main() {
    cassa::stampa();
    return 0;
}
```
</details>

1. Aggiungi `namespace clienti` con una propria `stampa()`.
2. Aggiungi `totale()` dentro `cassa` e chiamala con `cassa::totale()`.
3. Prova a chiamare solo `stampa()` e osserva l'errore di nome non visibile o
   ambiguo; poi correggi usando il nome qualificato.

#### 5. MAKE (Crea)

Realizza `reparti.cpp` per un gestionale:

1. crea i namespace `pos`, `magazzino` e `clienti`;
2. definisci in ognuno una funzione `stampa()` con un messaggio diverso;
3. chiama le tre funzioni da `main` usando sempre `namespace::stampa()`;
4. aggiungi un commento `///` per spiegare una scelta aziendale.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>

namespace pos {
    void stampa() {
        // TODO: messaggio del reparto POS
    }
}

int main() {
    // TODO: aggiungi gli altri reparti e chiamali con ::
    return 0;
}
```
</details>

### 📝 Riepilogo tascabile

- [ ] Un namespace raggruppa nomi appartenenti allo stesso contesto.
- [ ] `::` collega il contesto al nome: `reparto::funzione`.
- [ ] Due funzioni con lo stesso nome breve possono convivere in namespace diversi.
- [ ] `std::cout` esplicita che `cout` appartiene alla libreria standard.

### ➡️ Prossimo passo

Ora che i nomi sono ordinati, impari a lasciare etichette utili anche sul
programma: la documentazione Doxygen.

## 📝 Parlare al futuro te stesso: documentazione Doxygen

> "Il codice non mente mai, i commenti sì."
>
> — Ron Jeffries

Un programma può funzionare e restare comunque difficile da leggere. Tra tre
mesi lo riaprirai tu; più avanti lo leggeranno un compagno, il docente o un
collega. Per questo adottiamo una convenzione leggera: **Doxygen**.

> 💡 **Metafora:** Il codice è il prodotto; i commenti Doxygen sono l'etichetta
> e il manuale d'uso. Spiegano lo scopo del prodotto senza costringere chi
> legge a smontare tutto il meccanismo.

In questo capitolo documentiamo file e programma principale. **Non usiamo
ancora `@param` e `@return`**: le funzioni con parametri e valori restituiti
arriveranno più avanti.

### 🎯 Obiettivi

Alla fine sai:

- scrivere un'intestazione Doxygen per un file;
- usare `@brief`, `@author` e `@date` con misura;
- usare `///` per spiegare un vincolo economico o logico;
- scegliere una documentazione proporzionata alla dimensione del codice.

### 📋 I tag di questa fase

| Tag | Uso | Esempio |
|---|---|---|
| `@file` | Nome del file | `@file presentazione.cpp` |
| `@brief` | Scopo in una riga | `@brief Stampa i dati dello studente.` |
| `@author` | Autore | `@author Alex` |
| `@date` | Data della revisione | `@date 2026-11-28` |

Per una scelta interna al programma basta un commento breve:

```cpp
/// Aliquota ordinaria vigente per beni e servizi.
const double ALIQUOTA_IVA = 0.22;
```

### ✅ Esempio minimo

```cpp
/**
 * @file presentazione.cpp
 * @brief Stampa nome, classe e hobby dello studente.
 * @author Alex
 * @date 2026-11-28
 */
#include <iostream>

/**
 * @brief Punto di ingresso del programma.
 */
int main() {
    /// Dato mostrato nel profilo iniziale dello studente.
    std::cout << "Nome: Alex\n";
    std::cout << "Classe: 3A SIA\n";
    std::cout << "Hobby: fotografia\n";
    return 0;
}
```

Non generiamo ancora pagine HTML con Doxygen: impariamo prima a scrivere
commenti standard e utili.

### ⚖️ Regola di proporzionalità

| Situazione | Documentazione |
|---|---|
| Programma completo più lungo di circa 15 righe | `@file` e `@brief`, più autore/data se richiesti |
| Snippet o esercizio breve | `///` solo quando chiarisce un perché |
| Sempre da evitare | Commenti tautologici che ripetono la sintassi |

```cpp
/// 0.22 è l'aliquota IVA ordinaria usata dal listino.
const double ALIQUOTA_IVA = 0.22;
```

Non scrivere invece:

```cpp
/// Dichiara una costante double.
const double ALIQUOTA_IVA = 0.22;
```

### 🧪 Mini-attività

Prendi un programma del capitolo precedente e:

1. aggiungi `@file` e `@brief` in testa;
2. aggiungi un `@brief` a `main`;
3. inserisci un solo `///` che spieghi un vincolo del caso aziendale;
4. verifica che l'output non sia cambiato.

### 📝 Riepilogo tascabile

- [ ] Doxygen usa commenti standard leggibili anche come semplice testo.
- [ ] In questa fase i tag principali sono `@file`, `@brief`, `@author` e `@date`.
- [ ] `///` spiega il perché, non il gesto ovvio del codice.
- [ ] La documentazione deve crescere insieme alla complessità del programma.

### ➡️ Prossimo passo

Ora prosegui con espressioni, confronti e decisioni; più avanti tornerai su
Doxygen quando avrai funzioni da descrivere davvero.

## 🧮 La Calcolatrice Fiscale: espressioni e operatore ternario

Quando prepari uno scontrino, non fai un solo calcolo: parti dall'importo,
applichi uno sconto e poi decidi se la spedizione è gratuita. In C++ puoi
scrivere questi passaggi come **espressioni** e usare il ternario per una
scelta semplice che restituisce direttamente un valore.

> 💡 **Metafora:**  
> Un'espressione è una riga della calcolatrice della cassa: combina numeri,
> variabili e operatori e restituisce un risultato. Il ternario è il sensore
> della cassa: legge una condizione e apre uno dei due cassetti, quello del
> valore vero oppure quello del valore falso.

**In questa lezione non** introduciamo ancora `if` / `else`, strutture o cicli.
Ci limitiamo ad espressioni che producono un valore e a scelte brevi tra due
risultati, senza gestire più casi o ripetizioni.

---

### 🎯 Obiettivi di apprendimento

Alla fine di questa lezione sei in grado di:

- distinguere il ruolo di operatori aritmetici e confronti dentro un'espressione;
- prevedere l'effetto di una divisione intera tra due valori `int`;
- usare l'operatore ternario per scegliere un risultato in base a una condizione;
- tracciare l'ordine dei calcoli dello sconto, del netto e della spedizione.

---

### ⚙️ Prima del laboratorio: costruire un'espressione

Un'espressione combina valori, variabili e operatori e produce **un solo
risultato**.

| Operatore | Significato | Attenzione |
| :--- | :--- | :--- |
| `+`, `-`, `*` | somma, differenza, prodotto | il risultato dipende dai tipi |
| `/` | divisione | tra soli `int` perde la parte decimale |
| `%` | resto della divisione | utile per controllare pari/dispari |
| `>=`, `==` | confronto | producono `true` oppure `false` |

```cpp
int pezzi = 5;
double a = pezzi / 2;   // 2.0: la divisione è già stata fatta tra int
double b = pezzi / 2.0; // 2.5: almeno un operando è double
```

### 🧭 Prima del laboratorio: scegliere un valore

La forma del ternario è:

```text
condizione ? valore_se_vero : valore_se_falso
```

Il programma valuta prima la condizione e poi sceglie **un solo** ramo:

```cpp
double spedizione = (totale >= 60.0) ? 0.0 : 6.50;
```

Il ternario è adatto a una scelta breve che produce un valore da assegnare,
stampare o usare in un altro calcolo. Le decisioni con più istruzioni
arriveranno con `if` / `else`.

---

### 🔬 Laboratorio PRIMM: Scontrino e-commerce

Calcolerai lo sconto e le spese di spedizione di un ordine online.

#### 1. PREDICT (Prevedi)

Prima di eseguire, osserva l'esempio e scegli la spiegazione più convincente:

```cpp
double importoProdotti = 85.00;
double sconto = (importoProdotti >= 50.0) ? 0.10 : 0.02;
double netto = importoProdotti - importoProdotti * sconto;
double spedizione = (netto >= 60.0) ? 0.0 : 6.50;
```

**Domanda 1**

Perché `importoProdotti >= 50.0` è utile dentro il ternario?

[( )] Ripete il calcolo finché l’importo raggiunge 50 euro
[( )] Converte automaticamente l’importo in euro interi
[(X)] Produce una condizione `true` o `false` che permette di scegliere un valore

**Domanda 2**

Quale valore assume `sconto` con `importoProdotti = 85.00`?

[( )] `0.02`, perché il ternario sceglie sempre il valore dopo `:`
[( )] `10.00`, perché il numero 10 rappresenta direttamente gli euro di sconto
[(X)] `0.10`, perché 85 soddisfa la condizione e viene scelto il valore dopo `?`

**Domanda 3**

Perché `importoProdotti / 2 * 10.0` con `int importoProdotti = 5` non dà 25.0?

[( )] Un `int` non può essere usato in nessuna espressione con `double`
[(X)] La divisione tra due `int` viene eseguita prima e perde la parte decimale: 5 / 2 vale 2
[( )] Il simbolo `*` viene ignorato quando compare dopo `/`

**Domanda 4**

Quale valore completo restituisce `netto >= 60.0 ? 0.0 : 6.50` quando `netto` vale 76.50?

[( )] `true`, perché un confronto restituisce sempre un booleano stampabile
[( )] `6.50`, perché le spese standard vengono calcolate per prime
[(X)] `0.0`, perché la condizione è vera e si sceglie il primo valore

**Domanda 5**

Quale forma assegna correttamente al netto il prezzo lordo meno lo sconto?

[( )] `netto = lordo * percentualeSconto - lordo;`
[( )] `netto = lordo - percentualeSconto;`
[(X)] `netto = lordo - lordo * percentualeSconto;`

#### 2. RUN (Esegui)

Digita il programma, eseguilo e confronta l'output con le tue previsioni.

```cpp
/**
 * @file scontrino_ecommerce.cpp
 * @brief Calcola sconto, spedizione e totale di un ordine online.
 * @return int Codice di uscita del programma.
 */
#include <iostream>

int main() {
    const double SOGLIA_SPEDIZIONE_GRATIS = 60.0;
    const double COSTO_SPEDIZIONE_STANDARD = 6.50;
    double importoProdotti = 85.00;

    /// La soglia collega il vantaggio fedeltà al valore dell'ordine.
    double percentualeSconto =
        (importoProdotti >= 50.0) ? 0.10 : 0.02;
    double valoreSconto = importoProdotti * percentualeSconto;
    double nettoProdotti = importoProdotti - valoreSconto;

    /// La consegna gratuita riduce il costo per ordini abbastanza grandi.
    double speseSpedizione =
        (nettoProdotti >= SOGLIA_SPEDIZIONE_GRATIS)
            ? 0.0 : COSTO_SPEDIZIONE_STANDARD;
    double totaleDaPagare = nettoProdotti + speseSpedizione;

    std::cout << "=== SCONTRINO E-COMMERCE ===\n";
    std::cout << "Prodotti (lordo): " << importoProdotti << " euro\n";
    std::cout << "Sconto: " << valoreSconto << " euro\n";
    std::cout << "Prodotti (netto): " << nettoProdotti << " euro\n";
    std::cout << "Spedizione: " << speseSpedizione << " euro\n";
    std::cout << "TOTALE: " << totaleDaPagare << " euro\n";
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

Dopo il Run, ricostruisci l'ordine dei valori:

```cpp
const double SOGLIA_SPEDIZIONE_GRATIS = 60.0;
const double COSTO_SPEDIZIONE_STANDARD = 6.50;
double importoProdotti = 85.00;
double percentualeSconto =
    (importoProdotti >= 50.0) ? 0.10 : 0.02;
double valoreSconto = importoProdotti * percentualeSconto;
double nettoProdotti = importoProdotti - valoreSconto;
double speseSpedizione =
    (nettoProdotti >= SOGLIA_SPEDIZIONE_GRATIS)
        ? 0.0 : COSTO_SPEDIZIONE_STANDARD;
double totaleDaPagare = nettoProdotti + speseSpedizione;
```

**Domanda 1**

Quale ordine descrive correttamente il calcolo del totale?

[(X)] Prima si sceglie la percentuale, poi si calcola lo sconto, poi il netto e infine la spedizione
[( )] I due ternari vengono eseguiti dopo la stampa, perché assegnano solo etichette
[( )] Prima si calcola il totale, poi si decide quale percentuale usare

**Domanda 2**

Perché `valoreSconto` vale `8.5` in questo esempio?

[(X)] Perché l’espressione moltiplica 85.0 per 0.10, cioè il 10% scritto in forma decimale
[( )] Perché 0.10 viene interpretato come 10 euro fissi
[( )] Perché il programma divide 85 per 10 prima di moltiplicare

**Domanda 3**

Quale ramo del secondo ternario viene scelto?

[(X)] Il ramo `0.0`, perché `nettoProdotti` vale 76.5 ed è almeno 60.0
[( )] Nessun ramo, perché un `double` non può essere confrontato con una costante
[( )] Il ramo `6.50`, perché il prezzo lordo è diverso dalla soglia

**Domanda 4**

Perché il totale viene calcolato con `nettoProdotti + speseSpedizione` e non con l’importo lordo?

[(X)] Perché lo sconto è già stato sottratto e il cliente deve pagare il netto più l’eventuale spedizione
[( )] Perché il lordo contiene sempre un errore di divisione intera
[( )] Perché il ternario può sommare soltanto variabili chiamate `netto`

**Domanda 5**

Se il codice usa `nettoProdotti` prima della sua dichiarazione, perché il compilatore segnala un errore?

[( )] Il compilatore esegue le righe in ordine alfabetico
[(X)] Una variabile deve essere dichiarata e inizializzata prima di poter essere usata
[( )] I nomi con la parola `netto` sono riservati e non ammessi

| Passo | Espressione o variabile | Valore | Perché |
| :---: | :--- | ---: | :--- |
| 1 | `importoProdotti >= 50.0` | `true` | 85 è almeno 50 |
| 2 | `percentualeSconto` | `0.10` | viene scelto il ramo dopo `?` |
| 3 | `valoreSconto` | `8.5` | `85.0 * 0.10` |
| 4 | `nettoProdotti` | `76.5` | `85.0 - 8.5` |
| 5 | `nettoProdotti >= 60.0` | `true` | 76.5 supera la soglia |
| 6 | `speseSpedizione` | `0.0` | viene scelto il ramo dopo `?` |
| 7 | `totaleDaPagare` | `76.5` | netto più spedizione |

Apri il programma in [Python Tutor C++](https://pythontutor.com/cpp.html):
osserva come ogni assegnazione crea o aggiorna una variabile prima della
stampa finale.

#### 4. MODIFY (Modifica)

Prima di cambiare il codice, prevedi l'effetto delle modifiche:

```cpp
double importoProdotti = 85.00;
double speseSpedizione =
    (importoProdotti >= 60.0) ? 0.0 : 6.50;
std::cout << speseSpedizione << "\n";
```

**Domanda 1**

Quale modifica fa pagare la spedizione gratis solo da 100 euro in su?

[( )] Cambiare `0.0` in `100.0`
[( )] Cambiare il simbolo `?` in `:`
[(X)] Cambiare `importoProdotti >= 60.0` in `importoProdotti >= 100.0`

**Domanda 2**

Con `importoProdotti = 45.00`, quale modifica produce 3.00 euro di supplemento express?

[(X)] Aggiungere `double supplemento = consegnaRapida ? 3.00 : 0.0;` e sommarlo alla spedizione
[( )] Sostituire la condizione con `consegnaRapida + 3.00`
[( )] Moltiplicare `speseSpedizione` per `consegnaRapida`

**Domanda 3**

Se sostituisci `0.0` con `0`, quale effetto corretto osservi?

[( )] La condizione diventa automaticamente falsa
[(X)] La scelta continua a funzionare e il risultato numerico è zero; `0.0` rende però esplicito il tipo decimale
[( )] Il ternario non compila perché il valore vero deve avere sempre due decimali

**Domanda 4**

Quale modifica stampa `"pari"` quando `articoli` vale 14?

[( )] `std::cout << ((articoli / 2 == 0) ? "pari" : "dispari");`
[( )] `std::cout << (articoli % 2 ? "pari" : "dispari");`
[(X)] `std::cout << ((articoli % 2 == 0) ? "pari" : "dispari");`

**Domanda 5**

Perché in Modify conviene cambiare una sola soglia o un solo valore alla volta?

[( )] Perché C++ permette una sola assegnazione per programma
[( )] Perché il ternario non può comparire due volte nello stesso file
[(X)] Per collegare ogni differenza nell’output alla modifica che l’ha provocata

Parti da questo scaffold:

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>

int main() {
    double importoProdotti = 85.00;
    double speseSpedizione =
        (importoProdotti >= 60.0) ? 0.0 : 6.50;
    std::cout << speseSpedizione << "\n";
    return 0;
}
```

</details>

**Modifica A — nuova soglia**  
Porta la soglia della spedizione gratuita a `100.0`. Cambia una sola parte,
ricompila e spiega perché ora compare il costo standard.

**Modifica B — consegna express**  
Aggiungi `bool consegnaRapida = true;`. Usa un ternario per calcolare un
supplemento di `3.00` se è vero e `0.0` altrimenti; somma il supplemento alla
spedizione.

**Modifica C — pari o dispari**  
Con `int articoli = 14;`, usa `%` e un ternario per stampare `"pari"` oppure
`"dispari"`.

#### 5. MAKE (Crea)

**Scenario aziendale — Commissione transazione POS**

Scrivi `commissioni_pos.cpp` per un esercente. I requisiti sono chiusi:

1. Dichiara `double importoPagamento = 45.00;`.
2. Dichiara `bool circuitoInternazionale = true;`.
3. Usa un ternario: circuito internazionale → aliquota `0.018`, altrimenti
   aliquota `0.007`.
4. Calcola la commissione; con un secondo ternario, se è minore di `0.15`,
   usa `0.15` come commissione finale.
5. Stampa commissione finale e incasso netto
   (`importoPagamento - commissioneFinale`) in un output leggibile.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>

int main() {
    double importoPagamento = 45.00;
    bool circuitoInternazionale = true;
    /// L'aliquota varia perché i circuiti applicano costi diversi.
    double aliquota = 0.0; // TODO: ternario sulle due aliquote
    double commissione = 0.0; // TODO: importo per aliquota
    double commissioneFinale = 0.0; // TODO: ternario sulla soglia minima
    double incassoNetto = 0.0; // TODO: importo meno commissione finale
    std::cout << "Commissione: " << commissioneFinale << " euro\n";
    std::cout << "Incasso netto: " << incassoNetto << " euro\n";
    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

- [ ] Un'espressione produce un valore usando variabili, letterali e operatori.
- [ ] Tra soli `int`, `/` esegue una divisione intera: la parte decimale si perde.
- [ ] Un confronto come `totale >= 60.0` produce `true` o `false`.
- [ ] Il ternario ha la forma `condizione ? se_vero : se_falso` e restituisce un valore.
- [ ] Cambio una sola cosa alla volta: così collego l'output alla causa.

---

### ➡️ Prossimo passo nel percorso

Quando una scelta deve eseguire più istruzioni, una riga non basta più.
Nel prossimo capitolo del percorso Fondamenti, `10_bivi_semplici_if_else`,
userai `if` / `else` per costruire un vero bivio nel programma.


## 🚦 Bivi e decisioni: scegliere con `if` e `if-else`

Un gestionale non esegue sempre la stessa azione. Un pagamento può essere
approvato o rifiutato; una scorta può essere sufficiente o sotto il minimo; un
badge può essere valido oppure no.

Con `if` e `if-else` insegni al programma a scegliere un percorso.

> 💡 **Metafora:** Immagina un tornello aziendale. La condizione è il lettore
> che controlla il badge; il blocco `if` è il passaggio verde quando la regola
> è vera; il blocco `else` è il passaggio rosso quando la regola è falsa. Con
> `if-else` passa un solo percorso, mai entrambi.

**In questa lezione non** gestiamo ancora catene con più alternative, cicli
o selezioni tramite `switch`. Impariamo prima a controllare un singolo bivio
e a seguire il ramo realmente eseguito.

---

### 🎯 Obiettivi di apprendimento

Alla fine di questa lezione sei in grado di:

- distinguere l'esecuzione di un blocco `if` semplice da quella di un `if-else`;
- scrivere una condizione con gli operatori relazionali e organizzare i rami con le graffe;
- prevedere quale ramo viene attraversato e tracciare lo stato delle variabili;
- riconoscere l'errore causato da un punto e virgola subito dopo la condizione.

---

### ⚙️ Prima del laboratorio: i due modelli

Un `if` semplice esegue un blocco soltanto quando la condizione è vera:

```cpp
if (giacenza < 5) {
    std::cout << "Scorte in esaurimento\n";
}
```

Un `if-else` sceglie uno dei due blocchi:

```cpp
if (saldo >= importo) {
    std::cout << "Pagamento approvato\n";
} else {
    std::cout << "Fondi insufficienti\n";
}
```

| Parte | Idea pratica | Perché c'è |
| :--- | :--- | :--- |
| Condizione | Un confronto che vale vero o falso | Decide il percorso |
| `if` | Ramo per il caso vero | Esegue l'azione consentita |
| `else` | Ramo per il caso falso | Gestisce l'alternativa |
| `{ }` | Confini del blocco | Tiene insieme tutte le istruzioni del ramo |

---

### 🧭 Prima del laboratorio: seguire il flusso

```text @plantUML
@startuml
skinparam monochrome true
skinparam shadowing false
skinparam defaultTextAlignment center
start
:Leggi saldo e importo;
if (saldo >= importo?) then (vero)
  :Sottrai l'importo;
  :Mostra "Approvato";
else (falso)
  :Mostra "Negato";
endif
:Continua dopo il bivio;
stop
@enduml
```

Operatori utili per confrontare valori già noti:

| Operatore | Significato | Esempio |
| :---: | :--- | :--- |
| `>` | maggiore di | `scorte > 0` |
| `<` | minore di | `scorte < 5` |
| `==` | uguale a | `pinInserito == PIN_SEGRETO` |
| `>=` | maggiore o uguale | `saldo >= importo` |

Non confondere `==`, che confronta, con `=`, che assegna un valore.

---

### 🔬 Laboratorio PRIMM: autorizzazione di un pagamento POS

Il terminale deve decidere se il saldo disponibile basta per una spesa.

#### 1. PREDICT (Prevedi)

```cpp
double saldoDisponibile = 45.00;
double importoSpesa = 62.50;

if (saldoDisponibile >= importoSpesa) {
    std::cout << "Approvato\n";
} else {
    std::cout << "Negato\n";
}
```

**Domanda 1**

Quale ramo viene eseguito con saldo `45.00` e spesa `62.50`?

[( )] Entrambi i rami, uno dopo l'altro
[( )] Il ramo `if`, perché ogni pagamento viene approvato
[(X)] Il ramo `else`, perché il saldo non è sufficiente

**Domanda 2**

Perché `saldoDisponibile >= importoSpesa` è una condizione utile per il POS?

[(X)] Confronta i due importi e produce vero solo quando il saldo basta
[( )] Trasforma i due importi in messaggi di testo
[( )] Somma automaticamente il saldo e la spesa

**Domanda 3**

Che cosa succede se saldo e importo valgono entrambi `45.00`?

[( )] La condizione è falsa perché due valori uguali non possono essere confrontati
[(X)] La condizione è vera perché `>=` include anche l'uguaglianza
[( )] Il programma esegue sempre il ramo `else` in caso di parità

**Domanda 4**

Perché le graffe sono importanti nell'esempio?

[(X)] Raggruppano tutte le istruzioni che appartengono a ciascun ramo
[( )] Sostituiscono la condizione tra parentesi
[( )] Servono solo a rendere il codice più colorato nell'editor

**Domanda 5**

Quale risultato produce un `if` semplice quando la condizione è falsa?

[( )] Ripete la condizione finché diventa vera
[( )] Esegue automaticamente il blocco `else`, anche se non esiste
[(X)] Salta il suo blocco e continua con l'istruzione successiva

#### 2. RUN (Esegui)

Digita il programma completo e confronta l'output con la tua previsione.

```cpp
/**
 * @file autorizzazione_pos.cpp
 * @brief Verifica se un pagamento può essere autorizzato.
 */
#include <iostream>

/**
 * @brief Controlla il saldo e comunica l'esito della transazione.
 * @return int Codice di uscita: 0 indica terminazione corretta.
 */
int main() {
    /// Il saldo rappresenta il credito realmente disponibile sul conto.
    double saldoDisponibile = 45.00;
    /// L'importo è decimale perché un pagamento può avere centesimi.
    double importoSpesa = 62.50;

    std::cout << "=== TERMINALE PAGAMENTI POS ===\n";
    std::cout << "Importo richiesto: " << importoSpesa << " EUR\n";

    if (saldoDisponibile >= importoSpesa) {
        saldoDisponibile = saldoDisponibile - importoSpesa;
        std::cout << "TRANSAZIONE APPROVATA\n";
        std::cout << "Nuovo saldo: " << saldoDisponibile << " EUR\n";
    } else {
        std::cout << "TRANSAZIONE NEGATA\n";
        std::cout << "Credito insufficiente\n";
    }

    std::cout << "Operazione conclusa.\n";
    return 0;
}
```
@LIA.cpp

Con i valori iniziali la condizione è falsa, quindi compare
`TRANSAZIONE NEGATA`.

#### 3. INVESTIGATE (Indaga)

Dopo il Run, ricostruisci l'ordine delle istruzioni e spiega perché il saldo
non cambia nel caso negato.

```cpp
double saldoDisponibile = 45.00;
double importoSpesa = 62.50;

if (saldoDisponibile >= importoSpesa) {
    saldoDisponibile = saldoDisponibile - importoSpesa;
    std::cout << "Approvato\n";
} else {
    std::cout << "Negato\n";
    std::cout << "Mancano " << importoSpesa - saldoDisponibile << " euro\n";
}
```

**Domanda 1**

Qual è il primo passaggio eseguito quando il programma arriva all'if?

[( )] Esegue prima tutte le istruzioni dentro le graffe
[(X)] Confronta `saldoDisponibile` con `importoSpesa`
[( )] Sottrae sempre la spesa dal saldo

**Domanda 2**

Perché il saldo non viene sottratto nel caso `45.00` contro `62.50`?

[( )] Il ramo `else` annulla sempre tutte le variabili del programma
[( )] I numeri decimali non possono essere sottratti in C++
[(X)] La sottrazione si trova nel ramo `if`, che non viene eseguito quando la condizione è falsa

**Domanda 3**

Quale valore viene calcolato dall'espressione `importoSpesa - saldoDisponibile`?

[( )] `-17.50`, perché il saldo viene sempre scritto per primo
[(X)] `17.50`, cioè l'importo ancora mancante
[( )] `107.50`, perché i due importi vengono sommati

**Domanda 4**

Perché, dopo il blocco `if-else`, il programma può eseguire altre istruzioni?

[(X)] Il bivio sceglie un ramo, poi il flusso continua dopo le graffe
[( )] Il programma esce da `main` ogni volta che incontra `else`
[( )] Le graffe trasformano il bivio in un ciclo

**Domanda 5**

Che cosa accade con questo codice? `if (saldoDisponibile >= importoSpesa); { std::cout << "Approvato"; }`

[(X)] Il punto e virgola chiude subito l'if, quindi il blocco successivo non è più controllato
[( )] Il compilatore interpreta il punto e virgola come un ramo `else`
[( )] Il punto e virgola rende la condizione più precisa

| Passo | Cosa osservi | Stato |
| :---: | :--- | :--- |
| 1 | Il programma confronta `45.00 >= 62.50` | `false` |
| 2 | Salta il blocco `if` | Nessuna sottrazione |
| 3 | Entra nel blocco `else` | Stampa transazione negata |
| 4 | Esce dal bivio | Stampa operazione conclusa |

La sottrazione è dentro il ramo `if`: viene eseguita soltanto quando il
confronto è vero. Le istruzioni dopo le graffe appartengono invece al flusso
comune e vengono eseguite dopo il ramo scelto.

Evita questo errore logico:

```cpp
if (saldoDisponibile >= importoSpesa);
{
    std::cout << "Approvato\n";
}
```

Il punto e virgola chiude subito l'`if`; il blocco successivo non è più
controllato dalla condizione. Il programma può compilare, ma il comportamento
non è quello desiderato.

> 🔗 **Ispezione facoltativa:** copia il programma in
> [Python Tutor C++](https://pythontutor.com/cpp.html) e osserva quale ramo
> viene attraversato.

#### 4. MODIFY (Modifica)

Prima di modificare, prevedi l'effetto di una sola modifica per volta.

```cpp
double saldoDisponibile = 45.00;
double importoSpesa = 62.50;

if (saldoDisponibile >= importoSpesa) {
    std::cout << "Approvato\n";
} else {
    std::cout << "Negato\n";
}
```

**Domanda 1**

Quale modifica fa approvare la spesa di `62.50` con saldo `100.00`?

[( )] Spostare il messaggio "Negato" dentro il ramo `if`
[(X)] Cambiare `saldoDisponibile` in `100.00`
[( )] Cambiare `>=` in `<=`

**Domanda 2**

Quale modifica permette di mostrare anche il nuovo saldo dopo un pagamento approvato?

[(X)] Aggiungere una stampa nel ramo `if` dopo la sottrazione
[( )] Aggiungere la stampa nel ramo `else` prima del confronto
[( )] Sostituire `std::cout` con `std::cin`

**Domanda 3**

Che effetto ha cambiare `>=` in `>` quando saldo e spesa sono uguali?

[( )] Il pagamento resta approvato perché i due operatori sono equivalenti
[(X)] Il pagamento diventa negato, perché l'uguaglianza non soddisfa più la condizione
[( )] Il programma esegue entrambi i rami

**Domanda 4**

Quale modifica aggiunge un avviso per una scorta sotto cinque pezzi senza creare un secondo ramo obbligatorio?

[(X)] Aggiungere un secondo `if` semplice con condizione `scorte < 5`
[( )] Mettere la quantità dentro una stringa stampata
[( )] Aggiungere sempre `else` al primo `if` del pagamento

**Domanda 5**

Perché conviene modificare una sola condizione alla volta?

[( )] Perché `if` funziona soltanto prima della prima modifica
[( )] Perché un programma C++ può contenere una sola condizione
[(X)] Per capire quale cambiamento ha prodotto il nuovo ramo eseguito

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>

int main() {
    double saldoDisponibile = 45.00;
    double importoSpesa = 62.50;

    if (saldoDisponibile >= importoSpesa) {
        std::cout << "Approvato\n";
    } else {
        std::cout << "Negato\n";
    }

    return 0;
}
```

</details>

**Modifica A — pagamento approvato**

Cambia `saldoDisponibile` in `100.00`. Ricompila e verifica che venga eseguito
il ramo `if`.

**Modifica B — mostra il nuovo saldo**

Nel ramo `if`, sottrai l'importo e stampa `saldoDisponibile` dopo la
sottrazione. Non aggiungere la stampa nel ramo `else`.

**Modifica C — prova il caso di uguaglianza**

Imposta entrambi i valori a `45.00`. Prevedi il risultato: `>=` include anche
il caso in cui saldo e importo siano uguali.

#### 5. MAKE (Crea)

**Scenario aziendale:** il responsabile sicurezza deve controllare l'accesso
a un caveau aziendale.

Crea `controllo_caveau.cpp` rispettando tutti i requisiti:

1. Dichiara `const int PIN_SEGRETO = 4821`.
2. Dichiara `int pinInserito = 4821`.
3. Confronta i due valori con `==`.
4. Usa un solo `if-else` con graffe.
5. Se il PIN è corretto, stampa `ACCESSO CONSENTITO`.
6. Altrimenti, stampa `ACCESSO NEGATO`.
7. Inserisci un commento `///` che spieghi perché il PIN deve essere confrontato prima dell'accesso.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
/**
 * @brief Controllo accessi a un caveau aziendale.
 */
#include <iostream>

int main() {
    const int PIN_SEGRETO = 4821;
    /// TODO: spiega perché il codice deve essere confrontato prima dell'accesso.
    // TODO: dichiara pinInserito e scrivi l'if-else.
    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

- [ ] `if` esegue un blocco solo quando la condizione è vera.
- [ ] `if-else` sceglie un solo ramo tra vero e falso.
- [ ] Uso sempre le graffe per rendere chiaro il blocco controllato.
- [ ] `==` confronta; `=` assegna.
- [ ] Non metto `;` subito dopo la condizione.
- [ ] Dopo il ramo scelto, il flusso continua con le istruzioni successive.

---

### ➡️ Prossimo passo nel percorso

Quando le alternative diventano più di due, un solo bivio non basta. Nel
prossimo capitolo del percorso Fondamenti, `11_bivi_complessi_e_regole_if`,
costruirai catene `if / else if / else` per gestire fasce di sconto e stati
diversi di un ordine.


## 🌲 Scaglioni ordinati: `if`, `else if` ed `else`

Nel capitolo precedente hai imparato a scegliere tra due strade. Nei contesti
aziendali, però, le alternative possono essere più di due: fasce di sconto,
livelli di fido, classi di rischio o aliquote fiscali.

Una catena `if / else if / else` permette di controllare più fasce in ordine e
di sceglierne una sola.

> 💡 **Metafora:** Immagina un nastro di smistamento logistico. Ogni sensore
> controlla una soglia; il primo sensore che riconosce il pacco lo devia verso
> la sua corsia. I sensori successivi non vedono più quel pacco: per questo
> l'ordine delle soglie decide il risultato.

**In questa lezione non** gestiamo ancora cicli o ripetizioni e non introduciamo
`switch`. Ci concentriamo su una sola classificazione ordinata, controllata
dall'alto verso il basso.

---

### 🎯 Obiettivi di apprendimento

Alla fine di questa lezione sei in grado di:

- ordinare soglie in una catena `if / else if / else` dalla più alta alla più bassa;
- prevedere quale sia il primo ramo vero e tracciare i rami saltati;
- assegnare un solo risultato esclusivo a un dato in una fascia;
- verificare il comportamento ai confini delle soglie.

---

### ⚙️ Prima del laboratorio: la scala delle fasce

```cpp
if (fatturato >= 50000.0) {
    sconto = 0.15;
} else if (fatturato >= 20000.0) {
    sconto = 0.10;
} else if (fatturato >= 5000.0) {
    sconto = 0.05;
} else {
    sconto = 0.0;
}
```

| Parte | Idea pratica | Perché c'è |
| :--- | :--- | :--- |
| Primo `if` | Controlla la soglia più alta | Protegge la fascia più restrittiva |
| `else if` | Prova la soglia successiva solo se prima era falsa | Aggiunge un'alternativa |
| Ultimo `else` | Gestisce tutti i valori rimasti | Evita casi senza classificazione |
| Primo ramo vero | Ferma la catena | Le fasce sono esclusive |

Con soglie `>= 50000`, `>= 20000` e `>= 5000`, l'ordine corretto è dal valore
più alto al più basso. Un cliente con fatturato `60000` deve essere classificato
Platinum, non fermarsi prima nella fascia Gold.

---

### 🧭 Prima del laboratorio: seguire il flusso

```text @plantUML
@startuml
skinparam monochrome true
skinparam shadowing false
skinparam defaultTextAlignment center
start
:Leggi fatturato;
if (fatturato >= 50000?) then (sì)
  :Platinum;
elseif (fatturato >= 20000?) then (sì)
  :Gold;
elseif (fatturato >= 5000?) then (sì)
  :Silver;
else (no)
  :Nessuna fascia;
endif
:Stampa il risultato;
stop
@enduml
```

Il programma non cerca “tutte le condizioni vere”: cerca il primo ramo vero.
Questo rende la catena adatta a classificazioni in cui ogni dato deve ricevere
una sola fascia.

---

### 🔬 Laboratorio PRIMM: fasce sconto cliente

Un gestionale assegna una fascia sconto in base al fatturato annuale di un
cliente.

#### 1. PREDICT (Prevedi)

```cpp
double fatturato = 25000.0;

if (fatturato >= 50000.0) {
    std::cout << "Platinum\n";
} else if (fatturato >= 20000.0) {
    std::cout << "Gold\n";
} else if (fatturato >= 5000.0) {
    std::cout << "Silver\n";
} else {
    std::cout << "Nessuna fascia\n";
}
```

**Domanda 1**

Quale fascia viene scelta con `fatturato = 25000.0`?

[( )] Silver, perché il programma sceglie sempre l'ultima condizione vera
[( )] Platinum, perché ogni valore positivo entra nella fascia più alta
[(X)] Gold, perché il fatturato non raggiunge 50000 ma supera 20000

**Domanda 2**

Perché la soglia `50000.0` deve essere controllata prima di `20000.0`?

[( )] Le soglie più piccole non possono essere scritte dopo quelle grandi
[(X)] Un fatturato di 60000 deve fermarsi nella fascia Platinum prima di raggiungere Gold
[( )] Il compilatore esegue sempre le condizioni dall'alto verso il basso numerico

**Domanda 3**

Che cosa succede dopo che una condizione della catena risulta vera?

[(X)] Viene eseguito quel ramo e le condizioni successive vengono saltate
[( )] Il programma torna alla prima condizione per controllarla di nuovo
[( )] Vengono eseguiti anche tutti gli `else if` successivi

**Domanda 4**

Quale ruolo ha l'ultimo `else` nella scala?

[( )] Rende vere tutte le condizioni precedenti
[(X)] Gestisce il caso in cui nessuna soglia precedente sia stata raggiunta
[( )] Ripete il controllo della soglia più alta

**Domanda 5**

Perché le fasce di sconto sono un buon esempio di `else if`?

[( )] Le fasce non hanno bisogno di confronti tra numeri
[(X)] Un cliente deve ricevere una sola fascia tra quelle definite
[( )] Ogni cliente deve ricevere tutti gli sconti contemporaneamente

#### 2. RUN (Esegui)

Digita il programma completo e confronta la fascia ottenuta con la tua
previsione.

```cpp
/**
 * @file fasce_sconto_cliente.cpp
 * @brief Classifica un cliente in una fascia sconto esclusiva.
 */
#include <iostream>
#include <string>

/**
 * @brief Assegna una fascia in base al fatturato annuale.
 * @return int Codice di uscita: 0 indica terminazione corretta.
 */
int main() {
    /// Il nome identifica il cliente nel prospetto aziendale.
    std::string ragioneSociale = "Alpha Logistica Srl";
    /// Il fatturato decide la fascia commerciale.
    double fatturato = 32500.0;
    double sconto = 0.0;
    std::string fascia = "Nessuna";

    if (fatturato >= 50000.0) {
        sconto = 0.15;
        fascia = "Platinum";
    } else if (fatturato >= 20000.0) {
        sconto = 0.10;
        fascia = "Gold";
    } else if (fatturato >= 5000.0) {
        sconto = 0.05;
        fascia = "Silver";
    } else {
        sconto = 0.0;
        fascia = "Nessuna";
    }

    std::cout << "Cliente: " << ragioneSociale << "\n";
    std::cout << "Fatturato: " << fatturato << " euro\n";
    std::cout << "Fascia: " << fascia << "\n";
    std::cout << "Sconto: " << sconto * 100 << "%\n";
    return 0;
}
```
@LIA.cpp

Con `fatturato = 32500.0` il programma stampa la fascia Gold e lo sconto del
10%.

#### 3. INVESTIGATE (Indaga)

Dopo il Run, ricostruisci l'ordine dei confronti e spiega perché Silver non
viene più controllata dopo Gold.

```cpp
double fatturato = 32500.0;
double sconto = 0.0;

if (fatturato >= 50000.0) {
    sconto = 0.15;
} else if (fatturato >= 20000.0) {
    sconto = 0.10;
} else if (fatturato >= 5000.0) {
    sconto = 0.05;
} else {
    sconto = 0.0;
}
```

**Domanda 1**

Qual è il primo confronto eseguito con `fatturato = 32500.0`?

[(X)] `32500.0 >= 50000.0`, che risulta falso
[( )] `32500.0 >= 5000.0`, perché è la soglia più vicina
[( )] Il programma confronta tutte le soglie nello stesso momento

**Domanda 2**

Perché il valore finale di `sconto` è `0.10`?

[( )] Il valore iniziale 0.0 viene trasformato automaticamente in 0.10
[( )] Tutte le percentuali vengono sommate e il risultato diventa 0.10
[(X)] La prima condizione è falsa e la seconda è vera, quindi il ramo Gold assegna 0.10

**Domanda 3**

Quale ordine di verifica è corretto per `fatturato = 32500.0`?

[( )] Silver vero → Gold vero → Platinum falso
[( )] Gold vero → Silver vero → `else` eseguito
[(X)] Platinum falso → Gold vero → Silver e `else` saltati

**Domanda 4**

Che cosa accade se il fatturato vale `3000.0`?

[(X)] Tutte le soglie sono false e viene eseguito l'ultimo `else`
[( )] Il programma non esegue nessuna istruzione della catena, compreso `else`
[( )] Viene scelta Silver perché è la fascia più bassa

**Domanda 5**

Perché mettere `fatturato >= 20000.0` prima di `fatturato >= 50000.0` crea un errore logico?

[( )] La condizione 50000 diventerebbe automaticamente falsa
[(X)] Un fatturato di 60000 soddisfa subito 20000 e viene classificato Gold
[( )] Il compilatore rifiuta sempre le soglie scritte in ordine crescente

| Passo | Condizione | Esito | Azione |
| :---: | :--- | :---: | :--- |
| 1 | `32500 >= 50000` | falso | Passa a `else if` |
| 2 | `32500 >= 20000` | vero | Assegna Gold e `0.10` |
| 3 | `32500 >= 5000` | non controllata | La catena è già conclusa |
| 4 | `else` | non controllato | Esiste solo come alternativa finale |

Prova a cambiare `fatturato` in `3000.0`: tutte le soglie sono false e viene
scelta la fascia Nessuna. Prova poi `60000.0`: la prima condizione è vera e la
catena si ferma subito su Platinum.

> 🔗 **Ispezione facoltativa:** copia il programma in
> [Python Tutor C++](https://pythontutor.com/cpp.html) e osserva il percorso
> della condizione fino al primo ramo vero.

#### 4. MODIFY (Modifica)

Prima di modificare, prevedi l'effetto di una sola modifica per volta.

```cpp
if (fatturato >= 50000.0) {
    fascia = "Platinum";
} else if (fatturato >= 20000.0) {
    fascia = "Gold";
} else {
    fascia = "Nessuna";
}
```

**Domanda 1**

Quale modifica aggiunge una fascia Diamond per fatturati da `100000.0` in su?

[( )] Sostituire `else if` con un secondo `else`
[( )] Aggiungere Diamond dopo l'ultimo `else`
[(X)] Inserire un nuovo `if (fatturato >= 100000.0)` prima del controllo Platinum

**Domanda 2**

Che effetto ha mettere il controllo `>= 20000.0` prima di `>= 50000.0`?

[( )] Il programma corregge automaticamente l'ordine
[(X)] I valori da 50000 in su vengono intercettati troppo presto e classificati Gold
[( )] Le due fasce vengono assegnate insieme

**Domanda 3**

Quale modifica assegna Silver anche al valore esattamente uguale a `5000.0`?

[( )] Spostare Silver nel ramo `else` senza una condizione
[(X)] Usare `fatturato >= 5000.0` nella condizione Silver
[( )] Usare `fatturato > 5000.0` nella condizione Silver

**Domanda 4**

Quale modifica calcola l'importo dello sconto dopo aver scelto la fascia?

[( )] Moltiplicare ogni soglia prima di sapere quale ramo è vero
[( )] Usare `std::cin` al posto della variabile `sconto`
[(X)] Moltiplicare il fatturato per `sconto` dopo la catena

**Domanda 5**

Perché conviene modificare una soglia alla volta?

[(X)] Per capire quale cambiamento ha alterato la classificazione ai confini
[( )] Perché `else if` funziona soltanto con valori non decimali
[( )] Perché una catena può contenere una sola soglia in assoluto

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
if (fatturato >= 50000.0) {
    fascia = "Platinum";
} else if (fatturato >= 20000.0) {
    fascia = "Gold";
} else {
    fascia = "Nessuna";
}
```

</details>

**Modifica A — aggiungi Diamond**

Inserisci una fascia `Diamond` per fatturati almeno pari a `100000.0`.
Controllala prima di Platinum e verifica con `120000.0`.

**Modifica B — osserva l'ordine sbagliato**

Sposta temporaneamente il controllo Gold prima di Platinum. Prova con
`60000.0` e osserva perché il cliente viene classificato Gold.

**Modifica C — prova il confine**

Imposta il fatturato a `5000.0`. Verifica che la condizione `>=` includa il
valore esattamente uguale alla soglia Silver.

#### 5. MAKE (Crea)

**Scenario aziendale:** l'ufficio amministrativo prepara un prospetto
semplificato dell'imposta per una ditta.

Crea `imposte_reddito.cpp` rispettando tutti i requisiti:

1. Dichiara `std::string nomeDitta` e `double redditoImponibile`.
2. Usa una catena `if / else if / else`.
3. Usa queste fasce fiscali con aliquota unica:
   - fino a `15000`: `23%`;
   - fino a `28000`: `25%`;
   - fino a `50000`: `35%`;
   - oltre `50000`: `43%`.
4. Controlla le soglie dalla più alta alla più bassa, oppure usa condizioni
   equivalenti chiaramente ordinate.
5. Calcola `imposta = redditoImponibile * aliquota`.
6. Stampa nome ditta, reddito, aliquota e imposta stimata.
7. Inserisci un commento `///` che spieghi perché la soglia più alta deve essere considerata per prima.

Questo è un modello didattico: non rappresenta un calcolo fiscale reale
progressivo.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
/**
 * @brief Stima un'imposta con scaglioni fiscali.
 */
#include <iostream>
#include <string>

int main() {
    /// TODO: spiega perché l'ordine delle soglie evita classificazioni premature.
    // TODO: dichiara i dati, scegli l'aliquota e stampa il prospetto.
    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

- [ ] `if / else if / else` classifica un dato in alternative esclusive.
- [ ] La catena si ferma al primo ramo vero.
- [ ] Con soglie `>=`, ordino i controlli dalla soglia più alta alla più bassa.
- [ ] L'ultimo `else` gestisce tutti i valori rimasti.
- [ ] Testo sempre i confini: esattamente soglia, appena sotto e appena sopra.

---

### ➡️ Prossimo passo nel percorso

Quando la decisione dipende da un valore discreto, come un codice menu o uno
stato numerico, una lunga catena può diventare difficile da leggere. Nel
prossimo capitolo del percorso Fondamenti, `12_selezione_multipla_switch`,
organizzerai questi casi con `switch`.


## 🎛️ Lo smistatore di sportello: scegliere con `switch`

Nel capitolo precedente hai usato `if / else if` per classificare intervalli e
soglie. Quando invece la scelta è un codice preciso, come il tasto `1` di un
menu o il carattere `'U'` di una valuta, una lunga catena può diventare
verbosa.

In questi casi puoi usare `switch`: confronta un valore discreto con diversi
`case`.

> 💡 **Metafora:** Immagina un distributore ATM. Il tasto premuto è il codice
> della scelta; ogni `case` è lo sportello dell'operazione corrispondente;
> `break` è il freno che chiude lo sportello dopo l'erogazione; `default` è il
> messaggio “codice non valido” quando nessuno sportello corrisponde.

**In questa lezione non** usiamo `switch` per intervalli o confronti tra numeri
decimali, né introduciamo cicli. Limitiamo la scelta a valori discreti già
identificabili da `int` o `char`.

---

### 🎯 Obiettivi di apprendimento

Alla fine di questa lezione sei in grado di:

- distinguere una selezione discreta da una classificazione per intervalli;
- scrivere uno `switch` con `case`, `break` e `default`;
- prevedere il caso eseguito e riconoscere il fall-through;
- usare due codici distinti per attivare lo stesso blocco quando il fall-through è intenzionale.

---

### ⚙️ Prima del laboratorio: anatomia dello switch

```cpp
switch (scelta) {
    case 1:
        std::cout << "Prelievo\n";
        break;
    case 2:
        std::cout << "Versamento\n";
        break;
    default:
        std::cout << "Opzione non valida\n";
        break;
}
```

| Parte | Idea pratica | Perché c'è |
| :--- | :--- | :--- |
| `switch` | Legge un codice discreto | Organizza le alternative |
| `case` | Rappresenta un valore preciso | Collega codice e operazione |
| `break` | Esce dallo switch | Evita il fall-through involontario |
| `default` | Gestisce gli altri valori | Copre il codice non previsto |

Regole operative:

1. La scelta dello `switch` deve essere un tipo intero o carattere, come `int` o
   `char`.
2. Ogni `case` confronta un valore preciso, non un intervallo.
3. Dopo un `case` utile inserisci `break`, salvo un fall-through voluto.
4. Usa `if / else if` per soglie, intervalli, `double` o `std::string`.

---

### 🧭 Prima del laboratorio: il percorso della scelta

```text @plantUML
@startuml
skinparam monochrome true
skinparam shadowing false
skinparam defaultTextAlignment center
start
:Leggi il codice della scelta;
switch (scelta)
case (1)
  :Prelievo;
  :break;
case (2)
  :Versamento;
  :break;
case (3)
  :Saldo;
  :break;
case (default)
  :Opzione non valida;
  :break;
endswitch
:Continua dopo lo switch;
stop
@enduml
```

Uno `switch` cerca il `case` corrispondente. Se lo trova, esegue quel blocco;
con `break` esce subito. Se non trova corrispondenze, entra in `default`.

---

### 🔬 Laboratorio PRIMM: menu ATM

Un menu ATM deve smistare quattro codici: prelievo, versamento, visualizzazione
del saldo e uscita.

#### 1. PREDICT (Prevedi)

```cpp
int sceltaMenu = 2;

switch (sceltaMenu) {
    case 1:
        std::cout << "Prelievo\n";
        break;
    case 2:
        std::cout << "Versamento\n";
        break;
    default:
        std::cout << "Opzione non valida\n";
        break;
}
```

**Domanda 1**

Quale `case` viene selezionato con `sceltaMenu = 2`?

[( )] `case 1`, perché è il primo caso scritto
[( )] `default`, perché ogni scelta deve passare dall'alternativa finale
[(X)] `case 2`, perché il valore coincide con la sua costante

**Domanda 2**

Perché `break` è importante dopo il messaggio del `case 2`?

[( )] Fa ripartire lo switch dal primo case
[(X)] Ferma lo switch e impedisce di eseguire i case successivi
[( )] Rende uguale il valore di tutti i case

**Domanda 3**

Che cosa stampa il frammento se `sceltaMenu = 7`?

[(X)] Il messaggio del ramo `default`
[( )] Il messaggio del `case 1`, perché 7 è maggiore di 1
[( )] Tutti i messaggi dei case in ordine

**Domanda 4**

Per quale tipo di dato è adatto questo `switch`?

[(X)] Un codice discreto come un `int` o un `char`
[( )] Un intervallo continuo come un prezzo `double`
[( )] Una frase completa contenuta in `std::string`

**Domanda 5**

Che cosa può accadere se togli il `break` da `case 2`?

[( )] Il programma torna automaticamente a `case 1`
[(X)] L'esecuzione può continuare nel `case` successivo: è il fall-through
[( )] Il compilatore cancella il messaggio del `case 2`

#### 2. RUN (Esegui)

Digita il programma completo e osserva quale operazione viene selezionata.

```cpp
/**
 * @file menu_atm.cpp
 * @brief Smista una scelta tra le operazioni di uno sportello ATM.
 */
#include <iostream>

/**
 * @brief Esegue un'operazione in base a un codice intero.
 * @return int Codice di uscita: 0 indica terminazione corretta.
 */
int main() {
    /// Il codice simula il tasto premuto dal cliente.
    int sceltaMenu = 2;

    std::cout << "=== SPORTELLO ATM ===\n";
    std::cout << "1. Prelievo\n";
    std::cout << "2. Versamento\n";
    std::cout << "3. Visualizza saldo\n";
    std::cout << "0. Esci\n";
    std::cout << "Scelta registrata: " << sceltaMenu << "\n";

    switch (sceltaMenu) {
        case 1:
            std::cout << "Prelievo selezionato.\n";
            break;
        case 2:
            std::cout << "Versamento selezionato.\n";
            break;
        case 3:
            std::cout << "Visualizzazione saldo selezionata.\n";
            break;
        case 0:
            std::cout << "Arrivederci.\n";
            break;
        default:
            std::cout << "Opzione non valida.\n";
            break;
    }

    return 0;
}
```
@LIA.cpp

Con `sceltaMenu = 2` compare `Versamento selezionato.`. Il `break` impedisce
di eseguire anche il `case 3`.

#### 3. INVESTIGATE (Indaga)

Dopo il Run, ricostruisci il percorso seguito dal valore `2`.

```cpp
int sceltaMenu = 2;

switch (sceltaMenu) {
    case 1:
        std::cout << "Prelievo\n";
        break;
    case 2:
        std::cout << "Versamento\n";
        break;
    case 3:
        std::cout << "Saldo\n";
        break;
    default:
        std::cout << "Opzione non valida\n";
        break;
}
```

**Domanda 1**

Qual è il primo passaggio eseguito quando il programma arriva allo `switch`?

[(X)] Confronta il valore di `sceltaMenu` con i valori dei `case`
[( )] Esegue prima `default` come controllo di sicurezza
[( )] Esegue sempre il primo blocco e poi cerca il valore

**Domanda 2**

Perché con `sceltaMenu = 2` non viene eseguito `case 3`?

[(X)] Il `break` di `case 2` fa uscire dallo switch
[( )] I case successivi vengono ignorati perché hanno sempre numeri maggiori
[( )] Il programma esegue solo i case che contengono numeri pari

**Domanda 3**

Che cosa succede senza `break` alla fine di `case 2`?

[( )] Il programma si ferma sempre con un errore di compilazione
[( )] Viene eseguito soltanto `default`
[(X)] Dopo il messaggio di `case 2`, l'esecuzione continua nel case successivo

**Domanda 4**

Perché `default` non viene eseguito con `sceltaMenu = 2`?

[(X)] Esiste già un case corrispondente e il suo `break` chiude lo switch
[( )] Il compilatore elimina sempre `default` quando ci sono tre case
[( )] `default` funziona soltanto con valori negativi

**Domanda 5**

Perché `double sceltaMenu = 2.0;` non è adatto come espressione dello switch?

[(X)] Lo switch richiede un valore intero o carattere, non un numero decimale
[( )] I numeri con decimali non possono essere assegnati a variabili
[( )] Un double può essere usato solo per stampare prezzi

| Passo | Cosa accade | Risultato |
| :---: | :--- | :--- |
| 1 | `switch` legge `sceltaMenu` | Valore `2` |
| 2 | Confronta con `case 1` | Nessuna corrispondenza |
| 3 | Confronta con `case 2` | Corrispondenza |
| 4 | Esegue il messaggio | Versamento |
| 5 | Incontra `break` | Esce dallo switch |

Prova a cambiare `sceltaMenu` in `7`: nessun `case` coincide e viene eseguito
`default`.

Ora rimuovi temporaneamente il `break` dal `case 2`. Vedrai il fall-through:
dopo Versamento viene eseguito anche il codice del `case 3`, finché non viene
incontrato un `break`.

> 🔗 **Ispezione facoltativa:** copia il programma in
> [Python Tutor C++](https://pythontutor.com/cpp.html) e osserva il salto al
> `case` corrispondente.

#### 4. MODIFY (Modifica)

Prima di modificare, prevedi l'effetto di una sola modifica per volta.

```cpp
int sceltaMenu = 2;

switch (sceltaMenu) {
    case 1:
        std::cout << "Prelievo\n";
        break;
    case 2:
        std::cout << "Versamento\n";
        break;
    default:
        std::cout << "Opzione non valida\n";
        break;
}
```

**Domanda 1**

Quale modifica aggiunge una voce per la visualizzazione del saldo?

[( )] Aggiungere `default 3:` dopo il case 2
[(X)] Aggiungere `case 3`, stampare il messaggio e chiudere con `break`
[( )] Cambiare `switch` in `std::cout`

**Domanda 2**

Quale modifica fa eseguire lo stesso messaggio sia con codice `0` sia con codice `9`?

[( )] Duplicare `default` due volte
[( )] Scrivere `case 0 || 9:` come se fosse una condizione booleana
[(X)] Scrivere `case 0:` seguito da `case 9:` prima delle stesse istruzioni

**Domanda 3**

Che effetto ha aggiungere `break` dopo `default`?

[( )] Trasforma `default` in un ciclo
[( )] Fa eseguire di nuovo il case precedente
[(X)] Rende esplicita l'uscita dallo switch anche quando nessun case coincide

**Domanda 4**

Quale modifica mantiene il prezzo di una ricarica con i centesimi?

[( )] Memorizzare l'importo nel nome del `case`
[( )] Usare un `double` come espressione dello switch
[(X)] Usare una variabile `double` per l'importo dentro il case, senza usarla come scelta

**Domanda 5**

Perché conviene modificare un case alla volta?

[(X)] Per distinguere quale case o break ha cambiato il percorso del menu
[( )] Perché uno switch può contenere un solo case in assoluto
[( )] Perché `break` funziona solo nel primo case scritto

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
switch (sceltaMenu) {
    case 1:
        std::cout << "Prelievo\n";
        break;
    default:
        std::cout << "Opzione non valida\n";
        break;
}
```

</details>

**Modifica A — aggiungi il saldo**

Aggiungi `case 3`, stampa `Saldo selezionato.` e chiudi con `break`.

**Modifica B — due codici per uscire**

Fai eseguire lo stesso messaggio ai codici `0` e `9` con fall-through
intenzionale:

```cpp
case 0:
case 9:
    std::cout << "Arrivederci.\n";
    break;
```

**Modifica C — prova il tipo sbagliato**

Sostituisci temporaneamente la scelta con:

```cpp
double sceltaMenu = 2.0;
```

Ricompila e osserva l'errore: lo `switch` non accetta un numero decimale come
valore di selezione.

#### 5. MAKE (Crea)

**Scenario aziendale:** un POS deve convertire un importo estero in euro in
base al codice della valuta selezionata.

Crea `cambio_valute.cpp` rispettando tutti i requisiti:

1. Dichiara `double importoValutaEstera = 120.00`.
2. Dichiara `char codiceValuta = 'U'`.
3. Usa uno `switch` sul codice della valuta.
4. Gestisci `U/u` con tasso `0.92`, `G/g` con `1.18`, `J/j` con `0.0061`
   e `S/s` con `1.05`.
5. Usa il fall-through intenzionale per maiuscole e minuscole.
6. Usa `default` per stampare `Valuta non supportata`.
7. Per i codici validi, calcola e stampa il controvalore in euro.
8. Inserisci commenti `///` per spiegare perché i tassi sono associati ai case.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
/**
 * @brief Conversione di una valuta estera in euro al POS.
 */
#include <iostream>

int main() {
    /// TODO: spiega perché il tasso dipende dalla valuta selezionata.
    // TODO: dichiara importo e codice, poi scrivi lo switch.
    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

- [ ] `switch` seleziona valori discreti, come `int` e `char`.
- [ ] `case` rappresenta un valore preciso, non un intervallo.
- [ ] `break` chiude il ramo e previene il fall-through involontario.
- [ ] `default` gestisce i codici non previsti.
- [ ] Il fall-through può essere intenzionale, per esempio per `U` e `u`.
- [ ] Per soglie, intervalli, `double` e `std::string` uso `if / else if`.

---

### ➡️ Prossimo passo nel percorso

Finora il programma ha seguito un percorso oppure ha scelto un caso. Nel
prossimo capitolo del percorso Fondamenti, `13_ciclo_while`, imparerai a
ripetere un'azione finché una condizione resta vera.


## 🔄 Il nastro della cassa: ripetere con il ciclo `while`

Quanti articoli ha un cliente? Tre, dodici, settantacinque: spesso non lo sai
prima di iniziare. Con variabili separate dovresti preparare `prezzo1`,
`prezzo2`, `prezzo3` e sperare che bastino.

Il ciclo `while` permette di ripetere lo stesso blocco finché una condizione
rimane vera.

> 💡 **Metafora:** Immagina il nastro della cassa. Finché arriva un articolo,
> il nastro avanza e il totale cresce. Quando arriva il separatore con valore
> sentinella, il nastro si ferma e viene emesso lo scontrino. Se il carrello è
> già vuoto all'inizio, il nastro non fa neppure un giro.

**In questa lezione non** introduciamo ancora `for`, `do-while` o strumenti
per interrompere manualmente un ciclo con `break`. Ci concentriamo sul ciclo
controllato in testa da una sentinella.

---

### 🎯 Obiettivi di apprendimento

Alla fine di questa lezione sei in grado di:

- distinguere inizializzazione, condizione e aggiornamento di un ciclo `while`;
- tracciare il valore della condizione prima e dopo ogni iterazione;
- leggere dati fino a una sentinella senza elaborarla;
- riconoscere i rischi di un ciclo infinito quando la variabile controllata non viene aggiornata.

---

### ⚙️ Prima del laboratorio: i tre ingredienti

Il `while` controlla la condizione **prima** di entrare nel corpo:

```cpp
double prezzo = 0.0;
std::cin >> prezzo;

while (prezzo != 0.0) {
    totale = totale + prezzo;
    std::cin >> prezzo;
}
```

| Ingrediente | Ruolo | Se manca |
| :--- | :--- | :--- |
| Inizializzazione | Prepara il valore prima del ciclo | La condizione parte da uno stato imprevedibile |
| Condizione | Decide se entrare e ripetere | Il corpo non sa quando fermarsi |
| Aggiornamento | Cambia il valore controllato | Può nascere un ciclo infinito |

Una sentinella è un valore speciale che indica “basta”. Non è un dato da
elaborare, quindi non deve entrare nel totale.

---

### 🧭 Prima del laboratorio: controllo in testa

```text @plantUML
@startuml
skinparam monochrome true
skinparam shadowing false
skinparam defaultTextAlignment center
start
:Leggi il primo prezzo;
while (prezzo != sentinella?) is (sì)
  :Somma il prezzo;
  :Incrementa il contatore;
  :Leggi il prezzo successivo;
endwhile (no)
:Stampa il riepilogo;
stop
@enduml
```

Con input `12.50`, `3.20`, `0.0`:

| Valore letto | Condizione | Azione |
| :---: | :---: | :--- |
| `12.50` | vera | Somma e conta |
| `3.20` | vera | Somma e conta |
| `0.0` | falsa | Ferma il ciclo, non sommare |

---

### 🔬 Laboratorio PRIMM: scontrino a nastro

Accumula i prezzi finché l'utente inserisce `0.0`, la sentinella di fine
spesa.

#### 1. PREDICT (Prevedi)

```cpp
int n = 0;

while (n > 5) {
    std::cout << "Elaborazione\n";
    n = n + 1;
}
```

**Domanda 1**

Quante volte viene stampata la parola `Elaborazione`?

[( )] Cinque volte, perché il ciclo arriva fino a 5
[(X)] Zero volte, perché la condizione `0 > 5` è falsa già all'inizio
[( )] Una volta, perché ogni `while` esegue almeno un giro

**Domanda 2**

Perché il corpo del `while` non viene eseguito in questo esempio?

[( )] La stampa dentro il ciclo è vietata
[( )] La variabile `n` viene automaticamente cancellata
[(X)] Il `while` controlla la condizione prima di entrare nel corpo

**Domanda 3**

Quale ruolo ha `n = n + 1;` dentro il ciclo?

[( )] Riporta sempre `n` al valore iniziale
[( )] Decide da sola quale testo stampare
[(X)] Fa evolvere la variabile che può rendere falsa la condizione

**Domanda 4**

Quale elemento serve per fermare un ciclo che legge articoli fino a `0`?

[( )] Una costante che deve essere sempre uguale a 1
[( )] Un `switch` dentro ogni iterazione
[(X)] Un valore sentinella e una condizione che lo riconosce

**Domanda 5**

Perché un `while` può eseguire zero iterazioni?

[( )] Un ciclo esegue il corpo solo quando contiene `std::cin`
[( )] Il compilatore sceglie casualmente se saltare il primo giro
[(X)] La condizione può essere falsa prima del primo ingresso nel corpo

#### 2. RUN (Esegui)

Digita il programma completo. Inserisci uno o più prezzi e termina con `0`.

```cpp
/**
 * @file scontrino_nastro.cpp
 * @brief Accumula prezzi fino alla sentinella 0.0.
 */
#include <iostream>

/**
 * @brief Legge gli articoli e stampa totale e numero di pezzi.
 * @return int Codice di uscita: 0 indica terminazione corretta.
 */
int main() {
    /// Il totale raccoglie solo i prezzi validi dello scontrino.
    double totaleSpesa = 0.0;
    /// Il contatore serve a descrivere quante righe sono state registrate.
    int numeroArticoli = 0;
    double prezzoArticolo = 0.0;

    std::cout << "Prezzo articolo (0 per terminare): ";
    std::cin >> prezzoArticolo;

    while (prezzoArticolo != 0.0) {
        totaleSpesa = totaleSpesa + prezzoArticolo;
        numeroArticoli = numeroArticoli + 1;
        std::cout << "Prezzo articolo (0 per terminare): ";
        std::cin >> prezzoArticolo;
    }

    std::cout << "=== SCONTRINO ===\n";
    std::cout << "Articoli: " << numeroArticoli << "\n";
    std::cout << "Totale: " << totaleSpesa << " EUR\n";
    return 0;
}
```
@LIA.cpp

Prova con:

```text
12.50
3.20
0
```

Il totale deve essere `15.70`: lo `0` serve a fermare il ciclo e non è un
prezzo.

#### 3. INVESTIGATE (Indaga)

Dopo il Run, ricostruisci l'ordine delle letture e degli aggiornamenti.

```cpp
double totaleSpesa = 0.0;
int numeroArticoli = 0;
double prezzoArticolo = 12.50;

while (prezzoArticolo != 0.0) {
    totaleSpesa = totaleSpesa + prezzoArticolo;
    numeroArticoli = numeroArticoli + 1;
    prezzoArticolo = 0.0;
}
```

**Domanda 1**

Quale condizione permette al ciclo di entrare nel corpo al primo controllo?

[( )] La condizione non viene controllata al primo giro
[( )] `0.0 != 12.50`, che viene controllata dopo il corpo
[(X)] `12.50 != 0.0`, che è vera

**Domanda 2**

Perché dopo il giro il totale vale `12.50`?

[( )] Il ciclo aggiunge sempre due volte il primo prezzo
[( )] La sentinella `0.0` viene conteggiata come prezzo
[(X)] Il prezzo viene sommato prima che la variabile sia aggiornata a `0.0`

**Domanda 3**

Perché il secondo controllo non entra nel corpo?

[( )] Il totale non può essere aggiornato più di una volta
[( )] Il ciclo si ferma dopo un giro indipendentemente dalla condizione
[(X)] L'aggiornamento porta `prezzoArticolo` alla sentinella e rende falsa la condizione

**Domanda 4**

Quale valore non deve essere sommato in un ciclo con sentinella `0.0`?

[( )] Il primo prezzo valido inserito
[( )] Ogni prezzo maggiore di zero
[(X)] La sentinella `0.0`, perché serve solo a indicare la fine

**Domanda 5**

Che cosa rischi se rimuovi l'aggiornamento di `prezzoArticolo`?

[( )] Il ciclo esegue automaticamente il ramo `else`
[( )] La variabile diventa subito uguale alla sentinella
[(X)] La condizione può restare vera e il ciclo può diventare infinito

| Momento | `prezzoArticolo` | Condizione | Totale |
| :--- | :---: | :---: | :---: |
| Primo controllo | `12.50` | vera | `0.00` |
| Dopo il primo corpo | `3.20` | prossimo controllo | `12.50` |
| Dopo il secondo corpo | `0.0` | prossimo controllo falsa | `15.70` |
| Uscita | `0.0` | falsa | `15.70` |

Il controllo è in testa: quando il valore è `0.0`, il corpo non viene più
eseguito. Se rimuovi la nuova lettura dentro il ciclo, `prezzoArticolo` resta
uguale e la condizione può rimanere vera per sempre.

> 🔗 **Ispezione facoltativa:** copia il programma in
> [Python Tutor C++](https://pythontutor.com/cpp.html) e osserva prezzo, totale
> e contatore a ogni iterazione.

#### 4. MODIFY (Modifica)

Prima di modificare, prevedi l'effetto di una sola modifica per volta.

```cpp
double prezzoArticolo = 12.50;
double totaleSpesa = 0.0;

while (prezzoArticolo != 0.0) {
    totaleSpesa = totaleSpesa + prezzoArticolo;
    std::cin >> prezzoArticolo;
}
```

**Domanda 1**

Quale modifica permette di contare anche il numero degli articoli?

[(X)] Dichiarare un contatore e incrementarlo dentro il corpo, prima della nuova lettura
[( )] Aggiungere il contatore dopo il ciclo senza aggiornarlo
[( )] Sostituire `while` con `switch`

**Domanda 2**

Dove devi inserire la nuova lettura se vuoi continuare a chiedere prezzi?

[(X)] Nel corpo del ciclo, così la condizione può cambiare al giro successivo
[( )] Solo prima del `while`, perché il corpo non può leggere dati
[( )] Dopo `return 0`, quando il programma è già terminato

**Domanda 3**

Che cosa succede se cambi la sentinella da `0.0` a `-1.0`?

[( )] Il valore `-1.0` viene automaticamente trasformato in `0.0`
[( )] Il ciclo termina sempre dopo il primo prezzo positivo
[(X)] Il ciclo continua finché il prezzo non diventa `-1.0`, che non viene sommato

**Domanda 4**

Quale modifica evita di sommare un prezzo negativo ma permette di continuare?

[( )] Mettere la lettura del prezzo fuori da `main`
[( )] Usare `-1.0` come totale iniziale
[(X)] Aggiungere un controllo nel corpo e aggiornare comunque il prossimo prezzo

**Domanda 5**

Perché conviene modificare una sola parte del ciclo alla volta?

[( )] Perché il compilatore impedisce di cambiare due righe consecutive
[(X)] Per distinguere se l'errore riguarda condizione, corpo o aggiornamento
[( )] Perché un `while` può contenere una sola istruzione

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
double prezzoArticolo = 0.0;
std::cin >> prezzoArticolo;

while (prezzoArticolo != 0.0) {
    totaleSpesa = totaleSpesa + prezzoArticolo;
    std::cin >> prezzoArticolo;
}
```

</details>

**Modifica A — conta gli articoli**

Dichiara `int numeroArticoli = 0` prima del ciclo e incrementalo dentro il
corpo, insieme al totale. La sentinella non deve aumentare il contatore.

**Modifica B — calcola la media**

Dopo il ciclo, se `numeroArticoli > 0`, calcola
`totaleSpesa / numeroArticoli`. Per ora puoi usare un `if` semplice per evitare
la divisione quando non è stato inserito alcun articolo.

**Modifica C — cambia sentinella**

Sostituisci `0.0` con `-1.0` in tutti i punti necessari. Il ciclo deve fermarsi
solo con `-1.0`, che non va sommato.

**Esperimento controllato — ciclo infinito**

Commenta temporaneamente la nuova lettura nel corpo. Il programma non riceverà
più un valore capace di fermare la condizione: interrompilo e ripristina la
lettura.

#### 5. MAKE (Crea)

**Scenario aziendale:** l'ufficio amministrativo registra le fatture dei
fornitori fino alla fine dell'importazione.

Crea `fatture_fornitori.cpp` rispettando tutti i requisiti:

1. Usa `double importo` e la sentinella `-1.0`.
2. Leggi il primo importo prima del `while`.
3. Continua finché `importo != -1.0`.
4. Non sommare la sentinella.
5. Accumula `totaleDebiti`.
6. Conta tutte le fatture e quelle rilevanti, con importo almeno `1000.0`.
7. Stampa totale, numero fatture e numero rilevanti.
8. Inserisci un commento `///` che spieghi perché la sentinella non è una fattura.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
/**
 * @brief Registra fatture fornitori fino alla sentinella -1.0.
 */
#include <iostream>

int main() {
    /// TODO: spiega perché la sentinella non deve entrare nel totale.
    // TODO: inizializza totale e contatori, leggi il primo importo.
    // TODO: scrivi il while e stampa il riepilogo.
    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

- [ ] `while` ripete il corpo mentre la condizione è vera.
- [ ] Il controllo è in testa: sono possibili zero iterazioni.
- [ ] Ogni ciclo ha inizializzazione, condizione e aggiornamento.
- [ ] Una sentinella ferma il ciclo e non va elaborata.
- [ ] Senza aggiornamento della variabile controllata può nascere un ciclo infinito.

---

### ➡️ Prossimo passo nel percorso

Quando sai già quante volte ripetere, per esempio dodici mesi o trenta righe,
`while` può diventare verboso. Nel prossimo capitolo del percorso Fondamenti,
`14_ciclo_for`, raccoglierai inizializzazione, condizione e aggiornamento in
una sola riga.


## ⏳ Il contatore compatto: ripetere con il ciclo `for`

Il `while` è utile quando non sai in anticipo quanti giri farai, come nel
registro delle fatture che termina con una sentinella. In azienda, però, molte
ripetizioni sono già note: dodici mesi, cinque anni di ammortamento, ventiquattro
rate.

Il ciclo `for` raccoglie in una sola riga inizializzazione, condizione e
aggiornamento del contatore.

> 💡 **Metafora:** Immagina il timer di una macchina industriale. Imposti:
> “parti da 1, fermati a 5, avanza di 1 a ogni scatto”. La macchina ripete il
> lavoro senza che tu debba ricordarti di aggiornare manualmente il contatore.

**In questa lezione non** introduciamo ancora il ciclo `do-while`, l'uscita
forzata con `break` o l'uso del contatore per accedere agli elementi di un
array. Ci concentriamo su ripetizioni con numero noto e sulle tre parti
dell'intestazione `for`.

---

### 🎯 Obiettivi di apprendimento

Alla fine di questa lezione sei in grado di:

- distinguere inizializzazione, condizione e aggiornamento nell'intestazione `for`;
- prevedere i valori prodotti da un contatore e il numero delle iterazioni;
- scrivere un `for` per ripetere un calcolo un numero noto di volte;
- tracciare il contatore e una quantità aggiornata dopo ogni iterazione.

---

### ⚙️ Prima del laboratorio: `for` e `while`

Questi due cicli possono esprimere la stessa logica:

```cpp
int anno = 1;
while (anno <= 5) {
    std::cout << anno << "\n";
    anno = anno + 1;
}

for (int anno = 1; anno <= 5; ++anno) {
    std::cout << anno << "\n";
}
```

| Parte del `for` | Ruolo | Quando avviene |
| :--- | :--- | :--- |
| `int anno = 1` | Inizializzazione | Una volta, prima del primo controllo |
| `anno <= 5` | Condizione | Prima di ogni iterazione |
| `++anno` | Aggiornamento | Dopo il corpo di ogni iterazione |

---

### 🧭 Prima del laboratorio: il timer dei periodi

```text @plantUML
@startuml
skinparam monochrome true
skinparam shadowing false
skinparam defaultTextAlignment center
start
:Inizializza il contatore;
while (Condizione vera?) is (sì)
  :Esegui il corpo;
  :Aggiorna il contatore;
endwhile (no)
:Continua dopo il ciclo;
stop
@enduml
```

Con `for (int anno = 1; anno <= 5; ++anno)`:

| Iterazione | Valore usato nel corpo |
| :---: | :---: |
| 1 | `1` |
| 2 | `2` |
| 3 | `3` |
| 4 | `4` |
| 5 | `5` |

Quando il contatore diventa `6`, la condizione `anno <= 5` è falsa e il corpo
non viene più eseguito.

---

### 🔬 Laboratorio PRIMM: piano di ammortamento

Un'azienda distribuisce il costo di un cespite in cinque quote annuali uguali.

#### 1. PREDICT (Prevedi)

```cpp
for (int i = 0; i < 5; ++i) {
    std::cout << i << "\n";
}
```

**Domanda 1**

Quali valori vengono stampati dal ciclo?

[( )] `1, 2, 3, 4, 5`, perché il contatore parte sempre da 1
[(X)] `0, 1, 2, 3, 4`, perché il ciclo si ferma prima di 5
[( )] `0, 1, 2, 3`, perché il ciclo esegue quattro giri

**Domanda 2**

Quante volte viene eseguito il corpo del `for`?

[( )] Sei volte, perché il valore 5 viene incluso
[(X)] Cinque volte, per i valori da 0 a 4
[( )] Una sola volta, perché `i` viene dichiarata nell'intestazione

**Domanda 3**

Perché la condizione è `i < 5` e non `i <= 5` se vuoi cinque iterazioni?

[(X)] Con `i < 5` i valori validi sono 0, 1, 2, 3 e 4
[( )] Perché il contatore viene aggiornato prima del primo giro
[( )] Perché `<=` non può mai essere usato in un ciclo

**Domanda 4**

Quale ruolo ha `++i` nell'intestazione?

[( )] Imposta `i` a zero prima di ogni giro
[( )] Decide quale testo deve stampare `std::cout`
[(X)] Aumenta il contatore dopo ogni esecuzione del corpo

**Domanda 5**

Perché un `for` è adatto a dodici mesi di un report?

[(X)] Il numero di ripetizioni è noto e il contatore può avanzare da 1 a 12
[( )] Il `for` serve soltanto per leggere dati fino a una sentinella
[( )] Un `for` è obbligatorio ogni volta che si usano numeri interi

#### 2. RUN (Esegui)

Digita il programma completo e osserva una riga per ogni anno.

```cpp
/**
 * @file ammortamento_cespite.cpp
 * @brief Calcola un piano di ammortamento a quote costanti.
 */
#include <iostream>

/**
 * @brief Stampa quota annuale e valore residuo di un cespite.
 * @return int Codice di uscita: 0 indica terminazione corretta.
 */
int main() {
    /// Il costo è la base economica da distribuire negli anni.
    const double COSTO_CESPITE = 10000.0;
    /// Il numero di anni è noto prima di iniziare il piano.
    const int NUMERO_ANNI = 5;
    /// La quota costante rende confrontabili gli anni del piano.
    const double QUOTA_ANNUA = COSTO_CESPITE / NUMERO_ANNI;
    double valoreResiduo = COSTO_CESPITE;

    std::cout << "Anno  Quota  Residuo\n";

    for (int anno = 1; anno <= NUMERO_ANNI; ++anno) {
        valoreResiduo = valoreResiduo - QUOTA_ANNUA;
        std::cout << anno << "     " << QUOTA_ANNUA
                  << "    " << valoreResiduo << "\n";
    }

    return 0;
}
```
@LIA.cpp

Il programma stampa cinque righe. Nell'ultima, il valore residuo arriva a
`0.0`.

#### 3. INVESTIGATE (Indaga)

Dopo il Run, ricostruisci l'ordine tra contatore, quota e residuo.

```cpp
const int NUMERO_ANNI = 5;
double valoreResiduo = 10000.0;
const double QUOTA_ANNUA = 2000.0;

for (int anno = 1; anno <= NUMERO_ANNI; ++anno) {
    valoreResiduo = valoreResiduo - QUOTA_ANNUA;
}
```

**Domanda 1**

Quando viene eseguita l'inizializzazione `int anno = 1`?

[( )] Solo quando il valore residuo diventa zero
[( )] Dopo ogni iterazione, per riportare l'anno a 1
[(X)] Una sola volta, prima del primo controllo della condizione

**Domanda 2**

Quale sequenza descrive correttamente un giro del `for`?

[(X)] Controllo condizione → corpo → aggiornamento del contatore
[( )] Corpo → inizializzazione → condizione → aggiornamento
[( )] Aggiornamento → corpo → condizione, senza controllo iniziale

**Domanda 3**

Perché dopo cinque iterazioni `valoreResiduo` vale `0.0`?

[( )] La costante `QUOTA_ANNUA` viene sottratta due volte al primo giro
[(X)] Ogni giro sottrae 2000 dal valore iniziale di 10000
[( )] Il `for` azzera automaticamente tutte le variabili alla fine

**Domanda 4**

Che cosa succede quando `anno` diventa `6`?

[( )] Il contatore torna automaticamente a 1
[(X)] La condizione `anno <= 5` è falsa e il ciclo termina
[( )] Il corpo viene eseguito ancora una volta per il valore finale

**Domanda 5**

Perché il numero di iterazioni è prevedibile in `for (int anno = 1; anno <= 5; ++anno)`?

[( )] Il compilatore conta le righe stampate invece dei valori di `anno`
[( )] Il ciclo termina quando una variabile decimale diventa negativa
[(X)] Inizializzazione, limite e aggiornamento definiscono un percorso chiuso

| Anno | Quota sottratta | Residuo dopo il giro |
| :---: | :---: | :---: |
| 1 | `2000` | `8000` |
| 2 | `2000` | `6000` |
| 3 | `2000` | `4000` |
| 4 | `2000` | `2000` |
| 5 | `2000` | `0` |

L'inizializzazione di `anno` avviene una sola volta. Dopo ogni riga del corpo
viene eseguito `++anno`; solo allora il programma verifica se può fare un altro
giro.

> 🔗 **Ispezione facoltativa:** copia il programma in
> [Python Tutor C++](https://pythontutor.com/cpp.html) e osserva `anno` e
> `valoreResiduo` dopo ogni iterazione.

#### 4. MODIFY (Modifica)

Prima di modificare, prevedi l'effetto di una sola modifica per volta.

```cpp
for (int anno = 1; anno <= 5; ++anno) {
    std::cout << anno << "\n";
}
```

**Domanda 1**

Quale modifica stampa dodici mesi invece di cinque anni?

[( )] Cambiare `++anno` in `--anno`
[( )] Spostare `anno = 1` dentro il corpo
[(X)] Sostituire il limite `5` con `12` mantenendo `anno = 1` e `++anno`

**Domanda 2**

Quale modifica fa partire il conteggio da 0 e arrivare fino a 4?

[( )] Usare `int anno = 5; anno < 0; ++anno`
[(X)] Usare `int anno = 0; anno < 5; ++anno`
[( )] Usare `int anno = 1; anno <= 4; --anno`

**Domanda 3**

Che effetto ha cambiare `anno <= 5` in `anno < 5` in un ciclo che parte da 1?

[( )] Il ciclo esegue gli anni da 1 a 5 come prima
[( )] Il ciclo parte da zero senza modificare l'inizializzazione
[(X)] Il ciclo esegue gli anni da 1 a 4, quindi una iterazione in meno

**Domanda 4**

Quale modifica permette un conto alla rovescia da 5 a 1?

[( )] Usare `int anno = 5; anno <= 1; ++anno`
[(X)] Usare `int anno = 5; anno >= 1; --anno`
[( )] Usare `int anno = 1; anno <= 5; ++anno`

**Domanda 5**

Perché conviene modificare una sola parte dell'intestazione alla volta?

[( )] Perché un `for` può contenere una sola modifica in tutto il programma
[( )] Perché il corpo del ciclo non può essere eseguito dopo una modifica
[(X)] Per capire se il risultato è cambiato per inizializzazione, condizione o aggiornamento

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
for (int anno = 1; anno <= NUMERO_ANNI; ++anno) {
    valoreResiduo = valoreResiduo - QUOTA_ANNUA;
}
```

</details>

**Modifica A — aggiungi il fondo ammortamento**

Dichiara `double fondo = 0.0` prima del ciclo. A ogni giro aggiungi
`QUOTA_ANNUA` al fondo e stampalo insieme al residuo.

**Modifica B — usa dodici periodi**

Imposta `NUMERO_ANNI` a `12` e interpreta ogni iterazione come un mese.
Verifica che il ciclo produca esattamente dodici righe.

**Modifica C — conto alla rovescia**

Sostituisci l'intestazione con:

```cpp
for (int periodo = NUMERO_ANNI; periodo >= 1; --periodo)
```

Adatta la stampa in modo che il numero del periodo sia comprensibile.

#### 5. MAKE (Crea)

**Scenario aziendale:** l'ufficio finanziario simula la capitalizzazione
composta di un deposito aziendale.

Crea `interesse_composto.cpp` rispettando tutti i requisiti:

1. Dichiara `double capitale = 10000.00`.
2. Dichiara `const double TASSO = 0.04`.
3. Dichiara `const int ANNI = 6`.
4. Usa un `for` da `1` a `ANNI`.
5. A ogni giro calcola `interessi = capitale * TASSO`.
6. Aggiorna `capitale` aggiungendo gli interessi.
7. Stampa anno, interessi e nuovo capitale.
8. Stampa il guadagno netto finale rispetto a `10000.00`.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
/**
 * @brief Simula la capitalizzazione composta su un deposito aziendale.
 */
#include <iostream>

int main() {
    /// TODO: spiega perché il tasso resta costante nella simulazione.
    // TODO: dichiara capitale, tasso, anni e scrivi il for.
    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

- [ ] Uso `for` quando il numero di ripetizioni è noto.
- [ ] L'intestazione contiene inizializzazione, condizione e aggiornamento.
- [ ] La condizione viene controllata prima di ogni iterazione.
- [ ] Con `<` il valore limite non viene incluso; con `<=` può essere incluso.
- [ ] Per dati a sentinella e numero di giri sconosciuto resta adatto il `while`.

---

### ➡️ Prossimo passo nel percorso

A volte il corpo deve essere eseguito almeno una volta, per esempio quando
chiedi un dato prima di poter controllare se è valido. Nel prossimo capitolo
del percorso Fondamenti, `15_ciclo_do_while`, userai il ciclo `do-while`, con
il controllo in coda.


## 🔁 Garantire l'azione: validare con il ciclo `do-while`

Il `while` e il `for` controllano la condizione prima di entrare nel corpo.
A volte, però, devi compiere un'azione almeno una volta prima di poterla
controllare: mostrare un modulo, chiedere un importo o leggere un PIN.

Il `do-while` serve proprio a questo: esegue il corpo e controlla la condizione
alla fine.

> 💡 **Metafora:** Immagina un modulo online con campi obbligatori. Prima devi
> visualizzarlo e compilare una risposta; solo dopo puoi premere “Invia” e
> controllare se i dati sono validi. Se c'è un errore, il modulo torna indietro
> e lo compili di nuovo.

**In questa lezione non** introduciamo ancora `break` e `continue` per guidare
internamente il ciclo, né array o funzioni. Ci concentriamo sul controllo in
coda e sulla validazione di un singolo dato.

---

### 🎯 Obiettivi di apprendimento

Alla fine di questa lezione sei in grado di:

- distinguere il controllo in coda del `do-while` dal controllo in testa;
- prevedere il numero minimo di iterazioni di un `do-while`;
- costruire una condizione di validazione con `||` per due limiti;
- riconoscere la sintassi necessaria per chiudere il costrutto.

---

### ⚙️ Prima del laboratorio: controllo in coda

```cpp
double importo;

do {
    std::cout << "Importo (> 0): ";
    std::cin >> importo;
} while (importo <= 0.0);
```

| Costrutto | Quando controlla? | Iterazioni minime |
| :--- | :--- | :---: |
| `while` | Prima del corpo | 0 |
| `for` | Prima del corpo | 0 |
| `do-while` | Dopo il corpo | 1 |

Il punto e virgola dopo `while (importo <= 0.0);` è obbligatorio: chiude la
struttura completa del `do-while`.

---

### 🧭 Prima del laboratorio: il modulo e la verifica

```text @plantUML
@startuml
skinparam monochrome true
skinparam shadowing false
skinparam defaultTextAlignment center
start
:Mostra la richiesta;
:Leggi il dato;
while (Dato ancora non valido?) is (sì)
  :Mostra errore;
  :Leggi un nuovo dato;
endwhile (no)
:Accetta il dato;
stop
@enduml
```

Per un importo ammesso tra `1.0` e `5000.0`, il ciclo deve continuare quando
l'importo è troppo piccolo **oppure** troppo grande:

```cpp
importo < MIN_BONIFICO || importo > MAX_BONIFICO
```

Quando entrambe le condizioni di errore sono false, l'importo è valido e il
programma esce.

---

### 🔬 Laboratorio PRIMM: validazione di un bonifico

L'ufficio pagamenti deve accettare un bonifico solo se l'importo è compreso
nell'intervallo ammesso.

#### 1. PREDICT (Prevedi)

```cpp
int n = 10;

do {
    std::cout << "giro\n";
    n = n + 1;
} while (n < 5);
```

**Domanda 1**

Quante volte viene eseguito il corpo?

[( )] Cinque volte, perché il ciclo arriva fino a 5
[(X)] Una volta, perché il corpo viene eseguito prima del controllo
[( )] Zero volte, perché `10 < 5` è falso

**Domanda 2**

Perché il `do-while` è utile per chiedere un dato valido?

[( )] Controlla sempre la condizione prima della prima lettura
[(X)] Permette di chiedere il dato almeno una volta prima di controllarlo
[( )] Impedisce all'utente di inserire più di un valore

**Domanda 3**

Dove viene controllata la condizione nel `do-while`?

[( )] Solo quando il programma arriva a `return 0`
[(X)] Dopo il corpo del ciclo
[( )] Prima del corpo, come nel `while`

**Domanda 4**

Quale elemento sintattico chiude il `do-while`?

[( )] La parola `break` obbligatoria fuori dalle graffe
[(X)] Il punto e virgola dopo `while (condizione)`
[( )] Un secondo `else` dopo la condizione

**Domanda 5**

Quale situazione richiede più naturalmente un `do-while` che un `while`?

[( )] Un conteggio noto da 1 a 12
[( )] Una classificazione tra fasce di fatturato
[(X)] Un modulo che deve essere mostrato e compilato almeno una volta

#### 2. RUN (Esegui)

Digita il programma completo. Prova con `-10`, poi `0`, infine `250`.

```cpp
/**
 * @file valida_bonifico.cpp
 * @brief Richiede un importo finché non rientra nel range ammesso.
 */
#include <iostream>

/**
 * @brief Valida un importo compreso tra uno e cinquemila euro.
 * @return int Codice di uscita: 0 indica terminazione corretta.
 */
int main() {
    /// Il limite minimo impedisce bonifici nulli o negativi.
    const double MIN_BONIFICO = 1.0;
    /// Il limite massimo mantiene il controllo entro la procedura aziendale.
    const double MAX_BONIFICO = 5000.0;
    double importo = 0.0;

    do {
        std::cout << "Importo bonifico: ";
        std::cin >> importo;
        if (importo < MIN_BONIFICO || importo > MAX_BONIFICO) {
            std::cout << "Importo non valido. Riprova.\n";
        }
    } while (importo < MIN_BONIFICO || importo > MAX_BONIFICO);

    std::cout << "Bonifico accettato: " << importo << " EUR\n";
    return 0;
}
```
@LIA.cpp

Il corpo viene eseguito almeno una volta. Con `250`, il controllo finale è
falso e il programma stampa il messaggio di accettazione.

#### 3. INVESTIGATE (Indaga)

Dopo il Run, ricostruisci il percorso di ogni tentativo.

```cpp
const double MIN_BONIFICO = 1.0;
const double MAX_BONIFICO = 5000.0;
double importo = 0.0;

do {
    std::cin >> importo;
} while (importo < MIN_BONIFICO || importo > MAX_BONIFICO);
```

**Domanda 1**

Qual è il primo passaggio eseguito dal programma?

[( )] Controlla subito se `importo` è già valido
[(X)] Legge un importo dentro il corpo del `do`
[( )] Confronta prima le due costanti tra loro

**Domanda 2**

Perché con input `250` il ciclo termina dopo il primo giro?

[( )] Il primo valore inserito viene sempre considerato valido
[(X)] 250 non è minore di 1 e non è maggiore di 5000, quindi la condizione è falsa
[( )] Il `do-while` termina quando incontra un numero pari

**Domanda 3**

Che cosa succede con input `-10` seguito da `250`?

[( )] Il programma esegue il corpo solo una volta e ignora 250
[( )] Il programma accetta subito -10 perché è un numero inserito
[(X)] Il primo valore mantiene la condizione vera, quindi il programma ripete la lettura e poi accetta 250

**Domanda 4**

Perché l'operatore `||` mantiene il ciclo per un importo fuori intervallo?

[(X)] Basta che sia vera una delle due condizioni di errore: troppo piccolo o troppo grande
[( )] Converte l'importo in un valore booleano senza confrontarlo
[( )] Richiede che l'importo sia contemporaneamente minore e maggiore

**Domanda 5**

Che errore sintattico può nascere se togli il `;` dopo `while (...)`?

[( )] Il ciclo diventa automaticamente un `while` con controllo in testa
[(X)] Il compilatore segnala che manca il punto e virgola prima dell'istruzione successiva
[( )] Il programma accetta tutti gli importi senza controllarli

| Giro | `importo` | Condizione di errore | Azione |
| :---: | :---: | :---: | :--- |
| 1 | `-10` | vera | Mostra errore e ripete |
| 2 | `0` | vera | Mostra errore e ripete |
| 3 | `250` | falsa | Esce e accetta |

Il controllo arriva dopo la lettura: per questo il primo tentativo esiste anche
se il valore iniziale fosse già fuori intervallo.

Se togli il punto e virgola finale, il compilatore può segnalare un errore
simile a:

```text
error: expected ';' before 'return'
```

> 🔗 **Ispezione facoltativa:** copia il programma in
> [Python Tutor C++](https://pythontutor.com/cpp.html) e osserva il primo
> tentativo garantito.

#### 4. MODIFY (Modifica)

Prima di modificare, prevedi l'effetto di una sola modifica per volta.

```cpp
double importo = 0.0;

do {
    std::cin >> importo;
} while (importo <= 0.0);
```

**Domanda 1**

Quale modifica restringe l'intervallo agli importi tra 10 e 1000?

[( )] Sostituire la condizione con `importo == 10.0`
[(X)] Usare `importo < 10.0 || importo > 1000.0` nella condizione
[( )] Usare `importo > 10.0 || importo < 1000.0`

**Domanda 2**

Quale modifica permette al PIN di essere provato al massimo tre volte?

[( )] Rimuovere il controllo del PIN e usare solo `break`
[(X)] Aggiungere un contatore e continuare finché PIN errato e tentativi minori di 3
[( )] Inserire tre `do` uno dentro l'altro senza contatore

**Domanda 3**

Che effetto ha cambiare `importo <= 0.0` in `importo < 0.0`?

[( )] Il ciclo non esegue più il primo giro
[(X)] L'importo 0.0 viene accettato, perché non è minore di zero
[( )] L'importo 0.0 viene sempre rifiutato come prima

**Domanda 4**

Quale modifica mantiene il messaggio di errore solo per valori non validi?

[( )] Mettere il messaggio dopo `return 0`
[( )] Sostituire `std::cin` con `std::cout` nel corpo
[(X)] Mettere un `if` nel corpo che controlla lo stesso intervallo

**Domanda 5**

Perché conviene modificare una sola parte del ciclo alla volta?

[(X)] Per capire se il problema riguarda il corpo, la condizione o il punto e virgola finale
[( )] Perché ogni modifica elimina la prima iterazione
[( )] Perché un `do-while` può contenere una sola lettura in assoluto

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
do {
    std::cin >> importo;
} while (importo <= 0.0);
```

</details>

**Modifica A — restringi l'intervallo**

Cambia l'intervallo ammesso da `[1, 5000]` a `[10, 1000]`. Aggiorna entrambe
le condizioni necessarie.

**Modifica B — prova un valore valido al primo tentativo**

Inserisci subito `250`. Verifica che il corpo giri una volta e che il controllo
permetta immediatamente l'uscita.

**Modifica C — osserva la sintassi**

Rimuovi temporaneamente il punto e virgola dopo la condizione finale, compila e
leggi il messaggio del compilatore. Poi ripristinalo.

#### 5. MAKE (Crea)

**Scenario aziendale:** uno sportello deve verificare un PIN prima di
permettere l'accesso, limitando i tentativi per sicurezza.

Crea `pin_sportello.cpp` rispettando tutti i requisiti:

1. Dichiara `const int PIN_CORRETTO = 4821`.
2. Dichiara un `int pinInserito` e un contatore dei tentativi.
3. Chiedi il PIN almeno una volta con un `do-while`.
4. Continua se il PIN è errato e i tentativi sono minori di `3`.
5. Se il PIN è corretto entro tre prove, stampa `Accesso consentito`.
6. Dopo tre errori, stampa `Carta bloccata`.
7. Non rivelare il PIN corretto nei messaggi di errore.
8. Inserisci un commento `///` che spieghi perché il numero di tentativi è limitato.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
/**
 * @brief Validazione PIN sportello con massimo tre tentativi.
 */
#include <iostream>

int main() {
    const int PIN_CORRETTO = 4821;
    /// TODO: spiega perché i tentativi devono essere limitati.
    // TODO: dichiara PIN e contatore, poi scrivi il do-while.
    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

- [ ] `do-while` esegue il corpo e poi controlla la condizione.
- [ ] Il corpo viene eseguito almeno una volta.
- [ ] È adatto alla validazione di input e ai menu che devono apparire subito.
- [ ] Dopo `while (condizione)` del `do-while` metto `;`.
- [ ] Uso `while` o `for` quando zero iterazioni è un caso accettabile.

---

### ➡️ Prossimo passo nel percorso

Ora conosci i tre cicli fondamentali. Nel prossimo capitolo del percorso
Fondamenti, `16_controllo_cicli`, userai `break` e `continue` per guidare con
maggiore precisione il flusso dentro un ciclo.


## ⏹️ Uscite Anticipate: `break` e `continue` nei cicli

In un controllo aziendale non tutti i dati meritano lo stesso trattamento:
un movimento vuoto può essere ignorato, mentre un importo anomalo può rendere
inutile continuare. In C++ puoi esprimere queste due decisioni dentro un ciclo.

> 💡 **Metafora:**  
> Immagina un nastro che trasporta fatture. `continue` è il pulsante
> **“salta questa fattura”**: il nastro riparte con la successiva. `break` è
> il pulsante **“ferma il nastro”**: il controllo del lotto termina subito.

**In questa lezione non** introduciamo ancora funzioni, array di grandi
dimensioni o cicli annidati. Ci concentriamo sul flusso di un singolo ciclo e
sulla differenza tra saltare un giro e terminare il controllo.

---

### 🎯 Obiettivi di apprendimento

Alla fine di questa lezione sei in grado di:

- distinguere l'effetto di `continue` da quello di `break`;
- prevedere il percorso di un ciclo dopo un salto o un'uscita anticipata;
- tracciare il contatore e i dati elaborati nei due casi;
- usare `continue` e `break` in un controllo di movimenti con regole esplicite.

---

### ⚙️ Prima del laboratorio: due uscite diverse

| Istruzione | Effetto nel ciclo | Regola tipica |
| :--- | :--- | :--- |
| `continue` | salta il resto del giro corrente e passa al prossimo | ignora un dato vuoto o non interessante |
| `break` | esce subito dal ciclo più interno | ferma l’analisi davanti a un dato anomalo |

```cpp
for (int i = 1; i <= 5; ++i) {
    if (i == 2) continue;
    if (i == 4) break;
    std::cout << i;
}
```

Nel `for`, dopo `continue` viene comunque eseguito l’aggiornamento `++i`.
Dopo `break`, invece, il ciclo è terminato: non esiste un giro successivo.

---

### 🧭 Prima del laboratorio: leggere il flusso

Per ogni valore di `i`, il programma legge le condizioni dall’alto verso il
basso:

1. se `i == 2`, salta la stampa e passa al prossimo giro;
2. altrimenti, se `i == 4`, esce dal ciclo;
3. altrimenti, stampa `i`.

Il punto importante è **dove** si trova l’istruzione: un `continue` prima
della stampa impedisce a quella stampa di essere raggiunta.

---

### 🔬 Laboratorio PRIMM: Controllo scarti

Il ciclo simula una prima scansione di dati: alcuni valori vengono saltati,
un valore anomalo chiude il controllo.

#### 1. PREDICT (Prevedi)

Prima di eseguire il codice, scegli le risposte e spiega a parole la
differenza tra saltare un giro e terminare il ciclo:

```cpp
for (int i = 1; i <= 5; ++i) {
    if (i == 2) continue;
    if (i == 4) break;
    std::cout << i;
}
```

**Domanda 1**

Qual è l’effetto di `continue` quando `i` vale 2?

[(X)] Salta il resto del giro corrente e passa al giro successivo
[( )] Ripete il giro corrente senza aggiornare `i`
[( )] Esce definitivamente dal ciclo

**Domanda 2**

Qual è l’effetto di `break` quando `i` vale 4?

[(X)] Esce subito dal ciclo e non raggiunge il giro con `i` uguale a 5
[( )] Riporta `i` a 1 e ricomincia il ciclo
[( )] Salta solo la stampa di 4 e continua con 5

**Domanda 3**

Quale output è più coerente con il flusso del ciclo?

[(X)] `13`, perché 2 viene saltato e il ciclo termina quando arriva a 4
[( )] `1345`, perché `break` salta soltanto il numero 4
[( )] `12345`, perché i due comandi non cambiano l’output

**Domanda 4**

Perché il ciclo non stampa `2`?

[( )] Perché `break` viene eseguito due volte nello stesso giro
[( )] Perché `i` diventa automaticamente uguale a 0
[(X)] Perché `continue` viene eseguito prima di `std::cout` nel giro con `i == 2`

**Domanda 5**

In quale situazione aziendale è più adatto `break`?

[(X)] Quando un dato anomalo rende inutile o rischiosa l’analisi dei dati successivi
[( )] Quando vuoi aumentare automaticamente il valore del contatore
[( )] Quando vuoi ignorare un solo dato ma continuare con tutti gli altri

#### 2. RUN (Esegui)

Digita il programma, eseguilo e confronta l’output con la tua previsione.

```cpp
/**
 * @file controllo_scarti.cpp
 * @brief Mostra come saltare un giro e terminare un controllo.
 * @return int Codice di uscita del programma.
 */
#include <iostream>

int main() {
    for (int i = 1; i <= 5; ++i) {
        if (i == 2) {
            continue;
        }
        if (i == 4) {
            break;
        }
        std::cout << i;
    }
    std::cout << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

Dopo il Run, ricostruisci il percorso di ogni iterazione:

```cpp
for (int i = 1; i <= 5; ++i) {
    if (i == 2) continue;
    if (i == 4) break;
    std::cout << i;
}
```

**Domanda 1**

Quale sequenza di azioni avviene quando `i` vale 2?

[(X)] La prima condizione è vera, parte `continue`, non si stampa 2 e il `for` aggiorna il contatore
[( )] Si stampa 2, poi la seconda condizione interrompe il ciclo
[( )] Il ciclo termina e il valore 3 non viene mai controllato

**Domanda 2**

Perché il valore 3 viene stampato?

[( )] `break` trasforma 3 in un valore valido da stampare
[(X)] Entrambe le condizioni sono false, quindi il flusso raggiunge `std::cout`
[( )] `continue` stampa automaticamente il valore che segue quello saltato

**Domanda 3**

Dopo `continue` in questo `for`, cosa succede normalmente?

[( )] Il programma torna alla dichiarazione di `i` e la reinizializza a 1
[( )] Il programma salta direttamente alla riga dopo tutto il ciclo
[(X)] Viene eseguita l’espressione di aggiornamento `++i`, poi si controlla la condizione del ciclo

**Domanda 4**

Perché il valore 5 non viene mai stampato?

[(X)] Con `i == 4` viene eseguito `break`, che termina il ciclo prima del giro successivo
[( )] Il compilatore considera 5 un valore non stampabile dopo un `continue`
[( )] Il `for` arriva solo fino a 4 anche se la condizione dice `i <= 5`

**Domanda 5**

Se sostituisci `continue` con `break` nella condizione `i == 2`, perché l’output diventa `1`?

[( )] Il primo giro viene annullato insieme a tutti i valori già stampati
[( )] Il secondo comando `break` viene ignorato perché ce n’è già uno
[(X)] Il ciclo termina già al secondo giro, prima di poter controllare 3 e 4

| Valore di `i` | Istruzione decisiva | Effetto | Output |
| :---: | :--- | :--- | :--- |
| 1 | nessuna condizione vera | raggiunge la stampa | `1` |
| 2 | `continue` | salta la stampa e passa a `++i` | `1` |
| 3 | nessuna condizione vera | raggiunge la stampa | `13` |
| 4 | `break` | esce subito dal ciclo | `13` |
| 5 | nessun giro | il ciclo è già terminato | `13` |

Apri il programma in [Python Tutor C++](https://pythontutor.com/cpp.html):
osserva che dopo `continue` il contatore del `for` avanza, mentre dopo
`break` il flusso va direttamente alla riga dopo il ciclo.

#### 4. MODIFY (Modifica)

Prima di modificare il listato, prevedi l’effetto di ogni cambiamento:

```cpp
for (int i = 1; i <= 5; ++i) {
    if (i == 2) continue;
    if (i == 4) break;
    std::cout << i;
}
```

**Domanda 1**

Quale modifica stampa `124` e termina il ciclo dopo 4?

[( )] Cambiare `i == 4` in `i == 5` senza spostare la stampa
[(X)] Spostare `std::cout << i;` prima dei due controlli e lasciare `break` su 4
[( )] Sostituire `continue` su 2 con `break` e lasciare tutto il resto invariato

**Domanda 2**

Quale modifica salta gli importi pari ma continua a controllare gli altri?

[( )] Usare `if (importo % 2 == 0) break;` per ogni importo pari
[(X)] Usare `if (importo % 2 == 0) continue;` dentro il ciclo
[( )] Usare `if (importo / 2 == 0) continue;`

**Domanda 3**

Quale modifica fa terminare il ciclo quando trova un valore maggiore di 10000?

[( )] Inserire `if (importo > 10000) continue;` se vuoi fermare il ciclo
[(X)] Inserire `if (importo > 10000) break;` prima dell’elaborazione dell’importo
[( )] Cambiare il contatore in `importo > 10000`

**Domanda 4**

Per contare solo i movimenti effettivamente elaborati, dove conviene incrementare `validi`?

[( )] Prima di `continue`, così anche gli importi scartati vengono contati
[( )] Dopo il ciclo, una sola volta, perché il contatore si aggiorna da solo
[(X)] Dopo i controlli `continue` e `break`, nel punto in cui il movimento viene elaborato

**Domanda 5**

Perché conviene provare una modifica alla volta?

[(X)] Per capire se il cambiamento ha alterato il salto, l’uscita o il conteggio previsto
[( )] Perché in un ciclo può esistere una sola istruzione `if`
[( )] Perché `continue` e `break` funzionano solo nel primo tentativo

Parti da questo scaffold:

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>

int main() {
    for (int i = 1; i <= 5; ++i) {
        if (i == 2) continue;
        if (i == 4) break;
        std::cout << i;
    }
    return 0;
}
```

</details>

**Modifica A — cambia il punto di stop**  
Cambia solo la condizione di `break` per terminare quando `i` vale `3`.

**Modifica B — conta i dati elaborati**  
Aggiungi `int elaborati = 0;`. Incrementalo solo dopo i due controlli,
nel punto in cui il valore viene davvero elaborato e stampato.

**Modifica C — ciclo sui movimenti**  
Usa una sequenza di importi e sostituisci le condizioni su `i` con:
`continue` per `importo == 0` e `break` per `importo > 10000`.

---

#### 5. MAKE (Crea)

**Scenario aziendale — Analisi movimenti di cassa**

Scrivi `analizza_movimenti.cpp` con i seguenti requisiti chiusi:

1. Usa la sequenza `100.0, 0.0, 250.0, 12000.0, 80.0`.
2. Scorri i cinque importi con un ciclo.
3. Se l’importo vale `0.0`, usa `continue`: non stamparlo e non contarlo.
4. Se l’importo è maggiore di `10000.0`, usa `break`: interrompi l’analisi
   prima di elaborare quel movimento e quelli successivi.
5. Conta e stampa quanti movimenti validi sono stati elaborati prima dello stop.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>

int main() {
    double movimenti[] = {100.0, 0.0, 250.0, 12000.0, 80.0};
    int validi = 0;

    /// Gli zeri non rappresentano movimenti da registrare.
    // TODO: ciclo sui cinque elementi
    // TODO: continue per gli zeri
    // TODO: break per l'outlier
    // TODO: conta e stampa i movimenti validi

    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

- [ ] `continue` salta il resto dell’iterazione corrente.
- [ ] `break` termina subito il ciclo più interno.
- [ ] In un `for`, `continue` porta comunque all’aggiornamento del contatore.
- [ ] La posizione del comando rispetto alla stampa cambia il flusso osservato.
- [ ] Uso i due comandi per regole di business chiare, non per nascondere codice confuso.

---

### ➡️ Prossimo passo nel percorso

Ora sai controllare il flusso dentro un ciclo. Il prossimo capitolo del
percorso Fondamenti, `17_formattazione_contabile`, consolida presentazione dei
dati e output prima della successiva estensione sulle funzioni.


## 🖨️ La stampante fiscale: `std::fixed` e `std::setprecision`

Quando stampi un importo, `std::cout` mostra il valore in una forma tecnica. In un preventivo o in una fattura, invece, vuoi una forma regolare: due cifre dopo il punto decimale per ogni riga.

> 💡 **Metafora:**  
> Immagina una stampante fiscale. `std::fixed` seleziona la modalità “importo decimale”; `std::setprecision(2)` imposta due caselle per i centesimi. La stampante non cambia il valore del calcolo: cambia il modo in cui lo presenta.

**In questa lezione non** modifichiamo la precisione interna dei calcoli né
introduciamo arrotondamento monetario, funzioni o strutture dati. Ci limitiamo
alla rappresentazione dei valori già calcolati nello stream `std::cout`.

### 🎯 Obiettivi di apprendimento

Alla fine di questa lezione sei in grado di:

- distinguere il valore calcolato dalla forma in cui viene visualizzato;
- configurare `std::cout` con `std::fixed` e `std::setprecision`;
- prevedere l'effetto di due, tre o zero cifre decimali;
- produrre un prospetto leggibile con imponibile, IVA e totale.

---

### ⚙️ Prima del laboratorio: i due manipolatori

| Elemento | Che cosa imposta | Perché serve in contabilità |
| :--- | :--- | :--- |
| `#include <iomanip>` | Rende disponibili i manipolatori di formattazione | Il compilatore conosce `std::fixed` e `std::setprecision` |
| `std::fixed` | Notazione decimale fissa | Evita una visualizzazione tecnica o variabile |
| `std::setprecision(2)` | Due cifre dopo il punto con `fixed` | Mantiene coerenti importi e totali |

```cpp
std::cout << std::fixed << std::setprecision(2);
std::cout << 19.5;  // 19.50
```

La configurazione resta attiva per le stampe successive dello stesso `std::cout`.

---

### 🔬 Laboratorio PRIMM: il prospetto di una vendita

Il negozio registra un imponibile di `19.5` euro e applica l'IVA al 22%. Prima di eseguire il programma, osserva come verranno stampate le tre righe.

#### 1. PREDICT (Prevedi)

```cpp
#include <iostream>
#include <iomanip>

int main() {
    double imponibile = 19.5;
    std::cout << std::fixed << std::setprecision(2) << imponibile;
    return 0;
}
```

**Domanda 1**

Perché `std::fixed` è utile quando stampi un importo?

[( )] Arrotonda sempre il valore memorizzato nella variabile
[( )] Trasforma automaticamente l'importo da euro a centesimi
[(X)] Chiede di rappresentare il numero in forma decimale fissa, adatta a un prospetto

**Domanda 2**

Che cosa indica `std::setprecision(2)` insieme a `std::fixed`?

[(X)] Mostrare due cifre dopo il punto decimale
[( )] Mostrare al massimo due cifre complessive
[( )] Moltiplicare il numero per 2

**Domanda 3**

Prima del Run, quale output prevedi per `19.5`?

[(X)] 19.50
[( )] 20.00
[( )] 19.5

**Domanda 4**

Perché nel programma serve `#include <iomanip>`?

[(X)] Per rendere disponibili `std::fixed` e `std::setprecision`
[( )] Per sostituire `#include <iostream>` nelle stampe
[( )] Per dichiarare automaticamente tutte le variabili `double`

**Domanda 5**

Se scrivi `std::setprecision(2)` senza `std::fixed`, quale previsione è più corretta?

[( )] L'output avrà sempre esattamente due cifre dopo il punto
[(X)] La precisione riguarda le cifre significative, quindi non garantisce sempre due decimali
[( )] Il programma non può compilare perché `setprecision` richiede un intero positivo diverso da 2

Completa prima il quiz: concentrati sulla differenza tra **valore calcolato** e **valore visualizzato**.

#### 2. RUN (Esegui)

Ricopia ed esegui il programma. Confronta il risultato con la tua previsione.

```cpp
/**
 * @file prospetto_vendita.cpp
 * @brief Presenta un prospetto di vendita in un formato leggibile.
 */
#include <iostream>
#include <iomanip>

int main() {
    double imponibile = 19.5;
    double iva = imponibile * 0.22;
    double totale = imponibile + iva;

    std::cout << std::fixed << std::setprecision(2);
    std::cout << "Imponibile: " << imponibile << '\n';
    std::cout << "IVA 22%:    " << iva << '\n';
    std::cout << "Totale:     " << totale << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

```cpp
#include <iostream>
#include <iomanip>

int main() {
    double imponibile = 19.5;
    double iva = imponibile * 0.22;
    double totale = imponibile + iva;

    std::cout << std::fixed << std::setprecision(2);
    std::cout << "Imponibile: " << imponibile << '\n';
    std::cout << "IVA:        " << iva << '\n';
    std::cout << "Totale:     " << totale << '\n';
    return 0;
}
```

**Domanda 1**

Perché anche `iva` e `totale` vengono stampate con due decimali?

[( )] La variabile `imponibile` trasferisce il suo formato alle altre variabili
[(X)] I manipolatori restano attivi per le stampe successive dello stesso `std::cout`
[( )] Ogni `double` viene sempre stampato con due decimali in C++

**Domanda 2**

Qual è l'ordine corretto nella riga di configurazione?

[( )] Prima `std::setprecision(2)`, poi si chiude `std::cout` con un punto e virgola
[(X)] Prima `std::fixed`, poi `std::setprecision(2)`, quindi il valore da stampare
[( )] Prima il valore, poi `std::fixed` e infine `std::setprecision(2)`

**Domanda 3**

Perché il risultato di `19.5 * 0.22` può essere visualizzato come `4.29`?

[( )] La moltiplicazione viene eseguita come testo e non come numero
[( )] Il programma sostituisce sempre il valore con il numero intero più vicino
[(X)] Il formato mostra due decimali e arrotonda la rappresentazione visualizzata

**Domanda 4**

Che cosa succede se togli `#include <iomanip>` ma lasci `std::setprecision(2)`?

[( )] Il programma compila, ma `std::cout` ignora soltanto la precisione
[( )] Il valore viene automaticamente stampato come intero
[(X)] Il compilatore può segnalare che `setprecision` non è dichiarata

**Domanda 5**

Se aggiungi una stampa dopo il prospetto senza cambiare il formato, che cosa accade?

[( )] Il formato si annulla automaticamente dopo ogni riga
[( )] Il formato si applica solo alla variabile `imponibile`
[(X)] Anche quella stampa usa il formato corrente di `std::cout`, finché non lo modifichi

Perché l'impostazione compare una sola volta ma vale per tre stampe? Segui l'ordine delle istruzioni:

| Passo | Istruzione | Che cosa osservi |
| :---: | :--- | :--- |
| 1 | `imponibile = 19.5` | Il programma conserva il valore numerico |
| 2 | `iva = imponibile * 0.22` | Calcola l'IVA |
| 3 | `totale = imponibile + iva` | Calcola il totale |
| 4 | `fixed` + `setprecision(2)` | Configura la visualizzazione di `std::cout` |
| 5 | Le tre stampe | Ogni importo appare con due cifre decimali |

Con `fixed` e `setprecision(2)`, `19.5` viene mostrato come `19.50`. Il formato non arrotonda o riscrive la variabile in memoria: riguarda la stampa.

#### 4. MODIFY (Modifica)

```cpp
std::cout << std::fixed << std::setprecision(2);
std::cout << "Totale: " << totale << '\n';
```

**Domanda 1**

Quale modifica fa apparire tre cifre dopo il punto decimale?

[(X)] Sostituire `std::setprecision(2)` con `std::setprecision(3)`
[( )] Sostituire `std::fixed` con `std::setprecision(3)`
[( )] Moltiplicare `totale` per 3 prima della stampa

**Domanda 2**

Che effetto ha togliere `std::fixed` lasciando `std::setprecision(2)`?

[(X)] La precisione può indicare due cifre significative, non necessariamente due decimali
[( )] Il valore di `totale` viene cancellato
[( )] Il programma stampa sempre due zeri in più

**Domanda 3**

Quale modifica mantiene il prospetto a due decimali ma stampa prima l'etichetta `Totale`?

[( )] Mettere `std::fixed` dopo `totale` e prima dell'etichetta
[( )] Cambiare `totale` in una variabile `int`
[(X)] Spostare l'etichetta nella stessa espressione di output, prima di `totale`

**Domanda 4**

Se sostituisci `std::setprecision(2)` con `std::setprecision(0)`, quale effetto prevedi?

[( )] La stampa usa automaticamente due cifre perché gli importi sono monetari
[(X)] La stampa usa zero cifre dopo il punto e può arrotondare il valore visualizzato
[( )] Il programma entra in un ciclo infinito

**Domanda 5**

Quale modifica formatta anche la nuova variabile `sconto` con due decimali?

[( )] Inserire `std::setprecision(2)` solo dopo la stampa di `sconto`
[( )] Dichiarare `sconto` come `char`
[(X)] Stampare `sconto` con lo stesso `std::cout` dopo aver impostato `fixed` e `setprecision(2)`

Apporta una modifica alla volta e riesegui.

**Modifica A — Cambia la precisione**  
Sostituisci `std::setprecision(2)` con `std::setprecision(3)`. Controlla tutte le righe del prospetto.

**Modifica B — Togli `fixed`**  
Lascia `std::setprecision(2)` ma rimuovi `std::fixed`. Confronta il risultato e spiega perché non hai più la garanzia di due cifre dopo il punto.

**Modifica C — Aggiungi una riga**  
Dichiara `double sconto = 1.5;` e stampa `Sconto: 1.50` usando la stessa configurazione già attiva.

<details>
<summary>💡 Scaffold per le modifiche</summary>

```cpp
#include <iostream>
#include <iomanip>

int main() {
    double imponibile = 19.5;
    double iva = imponibile * 0.22;
    double totale = imponibile + iva;
    double sconto = 1.5;

    std::cout << std::fixed << std::setprecision(2);
    // TODO: stampa il prospetto e la nuova riga Sconto
    return 0;
}
```

</details>

#### 5. MAKE (Crea)

**Scenario aziendale:** l'ufficio commerciale prepara un preventivo per un cliente.

**Requisiti**:

1. Dichiara `imponibile = 125.5` e `aliquota = 0.22`.
2. Calcola `iva` e `totale` con variabili `double`.
3. Configura `std::cout` con `std::fixed` e `std::setprecision(2)`.
4. Stampa le tre etichette `Imponibile`, `IVA 22%` e `Totale`, ciascuna su una riga.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>
#include <iomanip>

int main() {
    double imponibile = 125.5;
    double aliquota = 0.22;
    double iva = imponibile * aliquota;
    double totale = imponibile + iva;

    /// Il formato uniforme rende il preventivo leggibile e confrontabile.
    // TODO: configura la stampa a due decimali
    // TODO: stampa imponibile, IVA e totale
    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

- [ ] `#include <iomanip>` rende disponibili i manipolatori di formattazione.
- [ ] `std::fixed` imposta la notazione decimale fissa.
- [ ] Con `std::fixed`, `std::setprecision(2)` mostra due cifre dopo il punto.
- [ ] La configurazione resta attiva per le stampe successive dello stesso `std::cout`.
- [ ] Il formato cambia la rappresentazione visualizzata, non il valore memorizzato.

---

### ➡️ Prossimo passo nel percorso

Ora che sai presentare bene un risultato, nel prossimo capitolo del percorso
Fondamenti, `18_ruoli_variabili_pattern_cicli`, imparerai a dare un ruolo
preciso alle variabili e a riconoscere uno schema stabile nei cicli.


## 🧭 Un ruolo per ogni variabile, uno schema per ogni ciclo

Nel percorso di laboratorio, un gestionale offre un contesto concreto per
leggere cicli già conosciuti. Molte parti del codice sembrano ripetizioni. In realtà ogni
variabile svolge un lavoro preciso: sommare, contare, conservare l'ultimo dato,
tenere il migliore trovato finora o confrontare lo stato precedente.

Riconoscere questi ruoli ti permette di leggere una soluzione già nota e
riutilizzare lo schema corretto invece di partire ogni volta da zero.

> 💡 **Metafora:**  
> Immagina una scrivania di controllo fatture. Il **contatore** annota quante
> righe sono state esaminate; l'**accumulatore** tiene il totale aperto; il
> **valore più recente** registra l'ultima fattura letta; il **valore più
> desiderato** conserva il massimo; il **precedente** serve a confrontare due
> fatture consecutive. La sentinella è il segnale rosso che chiude la serie.

**In questa lezione non** introduciamo funzioni, array o puntatori. I pattern
sono applicati a dati letti in sequenza con `while`, `for`, `if` e `do-while`.

---

### 🎯 Obiettivi di apprendimento

Alla fine di questa lezione sei in grado di:

- assegnare un ruolo osservabile a variabili che accumulano, contano, conservano il valore recente o scelgono un massimo;
- riconoscere uno schema di ciclo con sentinella, accumulo, filtro o confronto adiacente;
- tracciare i valori delle variabili prima e dopo ogni iterazione;
- adattare uno schema noto a un problema gestionale diverso.

---

### ⚙️ Prima del laboratorio: ruoli e pattern

| Ruolo | Domanda guida | Aggiornamento tipico |
| :--- | :--- | :--- |
| Valore fissato | Quale dato resta invariato durante la sequenza? | `const` o inizializzazione |
| Contatore | Quante volte o quanti elementi sono stati osservati? | `++numero` |
| Accumulatore | Qual è il risultato aggregato finora? | `totale += importo` |
| Valore più recente | Qual è stato l'ultimo dato letto? | assegnazione dalla lettura |
| Valore più desiderato | Qual è il massimo o il minimo finora? | aggiornamento condizionale |
| Precedente | Quale valore è stato letto nel passo precedente? | salva dopo il confronto |
| Flag unidirezionale | Qualcosa è accaduto almeno una volta? | da `false` a `true` |

I pattern non sono nuovi costrutti: sono combinazioni ricorrenti di variabili
e istruzioni già conosciute.

| Pattern | Controllo del ciclo | Stato principale |
| :--- | :--- | :--- |
| Conteggio noto | `for` con un contatore | contatore / accumulatore |
| Scansione fino a sentinella | `while` finché il dato non è speciale | valore più recente |
| Accumulazione | ciclo + aggiornamento dipendente dallo stato precedente | accumulatore |
| Filtro e conteggio | ciclo + `if` | contatore filtrato |
| Selezione dell'estremo | ciclo + confronto condizionale | valore più desiderato |
| Confronto adiacente | ciclo + dato precedente | precedente |
| Ricerca lineare | ciclo + arresto o flag | trovato / indice |

---

### 🧭 Prima del laboratorio: stato per stato

```text @plantUML
@startuml
skinparam monochrome true
skinparam shadowing false
start
:Inizializza totale, numero, massimo;
:Leggi il primo importo;
while (importo != sentinella?) is (sì)
  :Aggiorna totale;
  :Conta la fattura;
  if (è il primo o è maggiore del massimo?) then (sì)
    :Aggiorna massimo;
  endif
  :Leggi il prossimo importo;
endwhile (no)
:Stampa il riepilogo;
stop
@enduml
```

L'ordine delle inizializzazioni è parte del pattern. Un accumulatore deve partire
da zero prima del ciclo; un massimo può partire dal primo dato valido o usare
una condizione esplicita con la bandiera `primo`.

---

### 🔬 Laboratorio PRIMM: Registro fatture fornitore

Il programma legge importi fino alla sentinella `-1.0`. Per ogni fattura registra
il totale, il numero dei dati validi e il massimo ricevuto finora.

#### 1. PREDICT (Prevedi)

```cpp
double totale = 0.0;
double massimo = 0.0;
int numero = 0;
double importo;
bool primo = true;

std::cin >> importo;
while (importo != -1.0) {
    totale += importo;
    ++numero;
    if (primo || importo > massimo) {
        massimo = importo;
        primo = false;
    }
    std::cin >> importo;
}
```

**Domanda 1**

Quale ruolo ha `totale` nel codice?

[( )] Contatore: cambia un passo alla volta indipendentemente dagli importi
[(X)] Accumulatore: dipende dal suo valore precedente e da ogni nuovo importo
[( )] Sentinella: indica con quale valore termina il ciclo

**Domanda 2**

Perché `numero` viene incrementato con `++numero`?

[( )] È un accumulatore: somma gli importi inseriti
[(X)] È un contatore: conta quante fatture valide sono state elaborate
[( )] È una sentinella: termina il ciclo quando arriva a meno uno

**Domanda 3**

Quale ruolo ha `importo` prima di ogni lettura?

[(X)] Valore più recente: conserva l'ultimo dato letto
[( )] Valore fissato: non può cambiare dopo l'inizializzazione
[( )] Precedente: conserva sempre il dato letto due passi fa

**Domanda 4**

Perché `massimo` cambia solo in alcuni passaggi?

[(X)] È un valore più desiderato: conserva il candidato migliore trovato finora
[( )] È un contatore: avanza fino al limite della sequenza
[( )] È un accumulatore: somma tutti i valori confrontati

**Domanda 5**

Che cosa rende questo ciclo uno schema di scansione fino a sentinella?

[( )] `primo` viene controllato solo una volta
[( )] Il ciclo usa un numero fisso di iterazioni
[(X)] `-1.0` termina la lettura e non viene elaborato come fattura

Prima di eseguire, indovina il ruolo di ogni variabile; non limitarti a
prevedere il risultato numerico.

#### 2. RUN (Esegui)

Digita il programma completo e prova con `120.0`, `80.0`, `150.0`, `-1.0`.

```cpp
/**
 * @file registro_fatture.cpp
 * @brief Analizza una sequenza di fatture fino alla sentinella -1.0.
 * @return int 0 se il programma termina correttamente.
 */
#include <iostream>

int main() {
    /// Il totale aggrega solo gli importi letti prima della sentinella.
    double totale = 0.0;
    /// Il contatore registra il numero di fatture valide.
    int numero = 0;
    /// Il massimo viene aggiornato solo quando trova un candidato migliore.
    double massimo = 0.0;
    double importo = 0.0;
    bool primo = true;

    std::cout << "Importo fattura (-1 per terminare): ";
    std::cin >> importo;

    while (importo != -1.0) {
        totale += importo;
        ++numero;

        if (primo || importo > massimo) {
            massimo = importo;
            primo = false;
        }

        std::cout << "Importo fattura (-1 per terminare): ";
        std::cin >> importo;
    }

    std::cout << "Totale: " << totale << " euro\n";
    std::cout << "Numero fatture: " << numero << "\n";
    std::cout << "Massimo: " << massimo << " euro\n";
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Indaga)

Dopo il Run, confronta stato e ruolo di ogni variabile.

```cpp
double totale = 0.0;
double massimo = 0.0;
int numero = 0;
double importo;
bool primo = true;

std::cin >> importo;
while (importo != -1.0) {
    totale += importo;
    ++numero;
    if (primo || importo > massimo) {
        massimo = importo;
        primo = false;
    }
    std::cin >> importo;
}
```

**Domanda 1**

Con input `120.0`, `80.0`, `-1.0`, quale stato assume `totale` alla fine?

[( )] `-1.0`, perché è l'ultimo valore letto
[( )] `201.0`, perché vengono conteggiati due dati e la sentinella
[(X)] `200.0`, perché la sentinella non viene sommata

**Domanda 2**

Perché `massimo` vale `120.0` dopo i due importi?

[( )] Il ciclo sostituisce sempre il massimo con il dato successivo
[(X)] Il primo importo lo inizializza e il secondo non lo supera
[( )] Il contatore `numero` restituisce direttamente il valore massimo

**Domanda 3**

Che cosa accade se sposti `totale = 0.0` dentro il ciclo?

[(X)] Ogni importo cancella il totale precedente e il risultato finale è incompleto
[( )] Il totale viene sommato una volta in più alla fine
[( )] La sentinella viene contata come fattura

**Domanda 4**

Perché `primo` è una bandiera unidirezionale utile in questo esempio?

[( )] Deve tornare vera dopo ogni nuovo massimo
[( )] Serve a sommare due volte il primo importo
[(X)] Serve solo finché il primo candidato non è stato fissato

**Domanda 5**

Quale schema descrive meglio il ciclo completo?

[( )] Ricerca certa dopo un ordinamento
[(X)] Scansione fino a sentinella con accumulo e selezione del massimo
[( )] Scansione con conteggio noto tramite `for`

| Input | `totale` | `numero` | `massimo` | Ruolo visibile |
| :---: | :---: | :---: | :---: | :--- |
| `120.0` | `120.0` | `1` | `120.0` | primo candidato |
| `80.0` | `200.0` | `2` | `120.0` | accumulo + massimo invariato |
| `150.0` | `350.0` | `3` | `150.0` | nuovo valore più desiderato |
| `-1.0` | `350.0` | `3` | `150.0` | sentinella, non elaborata |

Apri il programma in [Python Tutor C++](https://pythontutor.com/cpp.html):
osserva in quale momento `totale`, `numero`, `massimo` e `primo` cambiano.

#### 4. MODIFY (Modifica)

Prima di modificare, usa il quiz per prevedere la nuova organizzazione dello stato.

```cpp
double totale = 0.0;
double massimo = 0.0;
int numero = 0;
double importo;
bool primo = true;
```

**Domanda 1**

Quale modifica conta solo le fatture almeno pari a 100 euro?

[( )] Cambiare la sentinella da `-1.0` a `100.0`
[( )] Aumentare `massimo` dentro ogni iterazione
[(X)] Dentro il ciclo, usare `if (importo >= 100.0)` prima di totale e contatore

**Domanda 2**

Quale modifica trasforma il valore massimo in minimo mantenendo il primo candidato?

[( )] Dichiarare `minimo` dentro il ciclo
[( )] Sostituire la sentinella con `0.0`
[(X)] Confrontare `importo < minimo` e aggiornare il minimo nel ramo vero

**Domanda 3**

Come puoi tracciare una diminuzione rispetto all'importo precedente?

[(X)] Mantenere `precedente`, confrontare `importo < precedente` e aggiornarlo alla fine
[( )] Usare `massimo` al posto di `precedente` senza aggiornamenti
[( )] Sommare `precedente` al totale ad ogni giro

**Domanda 4**

Quale modifica rende `trovato` vero una sola volta senza annullarlo nei successivi giri?

[( )] Porre `trovato = false` dopo ogni importo valido
[(X)] Usare `if (importo >= soglia) trovato = true;` senza assegnazioni false successive
[( )] Azzerare `trovato` appena la sentinella viene letta

**Domanda 5**

Perché conviene modificare una sola parte del tracciare?

[(X)] Per collegare il nuovo stato osservato al ruolo modificato: accumulatore, massimo o precedente
[( )] Perché il compilatore accetta al massimo un aggiornamento per prova
[( )] Perché una sola variabile può esistere in un ciclo

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
#include <iostream>

int main() {
    double totale = 0.0;
    double massimo = 0.0;
    int numero = 0;
    double importo = 0.0;
    bool primo = true;

    // TODO: leggi fino a -1.0
    // TODO: aggiorna totale, numero e massimo
    // TODO: stampa il riepilogo
    return 0;
}
```

</details>

**Modifica A — filtro sulle fatture rilevanti**

Conta e somma solo gli importi almeno pari a `100.0`. Il massimo deve essere
calcolato sugli stessi dati filtrati.

**Modifica B — minimo invece di massimo**

Trasforma il valore più desiderato in un minimo. Mantieni la bandiera `primo`
finché non hai osservato il primo candidato.

**Modifica C — confronto tra fatture adiacenti**

Aggiungi `double precedente = 0.0;` e un contatore delle diminuzioni
consecutive. Aggiorna `precedente` solo dopo aver confrontato l'importo
corrente.

#### 5. MAKE (Crea)

**Scenario aziendale:** l'ufficio fornitori controlla una sequenza di fatture
senza sapere in anticipo quante righe saranno inserite.

Crea `registro_fatture.cpp` rispettando tutti i requisiti:

1. Leggi importi finché l'utente inserisce `-1.0`.
2. Non sommare né conteggiare la sentinella.
3. Usa un accumulatore per il totale.
4. Usa un contatore per il numero di fatture valide.
5. Usa un valore più desiderato per conservare il massimo.
6. Usa un precedente per riconoscere una diminuzione rispetto alla fattura precedente.
7. Conta quante volte un importo diminuisce rispetto alla fattura precedente.
8. Stampa totale, numero, massimo e numero di diminuzioni.

<details>
<summary>💡 Scaffold di partenza</summary>

```cpp
/**
 * @brief Riassume importi fatture con accumulo e confronto adiacente.
 */
#include <iostream>

int main() {
    /// TODO: spiega perché la sentinella non rappresenta una fattura.
    // TODO: inizializza totale, numero, massimo, precedente e lettura
    // TODO: scansione fino a -1.0
    // TODO: aggiorna i ruoli e stampa il riepilogo
    return 0;
}
```

</details>

---

### 📝 Riepilogo tascabile

- [ ] Valore fissato, contatore e accumulatore hanno responsabilità diverse.
- [ ] Il valore più recente conserva l'ultimo dato letto.
- [ ] Il valore più desiderato viene aggiornato solo da un candidato migliore.
- [ ] Il precedente serve a confrontare dati adiacenti.
- [ ] Un accumulatore si inizializza fuori dal ciclo e viene aggiornato dentro.
- [ ] Una sentinella termina la scansione e non viene elaborata.
- [ ] Chiamare una sequenza con il suo pattern rende il codice leggibile e prevedibile.

---

### ➡️ Prossimo passo nel percorso

Ora sai riconoscere il ruolo di ogni variabile e scegliere uno schema di ciclo.
Nel prossimo capitolo del percorso Fondamenti, `19_funzioni_scomposizione_top_down`,
metterai questa capacità dentro reparti software riutilizzabili: le funzioni.


## 🏢 Il Primo Reparto: funzioni che restituiscono un valore

Nel laboratorio di un gestionale, una schermata può calcolare IVA, sconti e
commissioni. Se tutta la logica resta in `main`, il programma diventa difficile
da leggere e da riusare.

Per questo estraiamo un reparto specializzato: una **funzione** con un nome,
parametri e un **valore di ritorno**. `main` coordina il lavoro, mentre ogni
funzione svolge un calcolo circoscritto.

> 💡 **Metafora: sportello specializzato**  
> - `calcolaIva(imponibile)` = sportello “ufficio IVA”  
> - Gli dai l’imponibile (documento in ingresso)  
> - Ti restituisce l’importo IVA (documento in uscita)  
> - `main` coordina: chiede, riceve, stampa

**Confini della lezione:** qui usi funzioni semplici che calcolano e restituiscono
un valore. Passaggio per riferimento e scope saranno affrontati nel capitolo
successivo.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- dichiarare una funzione con parametri e tipo di ritorno;
- chiamarla da `main` e assegnare il risultato a una variabile;
- descrivere il percorso del dato dalla chiamata al `return`.

---

### ⚙️ Anatomia minima

```cpp
double calcolaIva(double imponibile) {
    return imponibile * 0.22;
}

// uso:
double iva = calcolaIva(100.0);
```

| Parte | Domanda guida | Esempio |
|-------|---------------|---------|
| Tipo di ritorno | Che tipo di dato esce? | `double` |
| Nome | Quale lavoro svolge? | `calcolaIva` |
| Parametri | Quali dati entrano? | `double imponibile` |
| `return` | Quale risultato torna al chiamante? | `imponibile * 0.22` |

---

### 🔬 Laboratorio PRIMM: Ufficio IVA

#### 1. PREDICT (Prevedi)

```cpp
double calcolaIva(double imponibile) {
    return imponibile * 0.22;
}
```

Quanto vale `calcolaIva(100.0)` con aliquota 0.22?

[( )] 100
[( )] 122
[(X)] 22
[( )] 0.22

<details>
<summary>💡 Spiegazione</summary>
100 × 0.22 = 22. La funzione restituisce solo l’IVA, non il totale documento.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file ufficio_iva.cpp
 * @brief Funzione che calcola l'IVA al 22%.
 */
#include <iostream>

double calcolaIva(double imponibile) {
    return imponibile * 0.22;
}

int main() {
    double imponibile = 100.0;
    double iva = calcolaIva(imponibile);
    double totale = imponibile + iva;

    std::cout << "Imponibile: " << imponibile << '\n';
    std::cout << "IVA:        " << iva << '\n';
    std::cout << "Totale:     " << totale << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Momento | Stato osservabile |
|---------|------------------|
| Prima della chiamata | `imponibile = 100.0`; `iva` non ha ancora il risultato |
| Chiamata | `main` sospende; `imponibile` entra nella funzione |
| `return` | `100.0 * 0.22` produce `22.0`, che torna in `iva` |
| Dopo la chiamata | `main` usa `iva` per calcolare `totale = 122.0` |

> 🔗 [Python Tutor C++](https://pythontutor.com/cpp.html): osserva lo stack frame della funzione.

#### 4. MODIFY (Modifica)
1. Cambia l’imponibile a `250.0` e verifica i tre importi.
2. Aggiungi `double calcolaTotale(double imponibile)` che usa `calcolaIva` al suo interno.
3. Documenta le funzioni con `@brief` e `@param` / `@return`.

#### 5. MAKE (Crea)
**Scenario SIA — Commissione POS**

`commissione_pos.cpp`:  
- `double commissione(double importo)` → 1.2% dell’importo (o soglia minima fissa a tua scelta, documentata)  
- `main` stampa importo, commissione e netto negoziante  

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
double commissione(double importo) {
    return 0.0; // TODO: calcola la commissione
}
int main() {
    // TODO: leggi un importo e stampa commissione e netto
    return 0;
}
```
</details>

---

### 📝 Riepilogo tascabile
- [ ] Una funzione riceve dati, svolge un lavoro circoscritto e restituisce un risultato.
- [ ] Il tipo di ritorno descrive il dato prodotto dalla funzione.
- [ ] `return` consegna il risultato a chi ha chiamato.
- [ ] `main` orchestra; le funzioni specializzano.
- [ ] Un calcolo riusato diventa una funzione, non una copia-incolla.

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai assegnato ai dati ruoli precisi e riconosciuto
schemi ricorrenti nei cicli. Nel prossimo capitolo,
`20_documentazione_doxygen_funzioni`, renderai leggibili le funzioni per i
lettori e per il tuo editor.
le variabili del chiamante tramite il passaggio per riferimento.

## 📚 Il manuale dei reparti: documentare le funzioni con Doxygen

Hai già imparato a dividere un programma in funzioni. Ora aggiungi una
descrizione che renda ogni funzione comprensibile anche fuori dal file in cui
è stata scritta.

> 💡 **Metafora:** Una funzione è un reparto specializzato. La documentazione
> Doxygen è la scheda appesa all'ingresso: spiega il lavoro del reparto, i dati
> che riceve e il risultato che consegna.

Questa scheda serve a due persone: ai **futuri lettori** del codice e agli
**editor**. VS Code, tramite IntelliSense e le estensioni C++, può mostrare
`@brief`, `@param` e `@return` quando passi sopra una funzione o la richiami.
Una documentazione precisa diventa quindi parte dell'aiuto che l'editor ti
offre mentre scrivi.

### 🎯 Obiettivi

Alla fine sai:

- documentare una funzione con `@brief`, `@param` e `@return`;
- associare ogni `@param` al nome e al significato corretto;
- descrivere il valore prodotto da `return`;
- scrivere una scheda utile sia a un lettore sia all'editor.

### 📋 La scheda di una funzione

| Tag | Domanda a cui risponde | Esempio |
|---|---|---|
| `@brief` | Qual è lo scopo? | `Calcola il totale ivato.` |
| `@param` | Che dato entra? | `@param imponibile Importo netto in euro.` |
| `@return` | Che dato esce? | `@return double Totale lordo.` |

Il nome dopo `@param` deve coincidere con il parametro del codice. Non
documentare un parametro inesistente: confonde il lettore e può produrre
informazioni sbagliate nell'editor.

### ✅ Esempio completo

```cpp
/**
 * @brief Calcola il totale ivato di una transazione.
 * @param imponibile Importo netto della merce in euro.
 * @return double Totale lordo comprensivo di IVA al 22%.
 */
double calcolaTotaleIvato(double imponibile) {
    /// Aliquota ordinaria usata dal listino aziendale.
    const double aliquotaIva = 0.22;
    return imponibile * (1.0 + aliquotaIva);
}
```

Quando richiami `calcolaTotaleIvato(100.0)`, l'editor può mostrarti la firma e
la descrizione senza obbligarti a tornare al punto in cui la funzione è stata
definita. Il commento non cambia l'esecuzione, ma migliora il contesto mentre
programmi.

### 🔍 Funzioni con più parametri

Documenta ogni parametro su una riga separata:

```cpp
/**
 * @brief Calcola il valore netto dopo uno sconto percentuale.
 * @param prezzo Prezzo iniziale in euro.
 * @param percentuale Percentuale di sconto compresa tra 0 e 100.
 * @return double Prezzo dopo lo sconto.
 */
double applicaSconto(double prezzo, double percentuale) {
    return prezzo * (1.0 - percentuale / 100.0);
}
```

La descrizione deve chiarire unità di misura, significato aziendale e vincoli
utili. Non basta riscrivere il tipo: “`double percentuale`” non dice quanto
vale né come viene usato.

### 🧭 Checklist prima di consegnare

- [ ] `@brief` descrive un solo lavoro della funzione.
- [ ] Ogni parametro del codice compare una volta in `@param`.
- [ ] Nessun `@param` cita un nome che non esiste.
- [ ] `@return` indica tipo e significato del risultato.
- [ ] Un eventuale `///` spiega una scelta di business, non la sintassi.
- [ ] Il commento è vicino alla funzione documentata.

### 🧪 Attività di revisione

Completa la documentazione di questa funzione:

```cpp
double calcolaCommissione(double importo, double percentuale) {
    return importo * percentuale / 100.0;
}
```

Scrivi `@brief`, due `@param` e `@return`. Poi controlla nel tuo editor se,
passando sopra il nome della funzione, compare una descrizione leggibile.

<details>
<summary>💡 Controllo finale</summary>

La scheda deve spiegare l'importo in euro, la percentuale applicata e la
commissione restituita. Se il tooltip dell'editor è vuoto, verifica che il
commento sia immediatamente sopra la funzione e che i nomi dei parametri
coincidano.
</details>

### 📝 Riepilogo tascabile

- [ ] `@brief` spiega il lavoro della funzione.
- [ ] `@param` spiega ogni dato in ingresso usando il nome esatto.
- [ ] `@return` spiega il risultato prodotto.
- [ ] Doxygen aiuta sia i lettori futuri sia l'editor durante la scrittura.
- [ ] Una documentazione breve ma precisa è migliore di un commento prolisso.

### ➡️ Prossimo passo

Le tue funzioni ora hanno un contratto leggibile. Nel prossimo capitolo
studierai scope e passaggio dei parametri: la documentazione ti aiuterà a
ricordare quali dati entrano e quale risultato esce.

## 📄 Fotocopia o Originale: passaggio per valore e per riferimento

Nel laboratorio di un gestionale, una funzione può calcolare uno sconto senza
modificare il listino oppure aggiornare direttamente il prezzo registrato.
La differenza dipende da come il dato entra nella funzione.

Una funzione può ricevere:
- una **copia** del valore (**per valore**) → modifiche locali non tornano al chiamante  
- un **alias** della variabile originale (**per riferimento**, `&`) → le modifiche restano  

> 💡 **Metafora**  
> - Per valore = fotocopia del listino  
> - Per riferimento (`double& prezzo`) = il listino **originale** sul bancone

Lo **scope** completa il quadro: una variabile locale esiste solo nel
blocco/funzione dove è dichiarata.

**Confini della lezione:** qui osservi scope locale, passaggio per valore e
passaggio per riferimento. Puntatori, oggetti e strutture dati non fanno parte
di questo laboratorio.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- distinguere passaggio per valore e per riferimento;
- prevedere se una chiamata modifica la variabile nel chiamante;
- scrivere una funzione che aggiorna un `double` tramite `double&`;
- riconoscere quando una variabile locale non è più visibile fuori dal suo scope.

---

### ⚙️ Confronto

```cpp
void aumentaCopia(int v) { v += 5; }      // fotocopia
void aumentaRef(int& v) { v += 5; }     // originale

int x = 10;
aumentaCopia(x);  // x resta 10
aumentaRef(x);    // x diventa 15
```

---

### 🔬 Laboratorio PRIMM: Aggiornare un prezzo

#### 1. PREDICT (Prevedi)

```cpp
void aumenta(int valore) { valore += 5; }
int x = 10;
aumenta(x);
```

Dopo `aumenta(x)` con parametro per valore, quanto vale `x` se partiva da 10?

[( )] 15
[( )] Crash
[( )] Errore di compilazione
[(X)] 10 (non modificato)

<details>
<summary>💡 Spiegazione</summary>
<code>valore</code> è una copia locale. Incrementarla non tocca <code>x</code> in <code>main</code>.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file prezzo_riferimento.cpp
 * @brief Valore vs riferimento.
 */
#include <iostream>

void scontoCopia(double prezzo, double perc) {
    prezzo = prezzo * (1.0 - perc / 100.0);
}

void scontoRef(double& prezzo, double perc) {
    prezzo = prezzo * (1.0 - perc / 100.0);
}

int main() {
    double p1 = 100.0;
    double p2 = 100.0;
    scontoCopia(p1, 10.0);
    scontoRef(p2, 10.0);
    std::cout << "Dopo copia: " << p1 << '\n';
    std::cout << "Dopo ref:   " << p2 << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Chiamata | Effetto su variabile in `main` |
|----------|---------------------------------|
| `scontoCopia(p1, 10.0)` | `p1` resta `100.0`; la copia locale diventa `90.0` |
| `scontoRef(p2, 10.0)` | `p2` diventa `90.0`; il parametro è un alias |

In [Python Tutor](https://pythontutor.com/cpp.html) confronta i frame, i due
prezzi e l’alias `&` dopo ogni chiamata.

#### 4. MODIFY (Modifica)
1. Aggiungi `void scambia(double& a, double& b)`.
2. Usa `const double&` in una funzione che **solo legge** il prezzo per stamparlo.
3. Dimostra in `main` sconto + scambio.

#### 5. MAKE (Crea)
**Scenario SIA — Aggiornamento listino**

`aggiorna_listino.cpp`:  
- `applicaSconto(double& prezzo, double perc)`  
- `scambiaPrezzi(double& a, double& b)`  
- `main` con due prezzi di esempio  

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
void applicaSconto(double& prezzo, double perc) { /* ... */ }
void scambiaPrezzi(double& a, double& b) { /* ... */ }
int main() { return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- [ ] Per valore significa lavorare su una copia; per riferimento significa usare l'originale.
- [ ] `T&` nel parametro permette di modificare il dato del chiamante.
- [ ] `const T&` permette di leggere senza modificare il dato ricevuto.
- [ ] Una variabile locale è visibile solo nel proprio blocco o nella propria funzione.

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai visto funzioni per valore e per riferimento.
Nel prossimo capitolo, `22_array_sequenze_dati`, userai le sequenze dello
stesso tipo: gli **array**.

## 📦 La Batteria di Locker: gli array e le sequenze di dati

> "I dati non vivono isolati: vivono in elenchi."  
> — *Principio di progettazione dei sistemi informativi*

Finora ogni variabile era **uno sportello**.  
In azienda, però, i dati arrivano a **serie**: 12 mesi di vendite, 50 codici prodotto, 100 movimenti di cassa.  
Aprire 100 variabili diverse è insostenibile. Serve una **fila ordinata di sportelli**: l’**array**.

> 💡 **Metafora: batteria di locker InPost**  
> - L’**array** = una fila di locker **identici** e **numerati**  
> - L’**indice** (`0`, `1`, `2`…) = il numero sullo sportello (parte da **zero**)  
> - La **dimensione** = quanti locker hai prenotato (fissa, in C++ “grezzo”)  
> - `vendite[3]` = “apri il locker numero 3” (il **quarto** della fila)  
> - `vendite[30]` su 30 locker (`0`…`29`) = chiedi un locker che **non esiste** → caos

**Confini della lezione:** qui lavori con array monodimensionali di dimensione
fissa e con il ciclo `for`. Array bidimensionali e contenitori dinamici saranno
affrontati nei capitoli successivi.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- dichiarare e inizializzare un array monodimensionale;
- usare indici validi e scorrerlo con un `for`;
- riconoscere e prevenire un accesso **fuori dai limiti** (out-of-bounds);
- accumulare i valori di una sequenza per ottenere un totale.

---

### ⚙️ In breve

```cpp
double vendite[12];          // 12 locker: indici 0..11
vendite[0] = 1500.0;         // gennaio
vendite[11] = 2100.0;        // dicembre

for (int i = 0; i < 12; ++i) {
    std::cout << vendite[i] << '\n';
}
```

| Idea | Regola |
|------|--------|
| Indice legale | Da `0` a `N - 1` |
| `vendite[N]` | **Fuori**: il compilatore spesso **non** ti ferma |
| Tipo | Tutti gli elementi dello stesso tipo |

> ⚠️ **Nota dal Mondo Reale:** gli array raw servono per capire indici e
> memoria. Nei programmi di produzione si preferisce normalmente `std::vector`,
> che gestisce meglio la dimensione e offre controlli e strumenti più sicuri.

---

### 🔬 Laboratorio PRIMM: Vendite mensili

Registriamo 6 mesi di fatturato e calcoliamo un totale.

#### 1. PREDICT (Prevedi)

```cpp
double vendite[30];
double x = vendite[30];
```

Con `double vendite[30];`, cosa succede leggendo `vendite[30]`?

[( )] Il programma non parte
[(X)] Compila ma comportamento indefinito (indice fuori range)
[( )] Errore di compilazione obbligatorio
[( )] Compila e legge 0

<details>
<summary>💡 Spiegazione</summary>
Con dimensione 30 gli indici validi sono 0…29. L’indice 30 è fuori: il C++ non obbliga un controllo a runtime; il risultato è indefinito.
</details>

#### 2. RUN (Esegui)

Digita e premi **Run**.

```cpp
/**
 * @file vendite_semestre.cpp
 * @brief Totale vendite su sei mesi (array).
 */
#include <iostream>

int main() {
    double vendite[6] = {1200.0, 980.0, 1500.0, 1100.0, 1300.0, 1600.0};
    double totale = 0.0;

    for (int i = 0; i < 6; ++i) {
        totale = totale + vendite[i];
        std::cout << "Mese " << (i + 1) << ": " << vendite[i] << '\n';
    }
    std::cout << "Totale semestre: " << totale << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Passo | Stato osservabile |
|-------|-------------------|
| Inizio | `i = 0`, `totale = 0.0` |
| Durante il ciclo | `vendite[i]` è l'elemento corrente; `totale` cresce |
| Dopo `i = 5` | Tutti gli indici validi `0`…`5` sono stati visitati |
| Fine | `totale` contiene la somma dei sei mesi |

> 🔗 Copia il programma su [Python Tutor C++](https://pythontutor.com/cpp.html) e osserva l’array nella memoria.

#### 4. MODIFY (Modifica)
1. Cambia un valore in inizializzazione e verifica il nuovo totale.
2. Stampa anche la **media** (`totale / 6`).
3. Trova e stampa il **mese con fatturato massimo** (indice + valore).

#### 5. MAKE (Crea)
**Scenario SIA — Controllo vendite annuali**

Scrivi `controllo_vendite.cpp`:
- Array di **12** `double` (un anno)
- Inizializza con valori di esempio (o input se preferisci)
- Stampa totale, media, mese di massimo fatturato (1–12, non 0–11 in output)
- Documentazione Doxygen se superi ~15 righe

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
int main() {
    double vendite[12] = {/* ... */};
    // totale, media, max
    return 0;
}
```
</details>

---

### 📝 Riepilogo tascabile
- [ ] Un array contiene elementi dello stesso tipo e usa indici da **0**.
- [ ] L’ultimo indice valido è **N − 1**.
- [ ] Un accesso fuori range è un bug che il compilatore può non segnalare.
- [ ] Un ciclo `for` permette di visitare sistematicamente gli elementi.
- [ ] Un accumulatore può sommare i valori della sequenza.

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai gestito una sequenza lineare di dati.
Nel prossimo capitolo, `23_array_bidimensionali_matrici`, organizzerai dati a
**griglia** (reparti × mesi) con array bidimensionali.

## 📊 Il Foglio Excel in Memoria: array bidimensionali

> "Una tabella è il modo più naturale di organizzare dati aziendali."  
> — *Pratica di reporting gestionale*

Un array monodimensionale è una **riga**.  
Spesso i report sono **griglie**: righe = reparti, colonne = mesi o trimestri.  
In C++ usiamo un **array bidimensionale** (matrice).

> 💡 **Metafora: foglio Excel**  
> - `vendite[r][c]` = cella all’incrocio **riga r**, **colonna c**  
> - Prima dimensione = righe (reparti)  
> - Seconda = colonne (periodi)  
> - Anche qui gli indici partono da **0**

**Confini della lezione:** qui lavori con matrici raw di dimensione fissa e con
due cicli `for` annidati. Non introduciamo ancora puntatori o strutture dati
dinamiche.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- dichiarare e inizializzare un array `tipo nome[RIGHE][COLONNE]`;
- distinguere indice di riga e indice di colonna;
- scorrere una matrice con due cicli `for` annidati;
- calcolare totali per riga, per colonna e complessivi.

---

### ⚙️ In breve

```cpp
// 2 reparti × 3 mesi
double vendite[2][3] = {
    {1000.0, 1200.0, 900.0},   // reparto 0
    {800.0,  950.0,  1100.0}   // reparto 1
};
```

Due cicli annidati: esterno sulle righe, interno sulle colonne.

> ⚠️ **Nota dal Mondo Reale:** le matrici raw servono qui per capire indici e
> cicli annidati. Nei programmi di produzione si preferiscono contenitori e
> strutture dati che gestiscono meglio dimensioni e controlli.

---

### 🔬 Laboratorio PRIMM: Due reparti, tre mesi

#### 1. PREDICT (Prevedi)

```cpp
int m[2][3];
```

In `int m[2][3];`, quanti elementi ci sono e qual è l’ultimo indice di colonna?

[( )] 2 elementi in tutto
[( )] 6 elementi; colonne 1..3
[(X)] 6 elementi; colonne 0..2
[( )] 5 elementi; colonne 1..3

<details>
<summary>💡 Spiegazione</summary>
<code>int m[2][3]</code> ha 2×3 = 6 elementi. Le colonne sono indicizzate 0, 1, 2.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file matrice_vendite.cpp
 * @brief Totale per reparto su tre mesi.
 */
#include <iostream>

int main() {
    double vendite[2][3] = {
        {1000.0, 1200.0, 900.0},
        {800.0, 950.0, 1100.0}
    };

    for (int r = 0; r < 2; ++r) {
        double subtotale = 0.0;
        for (int c = 0; c < 3; ++c) {
            subtotale = subtotale + vendite[r][c];
        }
        std::cout << "Reparto " << r << " totale: " << subtotale << '\n';
    }
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Passo | Stato osservabile |
|-------|-------------------|
| Inizio riga | `r = 0`, `c = 0`, `subtotale = 0.0` |
| Ciclo interno | `c` visita le colonne della riga corrente |
| Fine riga | `subtotale` contiene il totale del reparto `r` |
| Nuova riga | `subtotale` si azzera e `r` aumenta |

Segui con [Python Tutor](https://pythontutor.com/cpp.html) l’ordine delle celle visitate.

#### 4. MODIFY (Modifica)
1. Aggiungi un terzo reparto (matrice `3×3`) e aggiorna i cicli.
2. Stampa anche il **totale generale** di tutta la matrice.
3. Stampa i totali **per colonna** (per mese).

#### 5. MAKE (Crea)
**Scenario SIA — Vendite per reparto e trimestre**

`vendite_reparti.cpp`: matrice **3 reparti × 4 trimestri**, totali per riga, per colonna e complessivo. Output leggibile.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
int main() {
    const int R = 3, C = 4;
    double v[R][C] = { /* ... */ };
    // cicli annidati
    return 0;
}
```
</details>

---

### 📝 Riepilogo tascabile
- [ ] Una matrice organizza dati in righe e colonne.
- [ ] In `m[i][j]`, `i` indica prima la riga e `j` la colonna.
- [ ] Due `for` annidati visitano tutte le celle.
- [ ] I limiti vanno rispettati su entrambi gli assi.
- [ ] I totali parziali si inizializzano nel punto coerente con il risultato.

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai organizzato dati in righe e colonne.
Nel prossimo capitolo, `24_puntatori_e_memoria`, seguirai gli indirizzi in
memoria con i **puntatori**, in modo guidato e cauto.

## 🔑 Il Numero dello Sportello: puntatori e indirizzi

> "Non ti do la merce: ti do la chiave del locker."  
> — *Metafora operativa*

Nel laboratorio di un gestionale, aggiornare una giacenza o scambiare due prezzi
richiede talvolta di raggiungere direttamente la variabile originale.
Finora passavamo **valori** (copie) o **riferimenti** (`&` nei parametri).  
Un **puntatore** è una variabile che memorizza l’**indirizzo** di un’altra variabile: il *numero dello sportello*, non la merce.

> 💡 **Metafora**  
> - `x` = merce nel locker  
> - `&x` = numero civico dello sportello  
> - `int* p` = foglietto su cui è scritto un numero di sportello  
> - `p = &x` = “annota l’indirizzo di x”  
> - `*p` = “apri lo sportello indicato e usa la merce”

**Confini della lezione:** qui usi puntatori a variabili automatiche e gli
operatori `&` e `*`. Non usiamo ancora `new`/`delete` né aritmetica dei
puntatori.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- dichiarare un puntatore e assegnargli l’indirizzo di una variabile;
- distinguere l’indirizzo (`p`) dal valore puntato (`*p`);
- usare `*` per leggere o modificare la variabile originale;
- evitare di dereferenziare un puntatore non inizializzato o non valido.

---

### ⚙️ In breve

```cpp
int giacenza = 40;
int* p = &giacenza;   // p contiene l'indirizzo di giacenza
std::cout << *p;      // 40
*p = 35;              // modifica giacenza tramite il puntatore
```

Un puntatore deve contenere un indirizzo valido prima di essere dereferenziato:
usare `*p` quando `p` non indica una variabile è un errore pericoloso.

---

### 🔬 Laboratorio PRIMM: Aggiornare la giacenza via puntatore

#### 1. PREDICT (Prevedi)

```cpp
int x = 10;
int* p = &x;
*p = 25;
```

Dopo `int x = 10; int* p = &x; *p = 25;`, quanto vale `x`?

[( )] L’indirizzo di x
[( )] Indefinito
[( )] 10
[(X)] 25

<details>
<summary>💡 Spiegazione</summary>
<code>*p = 25</code> scrive nello sportello di <code>x</code>, perché <code>p</code> punta a <code>x</code>. Quindi <code>x</code> diventa 25.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file puntatore_giacenza.cpp
 * @brief Modifica di una variabile tramite puntatore.
 */
#include <iostream>

int main() {
    int giacenza = 40;
    int* p = &giacenza;

    std::cout << "Prima: " << giacenza << '\n';
    *p = *p - 5;  // scarico 5 pezzi
    std::cout << "Dopo:  " << giacenza << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Momento | Stato osservabile |
|---------|------------------|
| Prima dell'assegnazione | `giacenza = 40`; `p` non è ancora collegato |
| Dopo `p = &giacenza` | `p` contiene l'indirizzo di `giacenza` |
| Dopo `*p = *p - 5` | `*p = 35` e anche `giacenza = 35` |
| In ogni momento | `&giacenza` è l'indirizzo; `*p` è il valore puntato |

Osserva in [Python Tutor](https://pythontutor.com/cpp.html) le frecce tra `p` e `giacenza`.

#### 4. MODIFY (Modifica)
1. Stampa anche l’indirizzo con `std::cout << p;` (vedrai un hex).
2. Crea `double prezzo` e un `double*` che lo aggiorna (+IVA 22%).
3. Scrivi una funzione `void azzera(int* q)` che mette a 0 la variabile puntata.

#### 5. MAKE (Crea)
**Scenario SIA — Scambio prezzi listino**

`scambia_prezzi_ptr.cpp`: funzione `void scambia(double* a, double* b)` che scambia due prezzi **via puntatori**. In `main`, dimostra lo scambio su due variabili.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
void scambia(double* a, double* b) {
    double tmp = *a;
    // ...
}
int main() {
    double p1 = 10.0, p2 = 20.0;
    scambia(&p1, &p2);
    return 0;
}
```
</details>

---

### 📝 Riepilogo tascabile
- [ ] Un puntatore è una variabile che contiene un **indirizzo**.
- [ ] `&x` produce un indirizzo; `*p` accede al valore puntato.
- [ ] `*p = ...` modifica la variabile originale quando `p` è valido.
- [ ] Un puntatore non inizializzato o non valido non deve essere dereferenziato.
- [ ] In questa lezione si usano variabili automatiche, senza allocazione dinamica.

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai organizzato dati in matrici.
Nel prossimo capitolo, `25_enum_e_struct`, raggrupperai dati eterogenei e stati
discreti in un record anagrafico.

## 🏷️ Stati e Schede Anagrafiche: `enum` e `struct`

> "Un codice magazzino non è un intero a caso: è un *significato*."  
> — *Disciplina dei dati master*

`int stato = 2` è opaco: 2 cosa?  
Un **`enum class`** dà **nomi** agli stati.  
Una **`struct`** unisce campi eterogenei in una **scheda** (come una riga di anagrafica).

> 💡 **Metafora: cartellino prodotto + semaforo stato**  
> - `struct Articolo` = cartellino (codice, descrizione, prezzo)  
> - `enum class Stato` = semaforo (`Disponibile`, `Esaurito`, `Sospeso`)

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Definire un `enum class` e una `struct` semplice
- Creare variabili struct, assegnare campi e stamparli

---

### ⚙️ In breve

```cpp
enum class Stato { Disponibile, Esaurito, Sospeso };

struct Articolo {
    std::string codice;
    std::string nome;
    double prezzo;
    Stato stato;
};
```

Accesso ai campi: `a.prezzo`, `a.stato = Stato::Disponibile`.

---

### 🔬 Laboratorio PRIMM: Scheda articolo

#### 1. PREDICT (Prevedi)

```cpp
enum class Stato { Attivo, Sospeso };
Stato a = Stato::Attivo;
Stato b = Stato::Attivo;
// a == b ?
```

Con `enum class Stato { Attivo, Sospeso };`, cosa stampa il confronto tra due variabili entrambe `Attivo`?

[( )] Sono sempre diversi
[( )] Compila solo con int
[(X)] Sono uguali (true)
[( )] Non si possono confrontare

<details>
<summary>💡 Spiegazione</summary>
I valori dello stesso <code>enum class</code> si confrontano con <code>==</code>. Due variabili <code>Attivo</code> risultano uguali.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file scheda_articolo.cpp
 * @brief Struct + enum class per anagrafica di magazzino.
 */
#include <iostream>
#include <string>

enum class Stato { Disponibile, Esaurito, Sospeso };

struct Articolo {
    std::string codice;
    std::string nome;
    double prezzo;
    Stato stato;
};

int main() {
    Articolo a;
    a.codice = "A-100";
    a.nome = "Carta A4";
    a.prezzo = 4.50;
    a.stato = Stato::Disponibile;

    std::cout << a.codice << " — " << a.nome
              << " — € " << a.prezzo << '\n';
    if (a.stato == Stato::Disponibile) {
        std::cout << "Stato: disponibile\n";
    }
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Costrutto | Perché usarlo |
|-----------|----------------|
| `enum class` | Evita numeri magici; scope proprio (`Stato::…`) |
| `struct` | Un solo nome per più campi correlati |
| `a.campo` | Accesso diretto al campo |

#### 4. MODIFY (Modifica)
1. Aggiungi il campo `int giacenza`.
2. Se `giacenza == 0`, imposta `stato = Stato::Esaurito`.
3. Scrivi una funzione `void stampa(const Articolo& x)` (passaggio per riferimento const).

#### 5. MAKE (Crea)
**Scenario SIA — Anagrafica articolo completa**

`anagrafica_articolo.cpp`: `struct` + `enum class`, almeno due articoli in `main`, stampa formattata, stato coerente con la giacenza.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
#include <string>
enum class Stato { /* ... */ };
struct Articolo { /* ... */ };
void stampa(const Articolo& x) { /* ... */ }
int main() { /* ... */ return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- `enum class` = stati con nome
- `struct` = scheda con più campi
- `oggetto.campo` per leggere/scrivere
- Preferisci `const Struct&` in lettura (niente copia inutile)

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai composto record con `enum` e `struct`.
Nel prossimo capitolo, `26_ricerca_dicotomica`, cercherai un codice in un
listino ordinato con la ricerca dicotomica.

## 🔍 Trovare il Codice nel Listino: ricerca dicotomica

> "Non sfogliare tutto il catalogo se è già in ordine alfabetico."  
> — *Efficienza operativa*

Cercare un codice prodotto scorrendo **tutto** l’array funziona, ma su listini lunghi è costoso.  
Se il listino è **ordinato**, possiamo usare la **ricerca dicotomica** (binaria): a ogni passo dimezziamo l’intervallo.

> 💡 **Metafora: elenco telefonico (o catalogo a pagine)**  
> Apri a metà: il nome cercato è prima o dopo?  
> Scarti metà elenco e ripeti.  
> **Precondizione:** l’elenco deve essere **già ordinato**.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Implementare una ricerca binaria su un array di interi **ordinato**
- Spiegare perché l’ordine dei dati è obbligatorio

---

### ⚙️ Idea dell’algoritmo
1. `low = 0`, `high = N - 1`
2. Finché `low <= high`: guarda il centro `mid`
3. Se `a[mid] == chiave` → trovato  
4. Se `a[mid] < chiave` → cerca a destra (`low = mid + 1`)  
5. Altrimenti cerca a sinistra (`high = mid - 1`)

---

### 🔬 Laboratorio PRIMM: Codici prodotto ordinati

#### 1. PREDICT (Prevedi)

```cpp
// array NON ordinato
// binary_search(...)
```

La ricerca binaria su un array disordinato è affidabile?

[(X)] No: richiede array ordinato
[( )] Sì, sempre
[( )] Solo su stringhe
[( )] Solo se tutti pari

<details>
<summary>💡 Spiegazione</summary>
La dicotomica assume ordinamento. Su dati disordinati può “perdere” elementi ancora presenti.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file ricerca_codice.cpp
 * @brief Ricerca binaria su codici prodotto ordinati.
 */
#include <iostream>

int main() {
    int codici[8] = {100, 150, 200, 250, 300, 350, 400, 450};
    int chiave = 300;
    int low = 0;
    int high = 7;
    int trovato = -1;

    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (codici[mid] == chiave) {
            trovato = mid;
            break;
        } else if (codici[mid] < chiave) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }

    if (trovato >= 0) {
        std::cout << "Trovato in posizione " << trovato << '\n';
    } else {
        std::cout << "Non presente\n";
    }
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Passo | Cosa osservare |
|-------|----------------|
| `mid` | Sempre un indice nell’intervallo corrente |
| `low` / `high` | Si restringono; non devono “incrociarsi” senza uscita |
| Array | Deve restare ordinato in modo non decrescente |

Simula a mano 2–3 iterazioni su carta, poi [Python Tutor](https://pythontutor.com/cpp.html).

#### 4. MODIFY (Modifica)
1. Cambia `chiave` in un valore assente e verifica il messaggio.
2. Estrai una funzione `int cerca(const int a[], int n, int chiave)` che restituisce l’indice o `-1`.
3. Conta quante volte si esegue il corpo del `while` (confronti).

#### 5. MAKE (Crea)
**Scenario SIA — Verifica codice EAN interno**

`cerca_codice.cpp`: array ordinato di codici, input della chiave (o costante), stampa posizione o “non trovato”. Funzione dedicata alla ricerca.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
int cerca(const int a[], int n, int chiave) {
    // binary search
    return -1;
}
int main() { /* ... */ return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- Dicotomica = dimezza l’intervallo a ogni passo
- **Solo** su sequenze ordinate
- Restituisci indice o `-1`
- Molto più scalabile della scansione lineare su listini lunghi

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai cercato dividendo ripetutamente l'intervallo.
Nel prossimo capitolo, `27_ordinamento_selection_sort`, ordinerai i dati con
selection sort prima di nuove ricerche.

## 🗂️ Riordinare il Listino: selection sort

> "Metti in ordine i prezzi prima di cercare il migliore."  
> — *Pratica di listino*

La ricerca binaria chiede dati ordinati.  
Un algoritmo semplice da capire (non il più veloce in assoluto) è il **selection sort**: a ogni passo **seleziona il minimo** della parte non ancora ordinata e lo mette al suo posto.

> 💡 **Metafora: riorganizzare scaffali**  
> Scaffale disordinato di prezzi.  
> 1) Trova il più basso tra quelli ancora fuori posto  
> 2) Scambialo con la prima posizione libera  
> 3) Avanza e ripeti

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Implementare selection sort su un array di `double` (o `int`)
- Spiegare il ruolo del doppio ciclo e dello scambio

---

### 🔬 Laboratorio PRIMM: Prezzi da ordinare

#### 1. PREDICT (Prevedi)

```cpp
// for i ...
//   cerca minimo in i..n-1
//   scambia con posizione i
```

Selection sort, a ogni passo esterno, cosa fa?

[( )] Ordina solo i numeri pari
[(X)] Sceglie il minimo della parte non ordinata e lo mette in posizione i
[( )] Divide sempre a metà l’array
[( )] Usa obbligatoriamente un secondo array

<details>
<summary>💡 Spiegazione</summary>
A ogni iterazione esterna il minimo della coda non ordinata viene portato in testa a quella coda.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file selection_prezzi.cpp
 * @brief Ordinamento crescenti di prezzi con selection sort.
 */
#include <iostream>

int main() {
    double prezzi[6] = {12.5, 4.0, 9.9, 3.5, 20.0, 7.25};
    const int n = 6;

    for (int i = 0; i < n - 1; ++i) {
        int iMin = i;
        for (int j = i + 1; j < n; ++j) {
            if (prezzi[j] < prezzi[iMin]) {
                iMin = j;
            }
        }
        if (iMin != i) {
            double tmp = prezzi[i];
            prezzi[i] = prezzi[iMin];
            prezzi[iMin] = tmp;
        }
    }

    for (int i = 0; i < n; ++i) {
        std::cout << prezzi[i] << ' ';
    }
    std::cout << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Ciclo | Compito |
|-------|---------|
| Esterno `i` | Posizione da “fissare” |
| Interno `j` | Cerca l’indice del minimo in `i..n-1` |
| Scambio | Porta il minimo in posizione `i` |

Esegui a mano il primo passaggio su un array di 4 elementi.

#### 4. MODIFY (Modifica)
1. Ordina in **ordine decrescente**.
2. Estrai `void selectionSort(double a[], int n)`.
3. Conta quanti scambi effettivi (quando `iMin != i`).

#### 5. MAKE (Crea)
**Scenario SIA — Listino prezzi ordinato**

`ordina_prezzi.cpp`: almeno 8 prezzi, selection sort, stampa prima/dopo. Funzione dedicata all’ordinamento.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
void selectionSort(double a[], int n) { /* ... */ }
int main() { /* ... */ return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- Selection sort: minimo → posizione successiva
- Due `for` annidati; scambi semplici
- Facile da spiegare; non è il più efficiente su grandi N
- Utile per listini piccoli e per capire l’idea di ordinamento

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai ordinato dati con selection sort.
Nel prossimo capitolo, `28_ordinamento_divide_et_impera`, userai una strategia
divide et impera per ordinamenti più scalabili.

## 🧩 Dividere per Ordinare: idea del merge sort

> "Ordina i reparti separatamente, poi unisci i due elenchi già ordinati."  
> — *Divide et impera in magazzino*

Selection sort è chiaro ma, su tanti dati, fa molti confronti.  
Il **merge sort** applica *divide et impera*: spezza, ordina le parti, **fonde** (merge) due sequenze già ordinate.

In questo chunk ci concentriamo sull’idea e sulla **fase di merge** (il cuore comprensibile e utile anche da solo). Un’implementazione ricorsiva completa può seguire dopo aver visto la ricorsione.

> 💡 **Metafora: due pile di fatture già ordinate per data**  
> Unisci in un’unica pila ordinata confrontando sempre le due “teste”.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Spiegare l’idea divide-et-impera del merge sort
- Implementare la **fusione** di due array monodimensionali già ordinati

---

### 🔬 Laboratorio PRIMM: Unire due listini ordinati

#### 1. PREDICT (Prevedi)

```cpp
// due metà già ordinate → una sequenza ordinata
```

Qual è il ruolo principale della fase di merge?

[( )] Mescolare a caso gli elementi
[( )] Eliminare i duplicati obbligatoriamente
[(X)] Fondere due sottosequenze già ordinate
[( )] Ordinare solo con scambi adiacenti

<details>
<summary>💡 Spiegazione</summary>
Il merge non “riordina da zero”: sfrutta l’ordine già presente nelle due metà.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file merge_due_listini.cpp
 * @brief Fusione di due array ordinati in un terzo.
 */
#include <iostream>

int main() {
    int a[4] = {10, 30, 50, 70};
    int b[3] = {20, 40, 60};
    int c[7];
    int i = 0, j = 0, k = 0;

    while (i < 4 && j < 3) {
        if (a[i] <= b[j]) {
            c[k] = a[i];
            ++i;
        } else {
            c[k] = b[j];
            ++j;
        }
        ++k;
    }
    while (i < 4) { c[k] = a[i]; ++i; ++k; }
    while (j < 3) { c[k] = b[j]; ++j; ++k; }

    for (int t = 0; t < 7; ++t) {
        std::cout << c[t] << ' ';
    }
    std::cout << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Indice | Ruolo |
|--------|--------|
| `i` | Avanzamento su `a` |
| `j` | Avanzamento su `b` |
| `k` | Scrittura su `c` |

Traccia i primi tre passi a mano: quale testa (`a[i]` o `b[j]`) viene scelta?

#### 4. MODIFY (Modifica)
1. Cambia i valori (restando ordinati) e verifica `c`.
2. Estrai `void merge(const int a[], int na, const int b[], int nb, int c[])`.
3. Gestisci il caso in cui un array è vuoto (`na == 0`).

#### 5. MAKE (Crea)
**Scenario SIA — Unione di due listini codici**

`merge_listini.cpp`: due array di codici già ordinati, risultato fuso in un terzo array, stampa. Funzione `merge` dedicata.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
void merge(const int a[], int na, const int b[], int nb, int c[]) {
    // ...
}
int main() { return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- Merge sort = dividi, ordina, **fondi**
- Merge di due sequenze ordinate: confronta le teste
- Serve spazio per l’array risultato
- Qui abbiamo padroneggiato il merge; la ricorsione completa è il passo successivo naturale

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai confrontato strategie di ordinamento.
Nel prossimo capitolo, `29_database_in_memoria_progetto`, metterai insieme
`struct` e array in un piccolo database in memoria.

## 🗄️ L’Archivio in RAM: array di struct

> "Una tabella è un insieme di righe con le stesse colonne."  
> — *Modello relazionale in miniatura*

Un database vero sta su disco e parla SQL.  
In memoria, puoi simulare una **tabella** con un **array di struct**: ogni elemento è una riga; ogni campo della struct è una colonna.

> 💡 **Metafora: foglio clienti / movimenti**  
> - `struct Movimento` = colonne (id, descrizione, importo)  
> - `Movimento tab[100]` = fino a 100 righe  
> - `n` = quante righe sono **realmente** usate

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Definire una struct-record e un array di record
- Scorrere le righe “vive” (`0..n-1`) per elenchi e totali

---

### 🔬 Laboratorio PRIMM: Tre movimenti di cassa

#### 1. PREDICT (Prevedi)

```cpp
struct Record { int id; double importo; };
Record tabella[100];
```

Cosa rappresenta `Record tabella[100];` se Record è una struct?

[(X)] Fino a 100 righe con gli stessi campi
[( )] Un solo record con 100 campi
[( )] Un file su disco
[( )] Una matrice 100×100 di int

<details>
<summary>💡 Spiegazione</summary>
Array di struct = molte righe, stesso schema di colonne. Non è un file: vive finché il programma è in esecuzione.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file movimenti_cassa.cpp
 * @brief Mini-archivio movimenti in RAM.
 */
#include <iostream>
#include <string>

struct Movimento {
    int id;
    std::string desc;
    double importo;
};

int main() {
    Movimento tab[10];
    int n = 0;

    tab[n++] = {1, "Vendita bancone", 25.0};
    tab[n++] = {2, "Reso cliente", -5.0};
    tab[n++] = {3, "Vendita online", 40.0};

    double saldo = 0.0;
    for (int i = 0; i < n; ++i) {
        std::cout << tab[i].id << " | " << tab[i].desc
                  << " | " << tab[i].importo << '\n';
        saldo = saldo + tab[i].importo;
    }
    std::cout << "Saldo movimenti: " << saldo << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Simbolo | Significato |
|---------|-------------|
| `tab[i]` | Riga i-esima |
| `tab[i].importo` | Campo della riga |
| `n` | Numero di righe valide (non confonderlo con la capacità 10) |

#### 4. MODIFY (Modifica)
1. Aggiungi un quarto movimento e verifica `n` e il saldo.
2. Funzione `double totale(const Movimento tab[], int n)`.
3. Stampa solo i movimenti con `importo < 0` (uscite).

#### 5. MAKE (Crea)
**Scenario SIA — Archivio movimenti contabili**

`archivio_movimenti.cpp`: struct, array, almeno 5 movimenti di esempio, elenco completo, totale, conteggio positivi/negativi. Doxygen se il file cresce.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
#include <string>
struct Movimento { /* ... */ };
double totale(const Movimento tab[], int n) { return 0.0; }
int main() { return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- Tabella in RAM ≈ array di struct
- Capacità ≠ numero di righe usate (`n`)
- Si scorre con `for` su `0..n-1`
- È il ponte concettuale verso i database veri

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai integrato dati e algoritmi in un database in memoria.
Nel prossimo capitolo, `30_ricorsione_e_strutture_ricorsive`, affronti i
problemi definiti in termini di una versione più piccola di se stessi:
**ricorsione**.

## 🔁 Il Problema che Chiama Se Stesso: ricorsione

> "Per capire n, capisci n−1; poi combina."  
> — *Schema divide et impera*

Una funzione **ricorsiva** si richiama su un’istanza **più piccola** dello stesso problema, finché raggiunge un **caso base**.

> 💡 **Metafora: matrioske contabili**  
> Per chiudere il totale di n movimenti: prendi l’importo dell’ultimo e **aggiungilo** al totale dei primi n−1.  
> Caso base: zero movimenti → totale 0.

Attenzione: senza caso base si ottiene **ricorsione infinita** (stack overflow).

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Scrivere una funzione ricorsiva con caso base chiaro
- Tracciare le chiamate su un esempio piccolo (fattoriale o somma)

*Non* affrontiamo qui liste collegate complete: restiamo su problemi numerici/array.

---

### 🔬 Laboratorio PRIMM: Fattoriale (per vedere lo stack)

#### 1. PREDICT (Prevedi)

```cpp
int f(int n) {
    if (n <= 0) return 1; // ?
    return n * f(n - 1);
}
```

Cosa deve avere ogni funzione ricorsiva corretta?

[( )] Obbligo di variabili globali
[( )] Niente `return`
[(X)] Almeno un caso base che interrompe la ricorsione
[( )] Solo chiamate ricorsive, senza mai fermarsi

<details>
<summary>💡 Spiegazione</summary>
Senza un if di arresto la catena di chiamate non termina. Il caso base è obbligatorio.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file fattoriale.cpp
 * @brief Esempio didattico di ricorsione con caso base.
 */
#include <iostream>

int fattoriale(int n) {
    if (n <= 1) {
        return 1;  // caso base
    }
    return n * fattoriale(n - 1);
}

int main() {
    std::cout << fattoriale(5) << '\n';  // 120
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Chiamata | Ritorna |
|----------|---------|
| `fattoriale(1)` | `1` |
| `fattoriale(2)` | `2 * 1` |
| `fattoriale(3)` | `3 * 2` |
| … | … |

Usa [Python Tutor](https://pythontutor.com/cpp.html) e osserva i **frame** sullo stack.

#### 4. MODIFY (Modifica)
1. Calcola `fattoriale(0)` e `fattoriale(1)`.
2. Scrivi `int potenza(int base, int exp)` ricorsiva (`exp == 0` → 1).
3. Versione **iterativa** equivalente del fattoriale e confronta leggibilità.

#### 5. MAKE (Crea)
**Scenario SIA — Totale ricorsivo di importi**

`somma_ricorsiva.cpp`: funzione `double somma(const double a[], int n)` ricorsiva  
(`n == 0` → 0; altrimenti `a[n-1] + somma(a, n-1)`). Dimostrazione in `main` su un piccolo array di movimenti.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
double somma(const double a[], int n) {
    if (n <= 0) return 0.0;
    return a[n - 1] + somma(a, n - 1);
}
int main() { /* ... */ return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- Ricorsione = caso base + passo che riduce il problema
- Ogni chiamata ha il proprio frame sullo stack
- Senza caso base → ricorsione infinita
- Utile quando il problema ha struttura naturale “a pezzi più piccoli”

---

### ➡️ Prossimo passo nel percorso
Nel precedente blocco hai consolidato array, struct, ricerca, ordinamento e
ricorsione. Nel prossimo capitolo, `31_da_struct_a_class`, inizierai il passaggio
da dati raggruppati a oggetti con responsabilità.


## 🏢 Dal cartellino al reparto: `struct` → `class` e incapsulamento

> "Non tutti possono modificare il listino: solo chi ha la responsabilità del reparto."  
> — *Governance dei dati aziendali*

Nel Blocco 2 l’`Articolo` era una **`struct`**: tutti i campi pubblici, come un cartellino lasciato sul bancone.  
Funziona, ma chiunque può scrivere `prezzo = -10` e rompere le regole di business.

Una **`class`** permette l’**incapsulamento**: stato **privato**, sportelli **pubblici** (metodi) che rispettano gli invarianti.

> 💡 **Metafora: reparto a porta chiusa**  
> - Dati `private` = archivio interno del reparto  
> - Metodi `public` = sportello unico (chiedi, non frugare nei cassetti)  
> - Invariante = “prezzo e giacenza non negativi”

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Dichiarare una `class` con membri `private` e interfaccia `public`
- Spiegare perché l’incapsulamento protegge le regole aziendali sui dati

---

### ⚙️ In breve

```cpp
class Articolo {
private:
    std::string codice;
    double prezzo;
public:
    void setPrezzo(double p);
    double getPrezzo() const;
};
```

Fuori dalla classe: solo i metodi pubblici. Niente `a.prezzo = …`.

---

### 🔬 Laboratorio PRIMM: Articolo protetto

#### 1. PREDICT (Prevedi)

```cpp
class Articolo {
private:
    double prezzo;
public:
    void setPrezzo(double p);
};
Articolo a;
a.prezzo = -5;
```

Se `prezzo` è `private` in una `class`, da `main` posso scrivere `a.prezzo = -5`?

[( )] Sì, ma solo con double
[(X)] No: accesso vietato fuori dalla classe
[( )] Sì, sempre
[( )] Solo se il file si chiama main.cpp

<details>
<summary>💡 Spiegazione</summary>
I membri private non sono accessibili da <code>main</code>. Serve un metodo pubblico che validi il valore.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file articolo_class.cpp
 * @brief Incapsulamento minimo su un articolo di magazzino.
 */
#include <iostream>
#include <string>

class Articolo {
private:
    std::string codice;
    double prezzo;
public:
    void setCodice(const std::string& c) { codice = c; }
    void setPrezzo(double p) {
        if (p < 0.0) {
            prezzo = 0.0;
        } else {
            prezzo = p;
        }
    }
    std::string getCodice() const { return codice; }
    double getPrezzo() const { return prezzo; }
};

int main() {
    Articolo a;
    a.setCodice("A-100");
    a.setPrezzo(12.5);
    a.setPrezzo(-3.0);  // corretta a 0
    std::cout << a.getCodice() << " → " << a.getPrezzo() << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Elemento | Ruolo |
|----------|--------|
| `private` | Stato interno |
| `setPrezzo` | Unico punto che può cambiare il prezzo (con regola) |
| `getPrezzo` | Lettura controllata |

Prova a decommentare mentalmente `a.prezzo = 1`: non compila.

#### 4. MODIFY (Modifica)
1. Aggiungi `giacenza` privata con `setGiacenza` / `getGiacenza` (mai negativa).
2. Metodo `void scheda()` che stampa codice, prezzo, giacenza.
3. Se `giacenza == 0`, stampa anche `"ESAURITO"`.

#### 5. MAKE (Crea)
**Scenario SIA — Articolo di magazzino a interfaccia chiusa**

`articolo_classe.cpp`: classe `Articolo` completa (codice, prezzo, giacenza), setter con validazione, `scheda()`, dimostrazione in `main`.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
#include <string>
class Articolo {
private:
    // ...
public:
    // setter / getter / scheda
};
int main() { return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- `class` = dati privati + sportelli pubblici
- Incapsulamento = proteggere gli invarianti
- Fuori si usano i metodi, non i campi
- Stesso dominio del `struct`, responsabilità diverse

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai visto il passaggio da `struct` a `class`.
Nel prossimo capitolo, `32_const_correttezza_oggetti`, costruirai oggetti
**già validi** con i costruttori.


## 👁️ Consultare senza modificare: metodi `const`

> "In audit puoi leggere la pratica, non alterarla."  
> — *Controllo interno*

Alcune operazioni sono di **sola lettura**: scheda, getter, report.  
In C++ si marca il metodo con **`const`**: promette di non modificare lo stato dell’oggetto.

> 💡 **Metafora: badge visitatore**  
> Entri in consultazione: vedi i documenti, non li firmi.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Dichiarare metodi `const` per letture
- Usare oggetti `const` e capire perché servono getter `const`

---

### 🔬 Laboratorio PRIMM

#### 1. PREDICT (Prevedi)

```cpp
void scheda() const { giacenza = 0; }
```

Un metodo `void scheda() const` può assegnare `giacenza = 0` nel corpo?

[(X)] No: metodo const non modifica lo stato
[( )] Sì
[( )] Solo se giacenza è public
[( )] Solo in main

<details>
<summary>💡 Spiegazione</summary>
Il <code>const</code> dopo i parametri vieta di modificare i membri non mutable dell’oggetto.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file scheda_const.cpp
 * @brief Metodi const per sola lettura.
 */
#include <iostream>
#include <string>

class Articolo {
private:
    std::string codice;
    double prezzo;
public:
    Articolo(const std::string& c, double p) : codice(c), prezzo(p < 0 ? 0 : p) {}
    double getPrezzo() const { return prezzo; }
    void scheda() const {
        std::cout << codice << " € " << prezzo << '\n';
    }
};

void stampa(const Articolo& a) {
    a.scheda();  // ok: scheda è const
}

int main() {
    const Articolo a("A-100", 9.5);
    stampa(a);
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Situazione | Consentito? |
|------------|-------------|
| `getPrezzo() const` su oggetto `const` | Sì |
| Metodo non-const su oggetto `const` | No |
| `const Articolo&` in lettura | Preferibile (niente copia, niente modifica) |

#### 4. MODIFY (Modifica)
1. Aggiungi `getCodice() const`.
2. Prova un metodo non-const su `const Articolo` e osserva l’errore del compilatore.
3. Formatta il prezzo con `iomanip` dentro `scheda() const`.

#### 5. MAKE (Crea)
**Scenario SIA — Scheda articolo in sola lettura**

`scheda_const.cpp`: classe con almeno due metodi `const`; funzione libera `stampa(const Articolo&)`.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
#include <string>
class Articolo { /* getters const, scheda const */ };
int main() { return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- `const` sul metodo = sola lettura
- Getter e report devono essere `const`
- Oggetti `const` e riferimenti `const&` collaborano
- Errori di const-correttezza li segnala il compilatore

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai protetto lo stato con `const`.
Nel prossimo capitolo, `33_costruttori_e_invarianti`, costruirai oggetti composti da
altri oggetti: **composizione**.

## 📋 Assunzione in organico: costruttori e oggetto ben formato

> "Non esiste un dipendente senza matricola: non dovrebbe esistere un articolo senza codice e prezzo coerente."  
> — *Anagrafica e qualità del dato*

Con soli setter, si può dimenticare di inizializzare.  
Il **costruttore** è il contratto di **creazione**: quando l'oggetto nasce, è già in uno stato sensato.

> 💡 **Metafora: assunzione**  
> All'ingresso in azienda compili i dati obbligatori.  
> Il costruttore fa lo stesso per l'oggetto: niente "mezze pratiche".

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Dichiarare e usare un costruttore con parametri
- Far nascere un oggetto già coerente con gli invarianti di base

---

### ⚙️ In breve

```cpp
class Articolo {
private:
    std::string codice;
    double prezzo;
public:
    Articolo(const std::string& c, double p) {
        codice = c;
        setPrezzo(p);
    }
    void setPrezzo(double p);
    double getPrezzo() const;
};
```

Creazione: `Articolo a("A-100", 12.5);`

---

### 🔬 Laboratorio PRIMM: Articolo costruito bene

#### 1. PREDICT (Prevedi)

```cpp
class Articolo {
public:
    Articolo(const std::string& c, double p);
};
Articolo a("A-1", 10.0);
```

Dopo la costruzione di un Articolo con codice e prezzo tramite costruttore, i campi sono già impostati?


[(X)] Sì: il costruttore inizializza lo stato
[( )] No: i private restano indefiniti
[( )] Solo se c'è anche il distruttore
[( )] No: serve sempre setCodice dopo

<details>
<summary>💡 Spiegazione</summary>
Il costruttore viene eseguito alla creazione: codice e prezzo partono già impostati.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file articolo_ctor.cpp
 * @brief Costruttore che impone uno stato iniziale.
 */
#include <iostream>
#include <string>

class Articolo {
private:
    std::string codice;
    double prezzo;
public:
    Articolo(const std::string& c, double p) {
        codice = c;
        if (p < 0.0) prezzo = 0.0;
        else prezzo = p;
    }
    double getPrezzo() const { return prezzo; }
    std::string getCodice() const { return codice; }
};

int main() {
    Articolo a("A-100", 12.5);
    Articolo b("B-200", -4.0);
    std::cout << a.getCodice() << " " << a.getPrezzo() << '\n';
    std::cout << b.getCodice() << " " << b.getPrezzo() << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Momento | Cosa succede |
|---------|----------------|
| `Articolo a(...)` | Alloca l'oggetto e chiama il costruttore |
| Corpo del ctor | Inizializza i campi private |
| Dopo | `main` usa solo metodi pubblici |

#### 4. MODIFY (Modifica)
1. Aggiungi `giacenza` al costruttore (default 0).
2. Costruttore a tre parametri: codice, prezzo, giacenza.
3. Metodo `scheda()` e usalo in `main` su due articoli.

#### 5. MAKE (Crea)
**Scenario SIA — Conto corrente ben formato**

`conto_costruttore.cpp`: classe `ContoCorrente` con IBAN, intestatario, saldo; costruttore che non lascia saldo iniziale negativo (o lo porta a 0); stampa riepilogo.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
#include <string>
class ContoCorrente {
private:
    std::string iban;
    double saldo;
public:
    ContoCorrente(const std::string& i, double s);
};
int main() { return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- Costruttore = nascita controllata dell'oggetto
- Meglio invarianti rispettati **subito**
- Si può riusare la logica dei setter nel ctor
- Nome uguale alla classe, niente tipo di ritorno

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai creato oggetti coerenti con i costruttori.
Nel prossimo capitolo, `34_metodi_e_responsabilita`, definirai cosa sa fare
l'oggetto attraverso metodi e responsabilità.


## 🛠️ Cosa sa fare il reparto: metodi e responsabilità

> "Il reparto non espone i cassetti: espone le *operazioni* consentite."  
> — *Servizi applicativi*

I **metodi** sono le mansioni dell’oggetto: caricare, scaricare, stampare la scheda.  
`main` coordina; l’oggetto applica le regole sul proprio stato.

> 💡 **Metafora: mansioni**  
> `carica(n)` e `scarica(n)` sono procedure interne al magazzino articolo, non calcoli sparsi in `main`.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Aggiungere metodi di istanza che modificano o leggono lo stato privato
- Assegnare responsabilità chiare all’oggetto (non al `main`)

---

### 🔬 Laboratorio PRIMM: Carico e scarico

#### 1. PREDICT (Prevedi)

```cpp
Articolo a("A", 1.0);
a.scheda();
```

Chi può chiamare un metodo public di Articolo?

[(X)] Chiunque abbia un oggetto Articolo (es. main)
[( )] Solo codice dentro la class
[( )] Nessuno
[( )] Solo il costruttore

<details>
<summary>💡 Spiegazione</summary>
I metodi public sono l’interfaccia usabile da <code>main</code> e da altre funzioni.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file articolo_metodi.cpp
 * @brief Metodi di business su Articolo.
 */
#include <iostream>
#include <string>

class Articolo {
private:
    std::string codice;
    int giacenza;
public:
    Articolo(const std::string& c, int g) : codice(c), giacenza(g < 0 ? 0 : g) {}
    void carica(int n) {
        if (n > 0) giacenza += n;
    }
    bool scarica(int n) {
        if (n <= 0 || n > giacenza) return false;
        giacenza -= n;
        return true;
    }
    void scheda() const {
        std::cout << codice << " giacenza=" << giacenza << '\n';
    }
};

int main() {
    Articolo a("A-100", 10);
    a.carica(5);
    a.scarica(3);
    a.scheda();
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Metodo | Responsabilità |
|--------|----------------|
| `carica` | Aumenta giacenza se n>0 |
| `scarica` | Diminuisce solo se c’è disponibilità |
| `scheda` | Presenta lo stato (sola lettura) |

#### 4. MODIFY (Modifica)
1. Fai restituire a `scarica` un messaggio stampato in `main` in base al `bool`.
2. Aggiungi `int getGiacenza() const`.
3. Impedisci `carica` oltre una soglia massima (es. 1000).

#### 5. MAKE (Crea)
**Scenario SIA — Articolo di magazzino operativo**

`magazzino_articolo.cpp`: costruttore, `carica`, `scarica`, `scheda`; in `main` una piccola storia di movimenti.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
#include <string>
class Articolo { /* ... */ };
int main() { return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- Metodi = operazioni sullo stato dell’oggetto
- Regole di business vicino ai dati
- `main` orchestra, non micromanage i campi
- Nomi verbo+oggetto (`scarica`, `carica`)

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai assegnato responsabilità ai metodi.
Nel prossimo capitolo, `35_composizione_ha_un`, distinguerai metodi che
**non** modificano lo stato usando `const`.


## 🧩 L’azienda è fatta di pezzi: composizione (“ha un”)

> "Un ordine *ha un* cliente e *ha* delle righe: non *è un* cliente."  
> — *Modellazione del dominio*

La **composizione** collega oggetti per contenimento: la parte è un membro della classe.  
È spesso più naturale dell’ereditarietà forzata.

> 💡 **Metafora:** la pratica d’ordine nel faldone *include* la scheda cliente (copia di lavoro) e le righe.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Dichiarare una classe che **ha** un’altra classe come membro
- Costruire l’oggetto composto inizializzando le parti

---

### 🔬 Laboratorio PRIMM: Ordine con cliente

#### 1. PREDICT (Prevedi)

```cpp
class Ordine { Cliente cliente_; /* ... */ };
```

Se `Ordine` contiene un membro `Cliente cliente_`, la distruzione di `Ordine` coinvolge anche `cliente_`?

[( )] Solo con template
[( )] Solo con virtual
[(X)] Sì: il membro vive dentro l’oggetto composto
[( )] No: Cliente è sempre indipendente sullo heap

<details>
<summary>💡 Spiegazione</summary>
I membri oggetto hanno vita legata al contenitore: compositum e parte “value member”.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file ordine_composizione.cpp
 * @brief Ordine ha un Cliente.
 */
#include <iostream>
#include <string>

class Cliente {
private:
    std::string nome;
public:
    Cliente(const std::string& n) : nome(n) {}
    std::string getNome() const { return nome; }
};

class Ordine {
private:
    int id;
    Cliente cliente;
    double totale;
public:
    Ordine(int i, const Cliente& c, double t)
        : id(i), cliente(c), totale(t < 0 ? 0 : t) {}
    void scheda() const {
        std::cout << "Ordine " << id << " — "
                  << cliente.getNome() << " — € " << totale << '\n';
    }
};

int main() {
    Cliente cl("Rossi SRL");
    Ordine o(1001, cl, 250.0);
    o.scheda();
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Classe | Ruolo |
|--------|--------|
| `Cliente` | Parte riusabile |
| `Ordine` | Composto: ha id, cliente, totale |
| Costruttore di `Ordine` | Inizializza anche il membro `cliente` |

#### 4. MODIFY (Modifica)
1. Aggiungi `getTotale() const` su `Ordine`.
2. Aggiungi un campo `std::string note` all’ordine.
3. Crea due ordini per lo stesso cliente (due oggetti `Ordine`).

#### 5. MAKE (Crea)
**Scenario SIA — Ordine di vendita**

`ordine_cliente.cpp`: `Cliente` + `Ordine` in composizione; scheda leggibile; `main` dimostrativo.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
#include <string>
class Cliente { /* ... */ };
class Ordine { /* ... */ };
int main() { return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- Composizione = “ha un”, non “è un”
- Membri oggetto costruiti col contenitore
- Preferisci composizione quando non c’è vera specializzazione
- Basi solide prima dell’ereditarietà

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai composto oggetti con la relazione *ha un*.
Nel prossimo capitolo, `36_funzioni_template`, affronterai la relazione
*è un* con l'ereditarietà essenziale.


## 🔧 Stessa procedura, tipi diversi: funzioni template

> "Il confronto ‘chi è maggiore’ vale per pezzi e per prezzi."  
> — *Riuso algoritmico*

Una **funzione template** descrive un algoritmo **generico**: il compilatore genera le versioni per i tipi usati.

> 💡 **Metafora:** modulo aziendale standard compilato per reparti diversi (stessa procedura, dati diversi).

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Scrivere una funzione `template <typename T>` semplice
- Usarla con tipi diversi (`int`, `double`)

---

### 🔬 Laboratorio PRIMM

#### 1. PREDICT (Prevedi)

```cpp
massimo(3, 5);
massimo(2.5, 2.7);
```

Una funzione `template <typename T> T massimo(T a, T b)` può essere usata su `int` e su `double`?

[( )] Solo se T è class
[(X)] Sì, il compilatore istanzia le versioni necessarie
[( )] No, serve virtual
[( )] No, solo su int

<details>
<summary>💡 Spiegazione</summary>
Il compilatore crea istanze distinte di <code>massimo</code> per i tipi dedotti dagli argomenti.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file massimo_template.cpp
 * @brief Funzione template massimo.
 */
#include <iostream>

template <typename T>
T massimo(T a, T b) {
    return (a > b) ? a : b;
}

int main() {
    std::cout << massimo(3, 5) << '\n';
    std::cout << massimo(2.5, 2.7) << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Chiamata | T dedotto |
|----------|-----------|
| `massimo(3, 5)` | `int` |
| `massimo(2.5, 2.7)` | `double` |

I tipi devono supportare `>`.

#### 4. MODIFY (Modifica)
1. Scrivi `template <typename T> void scambia(T& a, T& b)`.
2. Usa `scambia` su due `double`.
3. Prova `massimo` su due `char`.

#### 5. MAKE (Crea)
**Scenario SIA — Utility generiche**

`util_template.cpp`: `massimo` e `scambia` template; demo su quantità (`int`) e prezzi (`double`).

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
template <typename T>
T massimo(T a, T b) { /* ... */ }
int main() { return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- Template = algoritmo generico
- Istanziazione a compile-time
- T deve offrire le operazioni usate
- Non è magia runtime: è generazione di codice

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai scritto funzioni generiche con i template.
Nel prossimo capitolo, `37_ereditarieta_essenziale`, userai il contenitore template
standard `std::vector`.


## 🌳 Specializzazioni in organigramma: ereditarietà essenziale

> "Entrata e uscita di cassa *sono* movimenti, con qualcosa in più."  
> — *Tassonomie contabili*

L’**ereditarietà** modellare il rapporto **“è un”**: la derivata riusa e specializza la base.  
In 3ª SIA restiamo a **due livelli**, una sola gerarchia semplice.

> 💡 **Metafora: organigramma**  
> `Movimento` generico; `Entrata` e `Uscita` specializzano il segno o l’etichetta.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Dichiarare una classe derivata `public` da una base
- Riusare attributi/metodi comuni senza duplicarli

---

### 🔬 Laboratorio PRIMM: Movimenti

#### 1. PREDICT (Prevedi)

```cpp
class Base { public: void f(); };
class Der : public Base {};
```

Una classe derivata public eredita i membri public della base?

[(X)] Sì, può usare f() su un oggetto Der
[( )] Solo se virtual
[( )] Solo nei template
[( )] No, mai

<details>
<summary>💡 Spiegazione</summary>
Con ereditarietà <code>public</code>, l’interfaccia public della base è usabile sulla derivata.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file movimenti_base.cpp
 * @brief Ereditarietà a due livelli.
 */
#include <iostream>
#include <string>

class Movimento {
protected:
    std::string desc;
    double importo;
public:
    Movimento(const std::string& d, double i) : desc(d), importo(i) {}
    void scheda() const {
        std::cout << desc << " " << importo << '\n';
    }
};

class Entrata : public Movimento {
public:
    Entrata(const std::string& d, double i) : Movimento(d, i < 0 ? -i : i) {}
};

class Uscita : public Movimento {
public:
    Uscita(const std::string& d, double i) : Movimento(d, i > 0 ? -i : i) {}
};

int main() {
    Entrata e("Vendita", 50);
    Uscita u("Affitto", 20);
    e.scheda();
    u.scheda();
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Classe | “È un” Movimento? |
|--------|-------------------|
| `Entrata` | Sì |
| `Uscita` | Sì |
| `protected` in base | Visibile alle derivate, non a `main` |

#### 4. MODIFY (Modifica)
1. Aggiungi `getImporto() const` nella base.
2. In `Uscita`, stampa prefisso `"USCITA"` sovrascrivendo `scheda` (senza virtual ancora: chiama solo su tipo statico Uscita).
3. Crea un terzo movimento di prova.

#### 5. MAKE (Crea)
**Scenario SIA — Prima nota semplificata**

`movimenti_ereditati.cpp`: base + due derivate; `main` elenca alcune entrate/uscite.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
#include <string>
class Movimento { /* ... */ };
class Entrata : public Movimento { /* ... */ };
class Uscita : public Movimento { /* ... */ };
int main() { return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- Ereditarietà = “è un”
- Una gerarchia poco profonda
- `protected` per le derivate
- Non usare ereditarietà al posto della composizione

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai definito gerarchie con l'ereditarietà.
Nel prossimo capitolo, `38_polimorfismo_virtual`, otterrai comportamenti diversi
a runtime nello stesso sportello con `virtual`.


## 🎭 Stesso sportello, comportamenti diversi: `virtual`

> "Chiami ‘stampa movimento’ allo sportello unico: dietro, procedure diverse."  
> — *Servizi uniformi, implementazioni specializzate*

Il **polimorfismo** via `virtual` permette di usare un puntatore/riferimento alla **base** e ottenere il comportamento della **derivata**.

> 💡 **Metafora:** un solo sportello “scheda”; ogni tipo di movimento risponde a modo suo.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Dichiarare un metodo `virtual` e fare override nella derivata
- Usare un puntatore alla base per invocare il comportamento dinamico

*Nota:* esempio didattico con puntatori; la gestione avanzata della memoria non è il focus.

---

### 🔬 Laboratorio PRIMM

#### 1. PREDICT (Prevedi)

```cpp
Base* p = new Derivata();
p->scheda();
```

Con `scheda` virtuale e puntatore a Base che punta a Derivata, quale `scheda` viene chiamata?

[( )] Nessuna
[( )] Sempre e solo quella di Base
[(X)] Quella della Derivata se scheda è virtual
[( )] Solo se template

<details>
<summary>💡 Spiegazione</summary>
Con <code>virtual</code>, il tipo dinamico dell’oggetto decide quale versione eseguire.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file virtual_scheda.cpp
 * @brief Override virtuale di scheda().
 */
#include <iostream>
#include <string>

class Movimento {
protected:
    std::string desc;
public:
    Movimento(const std::string& d) : desc(d) {}
    virtual void scheda() const {
        std::cout << "MOV " << desc << '\n';
    }
};

class Entrata : public Movimento {
public:
    Entrata(const std::string& d) : Movimento(d) {}
    void scheda() const override {
        std::cout << "ENTRATA " << desc << '\n';
    }
};

int main() {
    Entrata e("Vendita bancone");
    Movimento* p = &e;
    p->scheda();
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Tipo statico di `p` | Tipo dinamico | `scheda` chiamata |
|---------------------|---------------|-------------------|
| `Movimento*` | `Entrata` | `Entrata::scheda` se virtual |

Togli `virtual` mentalmente: cosa cambierebbe?

#### 4. MODIFY (Modifica)
1. Aggiungi `Uscita` con override di `scheda`.
2. Chiama `scheda` su due puntatori diversi.
3. Aggiungi un campo importo e stampalo negli override.

#### 5. MAKE (Crea)
**Scenario SIA — Report eterogeneo**

`report_movimenti_virtual.cpp`: base con `virtual scheda`, almeno due derivate, dimostrazione via puntatori alla base.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
#include <string>
class Movimento { public: virtual void scheda() const; /* ... */ };
int main() { return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- `virtual` abilita il binding dinamico
- `override` rende esplicita l’intenzione
- Utile per collezioni eterogenee di “stesso ruolo”
- Restare su esempi piccoli in 3ª SIA

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai separato comportamento comune e speciale a runtime.
Nel prossimo capitolo, `39_overloading_operatori_essenziale`, farai parlare il
dominio con operatori come `+` e `<<`.


## 💬 Linguaggio del dominio: overloading essenziale (`<<`)

> "Meglio `std::cout << articolo` che quattro getter in fila."  
> — *API leggibile*

L’**overloading** degli operatori adatta la sintassi al dominio.  
In questo chunk un solo focus: **`operator<<`** per l’output.

> 💡 **Metafora:** il modulo di stampa dello scontrino sa come disporre i campi dell’articolo.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Dichiarare `operator<<` per una classe semplice
- Stampare un oggetto con `std::cout << obj`

---

### 🔬 Laboratorio PRIMM

#### 1. PREDICT (Prevedi)

```cpp
std::cout << articolo;
```

A cosa serve tipicamente sovraccaricare `operator<<` per una classe?

[(X)] Stampare l’oggetto in modo leggibile su uno stream
[( )] Creare template
[( )] Aprire un file in automatico
[( )] Sostituire il costruttore

<details>
<summary>💡 Spiegazione</summary>
<code>operator&lt;&lt;</code> definisce come inserire l’oggetto in uno <code>ostream</code>.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file articolo_ostream.cpp
 * @brief operator<< per Articolo.
 */
#include <iostream>
#include <string>

class Articolo {
private:
    std::string codice;
    double prezzo;
public:
    Articolo(const std::string& c, double p) : codice(c), prezzo(p) {}
    friend std::ostream& operator<<(std::ostream& os, const Articolo& a) {
        os << a.codice << " €" << a.prezzo;
        return os;
    }
};

int main() {
    Articolo a("A-100", 12.5);
    std::cout << a << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Elemento | Ruolo |
|----------|--------|
| `friend` | Accesso ai private per la stampa |
| `return os` | Consente `cout << a << b` |
| `const Articolo&` | Non modifica l’oggetto |

#### 4. MODIFY (Modifica)
1. Formatta il prezzo con due decimali (`iomanip`).
2. Aggiungi la giacenza in stampa.
3. Stampa due articoli in sequenza.

#### 5. MAKE (Crea)
**Scenario SIA — Scheda stampabile**

`stampa_articolo_op.cpp`: classe con `operator<<`; `main` dimostra almeno due stampe.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
#include <string>
class Articolo { /* friend operator<< */ };
int main() { return 0; }
```
</details>

---

### 📝 Riepilogo tascabile
- Un operatore per chunk: qui solo `<<`
- Restituisci lo stream
- Preferisci `const&` sul parametro oggetto
- Leggibilità del dominio > acrobazie

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai personalizzato operatori per un tipo.
Nel prossimo capitolo, `40_vector_come_cliente`, definirai procedure uguali
che funzionano su tipi diversi.


## 📦 Il magazzino elastico: usare `std::vector` (cliente del template)

> "Non prenotare 100 scaffali se oggi ne bastano 3: lo scaffale cresce con la merce."  
> — *Capacità operativa*

`std::vector<T>` è un array **dinamico** offerto dalla libreria: classe **template** già pronta.  
Qui sei **cliente**: la usi, non la riscrivi.

> 💡 **Metafora:** magazzino elastico — `push_back` aggiunge un pezzo, `size` dice quanti ce ne sono.

---

### 🎯 Obiettivo di questo chunk
Alla fine di questa lezione sei in grado di:
- Dichiarare `std::vector<T>`, usare `push_back`, `size`, indice e range-for
- Confrontare l’idea con l’array grezzo a dimensione fissa

---

### 🔬 Laboratorio PRIMM

#### 1. PREDICT (Prevedi)

```cpp
std::vector<int> v;
v.push_back(3);
v.push_back(5);
```

Dopo `v.push_back(3); v.push_back(5);`, quanto vale `v.size()`?

[( )] 0
[( )] 5
[( )] Indefinito
[(X)] 2

<details>
<summary>💡 Spiegazione</summary>
Ogni <code>push_back</code> aggiunge un elemento: la size diventa 2.
</details>

#### 2. RUN (Esegui)

```cpp
/**
 * @file vector_importi.cpp
 * @brief vector di importi.
 */
#include <iostream>
#include <vector>

int main() {
    std::vector<double> importi;
    importi.push_back(10.0);
    importi.push_back(25.5);
    importi.push_back(7.0);

    double somma = 0.0;
    for (double x : importi) {
        somma += x;
    }
    std::cout << "N=" << importi.size() << " somma=" << somma << '\n';
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE (Investiga)

| Operazione | Significato |
|------------|-------------|
| `push_back` | Aggiunge in coda |
| `size()` | Quanti elementi |
| `v[i]` | Accesso (attenzione ai bounds) |
| range-for | Scorre tutti gli elementi |

#### 4. MODIFY (Modifica)
1. Stampa ogni importo su una riga.
2. Calcola il massimo con un ciclo.
3. Usa `std::vector<int>` per quantità pezzi.

#### 5. MAKE (Crea)
**Scenario SIA — Lista movimenti variabile**

`movimenti_vector.cpp`: `vector<double>` (o di `struct`/`class` se vuoi collegare il Blocco 3), caricamento di almeno 5 valori, somma e media.

<details>
<summary>💡 Scaffold</summary>

```cpp
#include <iostream>
#include <vector>
int main() {
    std::vector<double> v;
    // push_back ...
    return 0;
}
```
</details>

---

### 📝 Riepilogo tascabile
- `vector` = sequenza dinamica
- `push_back` / `size` / range-for
- Preferibile all’array grezzo quando N non è fisso
- Sei utente di un template della std library

---

### ➡️ Prossimo passo nel percorso
Nel capitolo precedente hai gestito collezioni con `std::vector`.
Nel prossimo capitolo, `41_progetto_oop_gestionale`, metterai insieme gli
oggetti in un mini-progetto gestionale.


## 🏗️ Mini-progetto: gestionale a oggetti in memoria

> "Chiudi il corso applicando reparti-oggetto a un caso aziendale completo (in RAM)."  
> — *Obiettivo di sintesi Blocco 3*

Questo capitolo è un **laboratorio di progetto**, non un nuovo costrutto isolato.  
Integra: `class`, costruttori, metodi, (opzionale) composizione o ereditarietà leggera, `std::vector`, output leggibile.

> 💡 **Metafora:** piccolo sistema informativo aziendale che vive mentre il programma è in esecuzione.

---

### 🎯 Obiettivo di questo chunk
Alla fine del progetto sei in grado di:
- Progettare almeno due classi coerenti con un dominio SIA
- Usare una collezione dinamica di oggetti e produrre un report

---

### 📋 Rubrica minima (Must)

| Requisito | Dettaglio |
|-----------|-----------|
| Classi | ≥ 2 classi con dati `private` e interfaccia `public` |
| Costruzione | Almeno un costruttore con parametri su ciascuna classe principale |
| Collezione | `std::vector` di oggetti (o di puntatori se usi polimorfismo) |
| Report | Output formattato (anche semplice) di elenco + totale/i |
| Documentazione | `@brief` sulle classi o sui metodi pubblici principali |

**Plus (Should):** composizione *oppure* ereditarietà a 2 livelli; metodo `const`; `operator<<`.

---

### 🔬 Traccia consigliata (PRIMM leggero)

#### 1. PREDICT (Prevedi)

```cpp
// rubrica progetto OOP
```

Nel mini-progetto, perché dati private + metodi public sono un requisito?

[( )] Solo per i template
[(X)] Per proteggere gli invarianti e definire un’interfaccia chiara
[( )] Solo per usare vector
[( )] Perché altrimenti non compila mai

#### 2. RUN — scheletro di partenza

```cpp
/**
 * @file gestionale_oop_stub.cpp
 * @brief Punto di partenza progetto.
 */
#include <iostream>
#include <string>
#include <vector>

// TODO: class Cliente / Articolo / Movimento ...

int main() {
    std::cout << "Gestionale OOP — in costruzione\n";
    return 0;
}
```
@LIA.cpp

#### 3. INVESTIGATE
Definisci su carta: elenco classi, attributi private, metodi public, relazioni (ha-un / è-un).

#### 4. MODIFY
Implementa a incrementi: prima una classe, poi la seconda, poi il `vector`, poi i totali.

#### 5. MAKE (consegna Classroom50)
**Scenario a scelta (uno):**
- Magazzino articoli + giacenze e valore inventario  
- Prima nota: movimenti di cassa e saldo  
- Listino clienti + ordini (composizione)

File di consegna: `gestionale_oop.cpp` (e header se li separi).

<details>
<summary>💡 Scaffold minimo</summary>

```cpp
#include <iostream>
#include <string>
#include <vector>
class Articolo { /* ... */ };
int main() {
    std::vector<Articolo> magazzino;
    // ...
    return 0;
}
```
</details>

---

### 📝 Riepilogo tascabile
- Il progetto **unisce** i chunk 26–35
- Meglio poche classi chiare che tante vuote
- Invarianti e interfaccia public prima della “fantasia”
- Consegna = codice leggibile + report dimostrativo

---

### ➡️ Fine Blocco 3
Hai un percorso da `struct` a oggetti, template da utente e un gestionale in memoria.  
I prossimi passi “mondo reale” (file, GUI, DB) restano fuori da questo corso di base.
