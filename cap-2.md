---
titolo: "Le scatole con l'etichetta"
sottotitolo: "Tipi di variabili in C++: int, string, bool, char, double, float e const"
capitolo: 2
stato: bozza
tag: [cpp, variabili, int, string, bool, char, double, float, const]
---

# Capitolo 2: Le scatole con l'etichetta
*Tipi di variabili in C++: int, string, bool, char, double, float e const*

> [!summary] In 2 righe (TL;DR)
> Una variabile è una scatola in memoria con un nome. Il **tipo** dice che roba ci puoi mettere dentro: interi (`int`), singolo carattere (`char`), testo (`string`), decimali (`float` e `double`), vero/falso (`bool`) o valori bloccati che non cambiano mai (`const`).

---

## 1. Variabili intere (`int`)

Servono per i **numeri interi** (positivi, negativi o zero), senza virgola.

```cpp
int eta = 19;
int saldo = -50;
```

> [!warning] Occhio alla virgola
> Se scrivi `int prezzo = 3.5;`, il C++ taglia la virgola e tiene solo `3`.

---

## 2. Caratteri singoli (`char`)

Salva **un solo carattere** (lettera, cifra o simbolo) tra **apici singoli** `' '`.

```cpp
char iniziale = 'L';
char voto = 'A';
```

> [!tip] Differenza veloce con `string`
> `char` = 1 carattere (`'A'`). `string` = parola o frase (`"Ciao"`).

---

## 3. Variabili di stringa (`string`)

Servono per **parole o frasi**. Richiedono `#include <string>`.

```cpp
#include <string>

string nome = "Leonardo";
string fraseVuota = "";
```

---

## 4. Numeri con la virgola (`float` e `double`)

Servono per i **decimali**:

* **`float`**: precisione standard (più leggero in memoria, nei letterali spesso si usa il suffisso `f`).
* **`double`**: doppia precisione (più preciso; di solito è la scelta predefinita quando vuoi decimali senza pensarci).

```cpp
float peso = 68.5f;
double prezzo = 19.99;
```

> [!note] Regola pratica
> Se non hai vincoli particolari di memoria, usa **`double`** per i decimali.

---

## 5. Variabili booleane (`bool`)

Accettano solo **due stati**: vero (`true`) o falso (`false`). Ottime per flag, permessi o condizioni.

```cpp
bool haLaPatente = true;
bool gameOver = false;
```

---

## 6. Costanti (`const`)

Non è un tipo a parte, ma un **blocco di sicurezza**: metti `const` davanti al tipo e quel valore non potrà più essere riassegnato.

```cpp
const double IVA = 0.22;
const int MAX_TENTATIVI = 3;
```

> [!warning] Perché usarle
> Se provi a modificare una costante più avanti (es. `IVA = 0.10;`), il compilatore ti ferma subito.

---

## 7. Tabella lampo

| Tipo | Cosa salva | Esempio | Cambia? |
| :--- | :--- | :--- | :--- |
| `int` | Numeri interi | `int anni = 19;` | Sì |
| `char` | Un solo carattere | `char grado = 'B';` | Sì |
| `string` | Testo / frasi | `string citta = "Roma";` | Sì |
| `float` | Decimali (precisione base) | `float x = 1.5f;` | Sì |
| `double` | Decimali (alta precisione) | `double y = 3.14159;` | Sì |
| `bool` | Vero / falso | `bool attivo = true;` | Sì |
| `const ...` | Valore bloccato | `const int ANNO = 2026;` | No |

---

## 8. Caccia all'errore (Trova i 4 bug)

```cpp
const int punteggio = 10;
char lettera = "A";
bool acceso = true;
double prezzo = 4.50;

punteggio = 20;
lettera = 'AB';
```

> [!example]- Soluzione (clicca per aprire su Obsidian)
> 1. `char lettera = "A";` → servono gli apici singoli `'A'`, non le virgolette doppie.
> 2. `punteggio = 20;` → non puoi riassegnare una `const`.
> 3. `lettera = 'AB';` → un `char` contiene un solo carattere, non due.

---

## 9. La regola dei 3 giri

- [ ] **Giro 1:** Copia i tipi in un file `.cpp` e stampali tutti con `cout`.
- [ ] **Giro 2:** Crea la scheda di un prodotto (nome `string`, codice `char`, prezzo `double`, sconto `float`, disponibile `bool`, `const` per l'IVA).
- [ ] **Giro 3:** Scrivi da zero almeno un esempio per ogni tipo senza guardare.

---
[← Capitolo 1](/C--_Per_adhd_dsa/cap-1.html) | [Indice](/C--_Per_adhd_dsa/) | [Capitolo 3 →](/C--_Per_adhd_dsa/cap-3.html)