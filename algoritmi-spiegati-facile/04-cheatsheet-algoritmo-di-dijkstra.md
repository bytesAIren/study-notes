# Cheatsheet: L'Algoritmo di Dijkstra

Guida operativa completa al Capitolo 7 di *Grokking Algorithms* (Aditya Bhargava): funzionamento su grafi pesati, tabelle dei costi e dei genitori, esempi svolti passo-passo, analisi di pro, contro, limiti e implementazioni in Python.

---

## 1. Cos'è e a cosa serve

L'**Algoritmo di Dijkstra** calcola il **percorso a costo minimo** (più breve o più economico) da un nodo di partenza (*Start*) a tutti gli altri nodi raggiungibili in un **grafo orientato e pesato**.

* **Differenza rispetto alla BFS (Cap. 6):** La Ricerca in Ampiezza conta solo il *numero di salti* (tratta tutti gli archi come se avessero costo 1). Dijkstra somma invece i **pesi** assegnati a ciascun arco (minuti, chilometri, costi in euro, latenza di rete).
* **Logica Greedy (Golosa):** A ogni passaggio, l'algoritmo sceglie il nodo non ancora elaborato con il **costo cumulativo più basso** conosciuto fino a quel momento e verifica se, passando da lì, può ridurre il costo per raggiungere i suoi vicini (*rilassamento degli archi*).

---

## 2. I 4 Passaggi Fondamentali dell'Algoritmo

Per eseguire Dijkstra servono tre strutture dati (in Python implementate tramite **Tabelle Hash / `dict`**):
1. **`grafo`:** mappa ogni nodo ai suoi vicini e al relativo peso dell'arco.
2. **`costi`:** memorizza il costo minimo attuale per arrivare da *Start* a ciascun nodo (inizialmente $\infty$ per tutti i nodi non collegati direttamente a *Start*).
3. **`genitori`:** memorizza il nodo precedente lungo il percorso più economico (serve per ricostruire la strada a ritroso alla fine).

**Procedura ciclica:**
1. **Trova il nodo più economico:** Tra i nodi non ancora elaborati, seleziona quello con il valore più basso nella tabella `costi`.
2. **Aggiorna i vicini (*Edge Relaxation*):** Per ogni vicino di quel nodo, calcola `nuovo_costo = costo_nodo_attuale + peso_arco`. Se `nuovo_costo < costi[vicino]`, aggiorna `costi[vicino]` e imposta `genitori[vicino] = nodo_attuale`.
3. **Segna come elaborato:** Aggiungi il nodo corrente all'insieme `elaborati` (non verrà più rivisitato).
4. **Ripeti:** Torna al punto 1 finché tutti i nodi raggiungibili non sono stati elaborati.

---

## 3. Esempio Svolto Passo-Passo

**Problema:** Trova il percorso più veloce da **Inizio** a **Fine** nel seguente grafo orientato e pesato:
* `Inizio` $\to$ `A` (peso **6**), `Inizio` $\to$ `B` (peso **2**)
* `B` $\to$ `A` (peso **3**), `B` $\to$ `Fine` (peso **5**)
* `A` $\to$ `Fine` (peso **1**)

### Stato Iniziale (t = 0)
Partiamo da `Inizio` e popoliamo le tabelle con i suoi vicini diretti:

| Nodo | Costo da `Inizio` | Genitore | Elaborato? |
| :--- | :---: | :---: | :---: |
| **A** | 6 | `Inizio` | No |
| **B** | **2** | `Inizio` | No |
| **Fine** | $\infty$ | `None` | No |

### Iterazione 1: Scelgo il nodo più economico (`B`, costo 2)
* Vicini di `B`:
  * **Verso `A`:** $2 + 3 = 5$. Poiché $5 < 6$ (costo precedente di `A`), aggiorno `costi["A"] = 5` e `genitori["A"] = "B"`.
  * **Verso `Fine`:** $2 + 5 = 7$. Poiché $7 < \infty$, aggiorno `costi["Fine"] = 7` e `genitori["Fine"] = "B"`.
* Segno **`B`** come elaborato.

| Nodo | Costo da `Inizio` | Genitore | Elaborato? |
| :--- | :---: | :---: | :---: |
| **A** | **5** *(aggiornato)* | **`B`** | No |
| **B** | 2 | `Inizio` | **Sì** |
| **Fine** | 7 *(aggiornato)* | `B` | No |

