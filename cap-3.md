---
titolo: "Il cervello che decide e ripete"
sottotitolo: "Operatori matematici, operatori logici, condizioni (if/else) e cicli (for e while)"
capitolo: 3
stato: bozza
tag: [cpp, operatori, if-else, for, while, logica]
---

*Operatori matematici, operatori logici, condizioni (`if`/`else`) e cicli (`for` e `while`)*

> [!summary] In 2 righe (TL;DR)
> Qui il programma smette di essere solo una lista di stampe: fa conti (operatori matematici), valuta regole (operatori logici), sceglie strade (`if` / `else`) e ripete azioni senza stancarsi (`for` e `while`).

---

## 1. Operatori matematici

Servono per fare i calcoli sulle variabili numeriche.

| Operatore | Cosa fa | Esempio | Nota rapida |
| :--- | :--- | :--- | :--- |
| `+` | Somma | `a + b` | Funziona anche per incollare stringhe |
| `-` | Sottrazione | `a - b` | |
| `*` | Moltiplicazione | `a * b` | |
| `/` | Divisione | `a / b` | Tra due `int`, niente virgola (es. `5 / 2` fa `2`) |
| `%` | Resto della divisione | `a % b` | Utile per pari/dispari (`n % 2 == 0`) |

```cpp
int a = 10;
int b = 3;

cout << a + b << endl; // 13
cout << a / b << endl; // 3 (divisione intera)
cout << a % b << endl; // 1 (resto)
```

> [!warning] Occhio alla divisione tra interi
> Se `a` e `b` sono `int`, `10 / 3` fa `3`, non `3.33`. Se ti serve la virgola, almeno uno dei due deve essere `double` (es. `10.0 / 3`).

---

## 2. Operatori logici e confronti

Prima di decidere, il codice fa domande che rispondono **vero** o **falso**.

### Confronti
* `==` uguale a
* `!=` diverso da
* `<`, `<=`, `>`, `>=` minore, minore o uguale, maggiore, maggiore o uguale

### Logici
* `&&` (**AND**): vero solo se **entrambe** le condizioni sono vere.
* `||` (**OR**): vero se **almeno una** condizione è vera.
* `!` (**NOT**): inverte il risultato (vero diventa falso e viceversa).

```cpp
bool haBiglietto = true;
int eta = 19;

if (haBiglietto && eta >= 18) {
    cout << "Puoi entrare." << endl;
}
```

> [!tip] Differenza tra `=` e `==`
> `=` **assegna** un valore (`x = 5`). `==` **confronta** due valori (`x == 5`). Scambiarli dentro un `if` è un classico.

---

## 3. Condizioni: `if`, `else if` e `else`

Servono per far scegliere al programma quale blocco eseguire.

```cpp
int voto = 7;

if (voto >= 6) {
    cout << "Promosso" << endl;
} else if (voto == 5) {
    cout << "Quasi, riprova" << endl;
} else {
    cout << "Bocciato" << endl;
}
```

> [!note] Regola delle graffe `{ }`
> Mettile sempre, anche per una sola riga: riducono gli errori quando modifichi il codice in futuro.

---

## 4. Ciclo `while` (ripeti finché è vero)

Usa `while` quando **non sai in anticipo** quante volte dovrai ripetere un blocco, ma sai qual è la condizione per fermarti.

```cpp
int tentativi = 3;

while (tentativi > 0) {
    cout << "Tentativi rimasti: " << tentativi << endl;
    tentativi--; // scala di 1
}
```

> [!warning] Attenzione al ciclo infinito
> Se dimentichi di aggiornare la variabile della condizione (nell'esempio, `tentativi--`), il programma non esce più dal `while`.

---

## 5. Ciclo `for` (ripeti un numero preciso di volte)

Usa `for` quando hai un **contatore** chiaro: partenza, condizione di stop e passo.

```cpp
for (int i = 1; i <= 5; i++) {
    cout << "Giro numero " << i << endl;
}
```

Cosa c'è nelle tre parti:
1. `int i = 1` — dove parti.
2. `i <= 5` — finché è vera, continua.
3. `i++` — cosa fai alla fine di ogni giro (qui aumenti `i` di 1).

---

## 6. Caccia all'errore (Trova i 4 bug)

```cpp
int eta = 20;

if (eta = 18) {
    cout << "Diciotto anni esatti" << endl;
}

for (int i = 0; i < 3; i--) {
    cout << i << endl;
}

int x = 5;
if (x > 0 && < 10) {
    cout << "Nel range" << endl;
}
```

> [!example]- Soluzione (clicca per aprire su Obsidian)
> 1. `if (eta = 18)` → assegna `18` invece di confrontare; serve `eta == 18`.
> 2. `i--` nel `for` → `i` scende verso il basso e `i < 3` resta sempre vera (ciclo infinito).
> 3. `x > 0 && < 10` → manca la variabile dopo `&&`; serve `x > 0 && x < 10`.
> 4. *Bonus attenzione:* nella `while` / `for` controlla sempre il verso di `<` e `>` per non saltare l'ultimo giro.

---

## 7. La regola dei 3 giri

- [ ] **Giro 1:** Copia i blocchi `if/else`, `while` e `for` in un file `.cpp` e falli girare.
- [ ] **Giro 2:** Scrivi un programma che chiede un numero e dice se è pari (`% 2 == 0`) o dispari, poi stampa il conto alla rovescia da 5 a 1.
- [ ] **Giro 3:** Scrivi da zero un `for` con `&&` o `||` senza guardare gli appunti.

---
[← Capitolo 2](/C--_Per_adhd_dsa/cap-2.html) | [Indice](/C--_Per_adhd_dsa/)