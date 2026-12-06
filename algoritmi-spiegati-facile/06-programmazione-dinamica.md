# Capitolo 9: Programmazione Dinamica (Dynamic Programming)

Riferimento completo basato su *Grokking Algorithms* (*Algoritmi spiegati in modo semplice*) di **Aditya Bhargava**.  
Include la logica delle griglie, il confronto operativo con gli algoritmi greedy, criteri pratici per scegliere l'approccio giusto, esempi svolti passo-passo, casi d'uso reali e implementazioni pronte in Python.

---

## 1. Cos'è la Programmazione Dinamica?

La **Programmazione Dinamica (DP)** è una tecnica di risoluzione dei problemi che consiste nello spezzare un problema complesso in **sottoproblemi più piccoli e indipendenti**, risolverli una sola volta e **memorizzare i risultati** in una tabella (griglia) per riutilizzarli e costruire la **soluzione globalmente ottima**.

### Le 3 regole fondamentali di ogni griglia DP
1. **Ogni cella rappresenta un sottoproblema:** Riempire la griglia significa risolvere progressivamente versioni in miniatura del problema originale.
2. **Sottoproblemi indipendenti:** La DP funziona *solo* quando i sottoproblemi non dipendono l'uno dall'altro (es. aggiungere un oggetto nello zaino non cambia il valore o il peso degli altri oggetti).
3. **Nessuna formula magica universale:** Ogni problema richiede di progettare la propria griglia (cosa mettere sulle righe, cosa sulle colonne e quale formula applicare in ogni cella).

---

## 2. Algoritmi Greedy vs. Programmazione Dinamica

Entrambi i paradigmi affrontano problemi di ottimizzazione (massimizzare un valore o minimizzare un costo), ma operano con filosofie opposte.