### Iterazione 2: Scelgo il nodo più economico tra i restanti (`A`, costo 5)
* Vicini di `A`:
  * **Verso `Fine`:** $5 + 1 = 6$. Poiché $6 < 7$ (costo precedente di `Fine`), aggiorno `costi["Fine"] = 6` e `genitori["Fine"] = "A"`.
* Segno **`A`** come elaborato.

| Nodo | Costo da `Inizio` | Genitore | Elaborato? |
| :--- | :---: | :---: | :---: |
| **A** | 5 | `B` | **Sì** |
| **B** | 2 | `Inizio` | **Sì** |
| **Fine** | **6** *(aggiornato)* | **`A`** | No |

### Iterazione 3: Elaboro `Fine` (nessun arco in uscita) e ricostruisco il percorso
Risalgo la tabella `genitori` partendo da `Fine`:
`Fine` $\leftarrow$ `A` $\leftarrow$ `B` $\leftarrow$ `Inizio`

**Risultato finale:** Il percorso più breve è **`Inizio -> B -> A -> Fine`** con un costo totale di **6** (invece di 7 passando direttamente da `B` a `Fine` o 7 passando direttamente da `Inizio` a `A`).

---

## 4. Pro, Contro e Limiti Critici

### Pro
* **Garanzia di ottimalità:** Se tutti i pesi sono positivi ($\ge 0$), garantisce matematicamente di trovare il percorso assoluto a costo minimo.
* **Versatilità di modellazione:** Il "peso" non deve essere per forza una distanza fisica; può rappresentare tempo, consumo energetico, costo economico, probabilità di rischio o latenza di rete.
* **Efficienza su reti sparse (con Priority Queue):** Usando una coda di priorità (*Min-Heap*), scala molto bene anche su reti con centinaia di migliaia di nodi.

### Contro
* **Esplorazione "cieca" (a raggiera):** A differenza dell'algoritmo **A\*** (*A-star*), Dijkstra non sa in quale direzione geografica si trovi la destinazione; esplora in tutte le direzioni attorno al punto di partenza finché non la incontra.
* **Consumo di memoria:** Richiede di mantenere in RAM le tabelle dei costi, dei genitori e dei nodi visitati per l'intero grafo esplorato.
* **Complessità quadratica nella versione base:** Senza una coda di priorità, cercare ogni volta il nodo con costo minimo scansionando tutta la tabella costa $O(V^2)$.

### Limiti: Quando Dijkstra Smette di Funzionare
1. **Pesi Negativi (Limite Assoluto):** Dijkstra assume che aggiungere un arco faccia sempre aumentare (o restare uguale) il costo totale. Se esiste un arco con peso negativo (es. un rimborso o un guadagno lungo una tratta), l'algoritmo può scegliere un nodo già chiuso pensando sia definitivo, mancando una scorciatoia successiva che ridurrebbe il costo.
   * *Soluzione alternativa:* **Algoritmo di Bellman-Ford** (più lento, $O(V \cdot E)$, ma gestisce pesi negativi e rileva cicli negativi).
2. **Cicli a Peso Negativo:** Se un ciclo ha somma dei pesi $< 0$, qualsiasi algoritmo di percorso minimo entrerebbe in un loop infinito continuando a girare nel ciclo per abbassare il costo all'infinito.
3. **Grafi Non Pesati:** Se tutti gli archi hanno peso identico (es. 1), usare Dijkstra è inutile sovraccarico computazionale: la **BFS** trova lo stesso risultato in tempo lineare $O(V + E)$.

---

## 5. Complessità Computazionale (Big O)

| Implementazione | Complessità Temporale | Quando usarla |
| :--- | :---: | :--- |
| **Versione didattica (Tabelle Hash / Array)** | $O(V^2)$ | Grafi piccoli o molto densi (quasi tutti i nodi collegati tra loro). |
| **Versione ottimizzata (`heapq` / Min-Heap)** | **$O((V + E) \log V)$** | Grafi reali grandi e sparsi (mappe stradali, reti IP/OSPF, telecomunicazioni). |

*(Dove $V$ = numero di nodi/vertici ed $E$ = numero di archi).*

---

## 6. Casi d'Uso Reali

1. **Navigatori GPS e Mappe (Google Maps, Waze):** Calcolo del percorso più rapido combinando distanza e velocità media/traffico in tempo reale (spesso combinato con A\* o Contraction Hierarchies).
2. **Routing di Rete Internet (Protocollo OSPF):** I router usano Dijkstra (*Shortest Path First*) per calcolare le tabelle di instradamento dei pacchetti IP sulla base della larghezza di banda e della latenza dei collegamenti.
3. **Logistica e Supply Chain:** Ottimizzazione delle rotte di spedizione e dei costi di trasporto multimodale (gomma, rotaia, nave).
4. **Telecomunicazioni:** Instradamento di chiamate e flussi dati sulle dorsali in fibra ottica minimizzando i ritardi.

