# ⚡ Quicksort: Paradigma Divide et Impera, Implementazione e Complessità

* **Dominio:** Algoritmi e Strutture Dati (Sorting Algorithms, Divide et Impera)
* **Complessità Temporale:** Caso medio/migliore $O(n \log n)$ | Caso peggiore $O(n^2)$
* **Scopo:** Guida tecnica completa al funzionamento dell'algoritmo **Quicksort**, dal meccanismo ricorsivo di partizionamento all'implementazione in Python, fino all'analisi dettagliata della complessità computazionale e dei vantaggi pratici rispetto ad algoritmi alternativi come *Selection Sort* e *Merge Sort*.

## 1. Il Meccanismo: Paradigma Divide et Impera

Il **Quicksort** è uno degli algoritmi di ordinamento più efficienti e diffusi, basato sul paradigma **Divide et Impera** (*Divide and Conquer*). A differenza di approcci più lenti come il *Selection Sort* (che scansiona ripetutamente l'intera lista impiegando un tempo quadratico $O(n^2)$), il Quicksort riduce progressivamente la dimensione del problema a ogni chiamata ricorsiva.

Per strutturare correttamente un algoritmo *Divide et Impera* sono necessari due elementi fondamentali:

1. **Caso Base:** La condizione di arresto in cui il problema è talmente semplice da essere risolto immediatamente senza ulteriore ricorsione.
2. **Caso Ricorsivo:** La regola che scompone un problema complesso in sotto-problemi più piccoli della stessa natura, avvicinandosi al caso base.

### Regole di Ordinamento del Quicksort

* **Caso Base:** Un array vuoto (`[]`) oppure composto da un solo elemento (`[7]`) è già ordinato per definizione. Non richiede alcuna operazione e viene restituito invariato.
* **Caso Ricorsivo (Partizionamento):** Per un array contenente $2$ o più elementi, l'algoritmo esegue tre passaggi:
  1. **Selezione del Pivot:** Sceglie un elemento dell'array come perno (*pivot*).
  2. **Partizionamento (*Partitioning*):** Suddivide tutti gli altri elementi in due sotto-array:
     * `minori`: elementi minori o uguali al pivot ($\le \text{pivot}$).
     * `maggiori`: elementi strettamente maggiori del pivot ($> \text{pivot}$).
  3. **Ricorsione e Concatenazione:** Invoca ricorsivamente `quicksort` su entrambi i sotto-array e concatena i risultati nell'ordine:
     $$\text{quicksort}(\text{minori}) + [\text{pivot}] + \text{quicksort}(\text{maggiori})$$

```
┌────────────────────────────────────────────────────────────────────────┐
│               SCHEMA DEL PARTIZIONAMENTO (DIVIDE ET IMPERA)            │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│                      [ 33, 10, (15), 7 ]                               │
│                             Pivot = 15                                 │
│                       /                    \                           │
│                      ▼                      ▼                          │
│               [ 10, 7 ]                  [ 33 ]                        │
│              (<= Pivot)                 (> Pivot)                      │
└────────────────────────────────────────────────────────────────────────┘
```

## 2. Implementazione in Python e Tracciamento Passo-Passo

Di seguito è riportata un'implementazione chiara e idiomatica in Python che utilizza la scelta casuale del pivot per ottimizzare le prestazioni:

```python
import random

def quicksort(array):
    # CASO BASE: array di 0 o 1 elementi è già ordinato
    if len(array) < 2:
        return array

    # CASO RICORSIVO
    else:
        # Scelta casuale del pivot per neutralizzare il caso peggiore
        pivot_index = random.randrange(len(array))
        pivot = array[pivot_index]

        # Rimozione del pivot per evitare di confrontarlo con se stesso
        resto = array[:pivot_index] + array[pivot_index + 1:]

        # Partizionamento in due sotto-array
        minori = [i for i in resto if i <= pivot]
        maggiori = [i for i in resto if i > pivot]

        # Chiamata ricorsiva e concatenazione
        return quicksort(minori) + [pivot] + quicksort(maggiori)
```

### Tracciamento dell'Esecuzione su `[33, 10, 15, 7]`

Supponiamo di eseguire `quicksort([33, 10, 15, 7])` e di estrarre casualmente `15` come primo pivot:

* **Livello 1 (`Pivot = 15`):**
  * L'array viene diviso in `minori = [10, 7]` e `maggiori = [33]`.
* **Livello 2:**
  * Ramo destro `[33]`: ha lunghezza $1 \rightarrow$ **Caso Base**, restituisce `[33]`.
  * Ramo sinistro `[10, 7]`: sceglie come pivot `10` $\rightarrow$ divide in `minori = [7]` e `maggiori = []`.
* **Livello 3:**
  * `[7]` e `[]` hanno lunghezza $\le 1 \rightarrow$ **Casi Base**, restituiscono rispettivamente `[7]` e `[]`.
* **Risalita del Call Stack (Concatenazione):**
  1. `[7] + [10] + []` viene ricomposto in `[7, 10]`.
  2. `[7, 10] + [15] + [33]` produce l'array finale ordinato: **`[7, 10, 15, 33]`**.

## 3. Analisi della Complessità Asintotica (Big O)

La velocità di esecuzione del Quicksort dipende da come il pivot suddivide l'array ad ogni passaggio. La complessità temporale totale si ottiene moltiplicando:

$$\text{Complessità Totale} = (\text{Altezza del Call Stack}) \times (\text{Lavoro svolto per ogni livello})$$

| Scenario | Condizione di Partizionamento | Altezza dello Stack | Lavoro per Livello | Complessità Totale |
| :--- | :--- | :---: | :---: | :---: |
| **Caso Migliore / Medio** | Il pivot divide l'array approssimativamente a metà ad ogni passaggio ricorsivo. | $O(\log n)$ | $O(n)$ | **$O(n \log n)$** |
| **Caso Peggiore** | Il pivot selezionato è sistematicamente l'elemento minimo o massimo (es. array già ordinato con pivot fisso al primo elemento). | $O(n)$ | $O(n)$ | **$O(n^2)$** |

### Perché il lavoro per livello è sempre $O(n)$?

Anche se l'array viene frammentato in sotto-array via via più piccoli scendendo nell'albero della ricorsione, in ciascun singolo "piano" orizzontale del *Call Stack* **la somma complessiva degli elementi confrontati con i rispettivi pivot resta sempre pari a $n$**. Pertanto, ogni livello richiede esattamente $O(n)$ operazioni di confronto.

## 4. Perché il Quicksort è lo Standard nella Pratica

Nonostante nel caso peggiore teorico raggiunga $O(n^2)$, il Quicksort è l'algoritmo di riferimento nella maggior parte delle librerie standard per due ragioni fondamentali:

1. **Il Pivot Casuale Neutralizza il Caso Peggiore:**
   Selezionando il pivot in modo randomico ad ogni chiamata ricorsiva, la probabilità di pescare sistematicamente l'elemento estremo (minimo o massimo) a ogni singolo livello diventa statisticamente trascurabile. Di conseguenza, l'algoritmo garantisce nella pratica prestazioni da caso medio pari a $O(n \log n)$.
2. **Vantaggio della Costante Multiplicativa $c$ rispetto al Merge Sort:**
   Esistono altri algoritmi (come il *Merge Sort*) che garantiscono $O(n \log n)$ anche nel caso peggiore. Tuttavia, nella pratica il Quicksort risulta generalmente più veloce perché possiede una **costante di tempo nascosta $c$ inferiore**: nelle implementazioni *in-place*, opera direttamente sulle porzioni di memoria esistenti tramite scambi di puntatori/indici, evitando l'overhead dovuto all'allocazione continua e alla copia di nuovi array ausiliari per fondere i dati.