| Criterio | Algoritmi Greedy (Cap. 8) | Programmazione Dinamica (Cap. 9) |
| :--- | :--- | :--- |
| **Strategia** | Sceglie l'**ottimo locale** (*qui e ora*) in base a una regola fissa. | Esplora tutte le combinazioni tramite sottoproblemi per garantire l'**ottimo globale**. |
| **Reversibilità** | **Irreversibile:** una volta scelto un elemento, non lo scarta più. | **Reversibile:** può scartare elementi scelti nelle righe precedenti se una nuova combinazione rende di più. |
| **Memoria** | Minima (tiene traccia solo dello stato corrente). | Richiede una **tabella/griglia** per salvare i risultati intermedi ($O(\text{righe} \times \text{colonne})$). |
| **Garanzia di ottimo** | **No** (spesso dà un'ottima approssimazione, tranne in casi specifici come Dijkstra). | **Sì** (garantisce sempre il risultato esatto). |
| **Velocità** | Molto elevata (spesso $O(n \log n)$ o $O(n^2)$). | Più lenta e costosa in RAM rispetto al greedy, ma infinitamente più veloce della forza bruta ($O(2^n)$). |

### Come capire quale ti serve: 3 Test Pratici

1. **Il test del "Tetris" (Vincolo di capacità / incastrabilità):**
   * Hai un contenitore finito (ore della giornata, chili nello zaino, spazio in un furgone) e gli elementi **non sono divisibili** (non puoi prendere "mezza attrazione" o "mezzo laptop").
   * Prendere un elemento grande rischia di lasciare "buchi" vuoti che due elementi medi avrebbero riempito meglio $\rightarrow$ **Serve la Programmazione Dinamica**.
   * *Eccezione:* Se gli oggetti sono divisibili (es. sacchi di riso o polvere d'oro al kg), basta un **Greedy** (prendi prima ciò che vale di più al kg).

2. **Il test del pentimento ("Posso cambiare idea?"):**
   * Se per ottenere il risultato migliore devi poter tornare sui tuoi passi, scartare una scelta fatta in precedenza e ricombinare gli elementi da zero $\rightarrow$ **Serve la Programmazione Dinamica**.
   * Se ogni scelta localizzata non compromette il futuro (es. incastrare più riunioni possibili in una sala prendendo sempre quella che finisce prima) $\rightarrow$ **Basta un Greedy**.

3. **Il test dell'esplosione combinatoria (Problemi NP-completi):**
   * Se il vincolo è numerico, discreto e contenuto (es. 2 giorni divisi in blocchi da mezz'ora = 4 colonne), la griglia DP è piccola e trova la **soluzione esatta**.
   * Se il problema esplode su decine di variabili senza una griglia compatta possibile (es. il commesso viaggiatore su 100 città), la DP diventa impraticabile e si ripiega su un **Greedy di approssimazione**.

---

## 3. Esempio Pratico 1: Il Problema dello Zaino (Itinerario di Londra)

**Scenario:** Hai **2 giorni** a disposizione a Londra e vuoi massimizzare il punteggio delle attrazioni visitate, incastrando i tempi senza sforare il budget.

* **Westminster Abbey (W):** `0.5 giorni` — `7 punti`
* **Globe Theater (G):** `0.5 giorni` — `6 punti`
* **National Gallery (N):** `1.0 giorno` — `9 punti`
* **British Museum (B):** `2.0 giorni` — `9 punti`
* **St. Paul's Cathedral (S):** `0.5 giorni` — `8 punti`

### Formula della cella `(riga i, colonna j)`
In ogni casella metti a gara due opzioni e scegli il valore massimo:

$$\text{cella}[i][j] = \max \Big( \underbrace{\text{cella}[i-1][j]}_{\text{Non prendo l'attrazione attuale}}, \quad \underbrace{\text{valore}_i + \text{cella}[i-1][j - \text{tempo}_i]}_{\text{Prendo l'attrazione + tempo che avanza}} \Big)$$

*(Nota: se $\text{tempo}_i > j$, l'attrazione non entra nella colonna attuale, quindi copi direttamente $\text{cella}[i-1][j]$).*

### Griglia Svolta

| Attrazione (Tempo, Punti) | `0.5 gg` | `1.0 gg` | `1.5 gg` | `2.0 gg` |
| :--- | :---: | :---: | :---: | :---: |
| **1. Westminster** (`0.5g`, `7pt`) | `7 (W)` | `7 (W)` | `7 (W)` | `7 (W)` |
| **2. Globe Theater** (`0.5g`, `6pt`) | `7 (W)` | `13 (WG)` | `13 (WG)` | `13 (WG)` |
| **3. National Gallery** (`1.0g`, `9pt`) | `7 (W)` | `13 (WG)` | `16 (WN)` | `22 (WGN)` |
| **4. British Museum** (`2.0g`, `9pt`) | `7 (W)` | `13 (WG)` | `16 (WN)` | `22 (WGN)` |
| **5. St. Paul's** (`0.5g`, `8pt`) | `8 (S)` | `15 (WS)` | `21 (WGS)` | **`24 (WNS)`** |

* **Risultato ottimale (in basso a destra):** **`24 punti`**, visitando **Westminster (`0.5g`) + National Gallery (`1.0g`) + St. Paul's (`0.5g`)**.
* Nota come alla riga 5 la griglia abbia scartato il *Globe Theater* (`WGN = 22`) per fare spazio a *St. Paul's* (`WNS = 24`).

### Codice Python: Zaino 0/1 con ricostruzione degli elementi

```python
def knapsack_dp(items: list[tuple[str, int, int]], capacity: int) -> tuple[int, list[str]]:
    """
    items: lista di tuple (nome, peso_intero, valore)
    capacity: capacità massima dello zaino (espressa nella stessa unità intera del peso)
    """
    n = len(items)
    # Griglia (n + 1) x (capacity + 1) inizializzata a 0
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        name, weight, value = items[i - 1]
        for w in range(1, capacity + 1):
            if weight <= w:
                # Confronto: lascio l'oggetto vs prendo l'oggetto + miglior valore nello spazio residuo
                dp[i][w] = max(dp[i - 1][w], value + dp[i - 1][w - weight])
            else:
                dp[i][w] = dp[i - 1][w]

    # Ricostruzione a ritroso degli elementi scelti
    chosen = []
    w = capacity
    for i in range(n, 0, -1):
        if dp[i][w] != dp[i - 1][w]:
            name, weight, _ = items[i - 1]
            chosen.append(name)
            w -= weight

    chosen.reverse()
    return dp[n][capacity], chosen


# Esempio Londra (tempi espressi in unità da 0.5 giorni: 2.0 giorni = 4 unità)
attrazioni = [
    ("Westminster Abbey", 1, 7),
    ("Globe Theater", 1, 6),
    ("National Gallery", 2, 9),
    ("British Museum", 4, 9),
    ("St. Paul's Cathedral", 1, 8),
]

punteggio_max, tappe = knapsack_dp(attrazioni, capacity=4)
print(f"Punteggio massimo: {punteggio_max} -> Tappe: {tappe}")
# Output: Punteggio massimo: 24 -> Tappe: ['Westminster Abbey', 'National Gallery', "St. Paul's Cathedral"]
```

---

## 4. Esempio Pratico 2: Confronto tra Stringhe (Sottostringa vs. Sottosequenza)

La programmazione dinamica è lo strumento standard per misurare la somiglianza tra due stringhe. Esistono due varianti molto simili che differiscono per **una sola regola**:

### Variante A: Sottostringa Comune Più Lunga (*Longest Common Substring*)
Cerca la sequenza **consecutiva (ininterrotta)** più lunga di caratteri identici (es. tra `BLUES` e `CLUES` $\rightarrow$ `"LUES"`, lunghezza `4`).

* **Lettere uguali:** `cella[i-1][j-1] + 1` (diagonale alto-sinistra + 1)
* **Lettere diverse:** **`0`** (il conteggio consecutivo si spezza e riparte da zero)
* **Dove si legge la risposta:** È il **numero massimo presente in tutta la griglia** (non necessariamente in basso a destra).

| | **B** | **L** | **U** | **E** | **S** |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **C** | 0 | 0 | 0 | 0 | 0 |
| **L** | 0 | **1** | 0 | 0 | 0 |
| **U** | 0 | 0 | **2** | 0 | 0 |
| **E** | 0 | 0 | 0 | **3** | 0 |
| **S** | 0 | 0 | 0 | 0 | **4** |

### Variante B: Sottosequenza Comune Più Lunga (*Longest Common Subsequence - LCS*)
Cerca il numero massimo di caratteri in comune nello stesso ordine relativo, **anche se non consecutivi** (es. tra `FOSH` e `FISH` $\rightarrow$ `F-S-H`, lunghezza `3`).

* **Lettere uguali:** `cella[i-1][j-1] + 1` (diagonale alto-sinistra + 1)
* **Lettere diverse:** **`max(cella[i-1][j], cella[i][j-1])`** (il valore più grande tra la cella **sopra** e quella a **sinistra**, per non perdere i progressi accumulati)
* **Dove si legge la risposta:** Sempre **nell'ultima casella in basso a destra**.

| Confronto `FOSH` vs `FISH` | **F** | **I** | **S** | **H** |
| :--- | :---: | :---: | :---: | :---: |
| **F** | **1** | 1 | 1 | 1 |
| **O** | 1 | 1 | 1 | 1 |
| **S** | 1 | 1 | **2** | 2 |
| **H** | 1 | 1 | 2 | **3** |

### Codice Python: Sottostringa vs. Sottosequenza

```python
def longest_common_substring(s1: str, s2: str) -> tuple[int, str]:
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    max_len = 0
    end_idx = 0

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
                if dp[i][j] > max_len:
                    max_len = dp[i][j]
                    end_idx = i
            else:
                dp[i][j] = 0

    return max_len, s1[end_idx - max_len : end_idx]


def longest_common_subsequence(s1: str, s2: str) -> int:
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    return dp[m][n]


print(longest_common_substring("BLUES", "CLUES"))   # (4, 'LUES')
print(longest_common_substring("FOSH", "FISH"))     # (2, 'SH')
print(longest_common_subsequence("FOSH", "FISH"))   # 3 ('F', 'S', 'H')
```

---

## 5. Casi d'Uso Reali della Programmazione Dinamica

1. **Sistemi di controllo versione (`git diff`):** Utilizzano varianti della *Longest Common Subsequence (LCS)* per confrontare due versioni di un file e individuare il numero minimo di righe aggiunte o rimosse.
2. **Correttori ortografici e motori di ricerca (*Distanza di Levenshtein*):** Calcolano il numero minimo di operazioni (inserimento, cancellazione, sostituzione di un carattere) per trasformare una parola digitata male nella parola corretta più vicina.
3. **Bioinformatica e genomica:** L'allineamento di sequenze di DNA, RNA e proteine per misurare la parentela evolutiva tra specie diverse si basa su algoritmi DP (come *Needleman-Wunsch* e *Smith-Waterman*).
4. **Sistemi di impaginazione e videoscrittura:** Algoritmi come quello di TeX/LaTeX usano la programmazione dinamica per decidere dove andare a capo in un paragrafo minimizzando gli spazi bianchi irregolari su tutte le righe contemporaneamente (invece di andare a capo in modo "greedy" riga per riga).
5. **Routing di rete e cammini minimi con pesi negativi:** L'algoritmo di **Bellman-Ford** applica la programmazione dinamica per trovare i percorsi più brevi su grafi in cui Dijkstra fallisce.

---

## 6. Riepilogo Lampo

* La programmazione dinamica è utile quando devi **ottimizzare un risultato rispetto a un vincolo** (tempo, spazio, peso, budget).
* Funziona **solo** quando il problema può essere diviso in **sottoproblemi discreti e indipendenti** tra loro.
* Ogni soluzione DP usa una **griglia**: i valori delle celle rappresentano i risultati intermedi da combinare.
* Se non riesci a costruire una griglia perché i sottoproblemi si influenzano a vicenda, oppure se gli elementi sono liberamente frazionabili, la programmazione dinamica non è lo strumento adatto.
