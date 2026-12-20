---
titolo: "La scatola degli attrezzi"
sottotitolo: "Le basi del C++: librerie, input/output, stringhe e scheletro del programma"
capitolo: 1
stato: pronto-da-rivedere
tag: [cpp, basi, include, iostream, string, main]
---


*Le basi del C++: librerie, input/output, stringhe e scheletro del programma*

> [!summary] In 2 righe (TL;DR)
> In questo capitolo impari le basi assolute del C++: come si includono le librerie (`#include <...>`), come si scrive lo scheletro fisso di un programma (`int main()`), come far parlare il codice con `<iostream>` (`cin` / `cout`) e come gestire il testo con `<string>`.

---

## 1. Come si includono le librerie

Da solo il C++ sa fare pochissimo. Per fargli fare cose utili (come scrivere sullo schermo, leggere da tastiera o gestire frasi di testo) devi **includere una libreria**, cioè una cassetta di attrezzi già pronta.

Si scrive sempre in cima al file, così:

```cpp
#include <nome_libreria>
```

> [!warning] Regola d'oro: `<` e `>` sono obbligatori
> Non sono decorazioni: dicono al compilatore di cercare una libreria standard del C++. Se li dimentichi, se li inverti o usi le parentesi tonde `()` al posto di `< >`, il programma non parte.
>
> **Occhio al punto e virgola:** sulla riga di `#include` **non** si mette mai il `;` alla fine.

---

## 2. Lo scheletro fisso di ogni programma

Una volta incluse le librerie che ti servono, ogni programma C++ ha bisogno di un punto di partenza. Quel punto è sempre `int main()`.

```cpp
#include <iostream>
using namespace std;

int main() {
    // Qui dentro scrivi le istruzioni

    return 0;
}
```

Cosa fa ogni riga, senza giri di parole:

* `#include <iostream>` — carica gli strumenti per far parlare il programma.
* `using namespace std;` — ti evita di dover scrivere `std::` davanti a ogni comando base. **Qui il `;` ci vuole.**
* `int main() { ... }` — è il blocco principale. Il computer legge tutto quello che sta **dentro** le parentesi graffe `{` e `}`.
* `return 0;` — è il segnale di fine: dice al computer *"Tutto liscio, ho finito senza errori"*.
* `return 1` - è il segnale di fine: dice al computer "Il programma è finito ma con dei errori"

---

## 3. La libreria `<iostream>`

La libreria `<iostream>` è fondamentale per far parlare il programma con chi lo usa:

* **`cin >>`** è l'**input**: quello che scrivi tu dalla tastiera (es. `cin >> variabile;`).
* **`cout <<`** è l'**output**: quello che vedi sullo schermo (es. `cout << "Ciao!";`).
* `cerr <<` è l'output ma per gli errori.

> [!tip] Trucco visivo
> Guarda la direzione delle frecce:
> * `>>` porta il dato **dentro** la variabile (`cin`).
> * `<<` manda il dato **fuori** sullo schermo (`cout/cerr`).

> [!warning] Attenzione alla sintassi
> Non scrivere `cin >> ;` senza una variabile dopo le frecce: il compilatore si blocca subito. Ricorda anche di chiudere sempre ogni istruzione con il punto e virgola `;`.

---

## 4. La libreria `<string>`

La libreria `<string>` serve per lavorare con le **stringhe**, cioè parole o frasi di testo.

Per creare una variabile di tipo stringa si scrive così:

```cpp
#include <string>

string nome = "";
```

> [!warning] Attenzione alle virgolette
> Per il testo devi usare sempre le **virgolette doppie** `" "`. Gli apici singoli `' '` in C++ servono solo per un singolo carattere (es. `'A'`).

> [!tip] Piccolo extra: se la frase ha degli spazi
> Se usi `cin >> nome;`, il C++ si ferma al **primo spazio** (quindi se scrivi `Mario Rossi`, salva solo `Mario`). Per leggere un'intera frase con gli spazi si usa `getline(cin, nome);`.

---

## 5. Il programma completo (tutto insieme)

Mettiamo insieme `<iostream>`, `<string>`, `cin`, `cout` e lo scheletro base:

```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string nome = "";

    cout << "Come ti chiami? ";
    cin >> nome;

    cout << "Ciao, " << nome << "!" << endl;
    return 0;
}
```

---

## 6. Caccia all'errore (Trova i 4 bug)

Controlla questo codice: ci sono **4 errori**. Prova a trovarli prima di aprire la soluzione.

```cpp
#include (iostream);
#include <string>
using namespace std

int main() {
    string nome = 'Leonardo';
    cout >> "Ciao " << nome << endl;
    return 0;
}
```

> [!example]- Soluzione (clicca per aprire su Obsidian)
> 1. `#include (iostream);` → devono essere `<iostream>` e **senza** `;` finale.
> 2. `using namespace std` → manca il `;` alla fine.
> 3. `string nome = 'Leonardo';` → per le stringhe ci vogliono le virgolette doppie `"Leonardo"`, non gli apici singoli.
> 4. `cout >> "Ciao "` → le frecce di `cout` sono al contrario: va scritto `cout << "Ciao "`.

---

## 7. La regola dei 3 giri

- [ ] **Giro 1:** Ricopia il programma completo del punto 5 nel tuo editor e fallo partire.
- [ ] **Giro 2:** Cancella tutto tranne gli `#include` e riscrivilo cambiando la domanda (es. chiedi qual è il tuo colore preferito).
- [ ] **Giro 3:** Riscrivi tutto da zero senza guardare.

Quando al terzo giro compila al primo colpo, hai ufficialmente sbloccato le basi del C++.

---
[← Capitolo 0](/C--_Per_adhd_dsa/cap-0.html) | [Indice](/C--_Per_adhd_dsa/) | [Capitolo 2 →](/C--_Per_adhd_dsa/cap-2.html)