---

## 7. Snippet di Codice in Python

### A. Implementazione Didattica (Fedelissima al Capitolo 7 di *Grokking Algorithms*)

Usa tre tabelle hash (`dict`) ed è ideale per comprendere la meccanica interna passo-passo:

```python
import math

# 1. Definizione del grafo pesato tramite Tabelle Hash annidate
grafo = {
    "Inizio": {"A": 6, "B": 2},
    "A": {"Fine": 1},
    "B": {"A": 3, "Fine": 5},
    "Fine": {}
}

# 2. Tabella dei costi iniziali
costi = {
    "A": 6,
    "B": 2,
    "Fine": math.inf
}

# 3. Tabella dei genitori per ricostruire il percorso
genitori = {
    "A": "Inizio",
    "B": "Inizio",
    "Fine": None
}

elaborati = set()

def trova_nodo_piu_economico(costi: dict, elaborati: set) -> str | None:
    costo_minimo = math.inf
    nodo_piu_economico = None
    for nodo, costo in costi.items():
        if costo < costo_minimo and nodo not in elaborati:
            costo_minimo = costo
            nodo_piu_economico = nodo
    return nodo_piu_economico

# Ciclo principale di Dijkstra
nodo = trova_nodo_piu_economico(costi, elaborati)
while nodo is not None:
    costo_attuale = costi[nodo]
    vicini = grafo[nodo]
    
    for vicino, peso_arco in vicini.items():
        nuovo_costo = costo_attuale + peso_arco
        # Rilassamento dell'arco: se troviamo una strada più economica, aggiorniamo
        if nuovo_costo < costi[vicino]:
            costi[vicino] = nuovo_costo
            genitori[vicino] = nodo
            
    elaborati.add(nodo)
    nodo = trova_nodo_piu_economico(costi, elaborati)

# Ricostruzione del percorso ottimale a ritroso
percorso = []
curr = "Fine"
while curr is not None:
    percorso.append(curr)
    curr = genitori.get(curr)
percorso.reverse()

print(f"Costo minimo: {costi['Fine']}")          # Output: 6
print(f"Percorso ottimale: {' -> '.join(percorso)}") # Output: Inizio -> B -> A -> Fine
```

### B. Implementazione Professionale Ottimizzata con `heapq` ($O((V + E) \log V)$)

Versione pronta per la produzione che usa una **Coda di Priorità (*Min-Heap*)** per estrarre istantaneamente il nodo più economico senza scansionare l'intero dizionario ogni volta:

```python
import heapq
import math

def dijkstra_ottimizzato(grafo: dict, inizio: str, fine: str) -> tuple[float, list]:
    # Coda di priorità contenente tuple: (costo_cumulativo, nodo_attuale)
    coda_priorita = [(0, inizio)]
    costi = {nodo: math.inf for nodo in grafo}
    costi[inizio] = 0
    genitori = {inizio: None}
    elaborati = set()

    while coda_priorita:
        costo_attuale, nodo_attuale = heapq.heappop(coda_priorita)

        if nodo_attuale in elaborati:
            continue
        elaborati.add(nodo_attuale)

        # Interruzione anticipata: appena estraiamo 'fine', il suo costo è definitivo
        if nodo_attuale == fine:
            break

        for vicino, peso in grafo[nodo_attuale].items():
            if vicino in elaborati:
                continue
            nuovo_costo = costo_attuale + peso
            if nuovo_costo < costi[vicino]:
                costi[vicino] = nuovo_costo
                genitori[vicino] = nodo_attuale
                heapq.heappush(coda_priorita, (nuovo_costo, vicino))

    # Ricostruzione percorso
    if costi[fine] == math.inf:
        return math.inf, []

    percorso = []
    curr = fine
    while curr is not None:
        percorso.append(curr)
        curr = genitori[curr]
    percorso.reverse()

    return costi[fine], percorso

# Esecuzione su grafo di esempio
rete = {
    "Inizio": {"A": 6, "B": 2},
    "A": {"Fine": 1},
    "B": {"A": 3, "Fine": 5},
    "Fine": {}
}

costo, strada = dijkstra_ottimizzato(rete, "Inizio", "Fine")
print(f"Costo: {costo} | Percorso: {strada}")
# Output: Costo: 6 | Percorso: ['Inizio', 'B', 'A', 'Fine']
```