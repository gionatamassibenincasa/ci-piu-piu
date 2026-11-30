<!--
author:               Gionata Massi
email:                gionata.massi@savoiabenicasa.it
version:              2026-11-28
language:             it
narrator:             IT Italian Male
comment:              Appunti delle lezioni di Informatica - Classi terze ITE SIA - Anno Scolastico 26/27
import:               https://raw.githubusercontent.com/LiaScript/CodeRunner/master/README.md
import:               https://raw.githubusercontent.com/liascript-templates/plantUML/master/README.md
import:               https://raw.githubusercontent.com/gionata/PythonTutor/main/README.md
-->
[← Prec.](https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/lessons/06_chiedere-informazioni-01.md) · [Indice](https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/lessons/index.md) · [Corso](https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/README.md) · [Succ. →](https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/lessons/08_doxygen-01.md)

---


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

---

# Navigazione

Continua da qui:

- <a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/lessons/index.md">Indice delle lezioni</a>
- <a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/lessons/06_chiedere-informazioni-01.md">Lezione precedente (6 — Chiedere informazioni: leggere dati con std::cin)</a>
- <a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/gionatamassibenincasa/ci-piu-piu/main/dist/lessons/08_doxygen-01.md">Lezione successiva (8 — Parlare al futuro te stesso: documentazione Doxygen)</a>
