# Capitolo 6: Grafi e Ricerca in Ampiezza (BFS)

Guida completa al Capitolo 6 di *Grokking Algorithms* (Aditya Bhargava): teoria dei grafi, meccanica della Ricerca in Ampiezza (*Breadth-First Search*), code FIFO, ordinamento topologico, esercizi svolti passo-passo e implementazioni in Python.

---

## 1. Teoria: Cos'è un Grafo?

Un **grafo** è una struttura dati astratta che modella un insieme di connessioni o relazioni tra oggetti. A differenza dei grafici cartesiani, non ha assi $X$ e $Y$, ma è composto esclusivamente da due elementi:

* **Nodi (o Vertici, $V$):** Gli elementi o le entità della rete (persone, città, pagine web, attività).
* **Archi (o Spigoli, $E$):** I collegamenti che uniscono due nodi. Due nodi collegati direttamente da un arco si dicono **vicini**.

### Tipologie fondamentali di grafi

| Tipo di Grafo | Caratteristiche | Esempio reale |
| :--- | :--- | :--- |
| **Grafo Orientato (*Directed*)** | Gli archi hanno una direzione precisa (frecce: $A \to B$). La relazione vale solo in un senso. | Follower su X/Instagram, dipendenze tra attività, flussi di traffico a senso unico. |
| **Grafo Non Orientato (*Undirected*)** | Gli archi non hanno frecce ($A - B$). La relazione è simmetrica e bidirezionale. | Amicizie reciproche su Facebook, collegamenti ferroviari bidirezionali. |
| **Grafo Pesato / Non Pesato** | Nel Capitolo 6 tutti gli archi hanno lo stesso "costo" (1 salto). I grafi con pesi diversi sugli archi si affrontano con l'algoritmo di Dijkstra (Cap. 7). | Numero di fermate della metro (non pesato) vs minuti di percorrenza (pesato). |
| **Albero (*Tree*)** | Un caso speciale di grafo connesso e aciclico in cui gli archi puntano sempre verso il basso senza mai tornare indietro. | Alberi genealogici, gerarchia delle cartelle nel file system. |

> **Regola chiave:** Tutti gli alberi sono grafi, ma non tutti i grafi sono alberi.

---

## 2. La Ricerca in Ampiezza (BFS — *Breadth-First Search*)

La **Ricerca in Ampiezza (BFS)** è un algoritmo che opera sui grafi e risponde a due domande fondamentali:
1. **Esiste un percorso** dal nodo $A$ al nodo $B$? (Raggiungibilità)
2. **Qual è il percorso più breve** (inteso come minor numero di salti/archi) dal nodo $A$ al nodo $B$?

### Come funziona: l'esplorazione a cerchi concentrici

La BFS non si lancia in profondità lungo un singolo ramo, ma esplora il grafo per livelli di distanza crescente dal nodo di partenza:
1. Controlla prima tutti i **vicini diretti** (distanza 1 salto).
2. Solo dopo aver controllato tutti i nodi a distanza 1, controlla i **vicini dei vicini** (distanza 2 salti).
3. Prosegue a distanza 3, 4, ecc., finché non trova il nodo obiettivo o esaurisce tutti i nodi raggiungibili.

### Perché serve una Coda (FIFO) e una lista dei visitati

Per garantire che i nodi a distanza 1 vengano sempre controllati prima di quelli a distanza 2, la BFS usa una **Coda (*Queue* — FIFO: *First In, First Out*)**:
* Quando esplori un nodo, aggiungi tutti i suoi vicini **in fondo** alla coda.
* Estrai sempre il prossimo nodo da controllare **dall'inizio** della coda.

Inoltre, per evitare **cicli infiniti** (se $A$ punta a $B$ e $B$ punta di nuovo ad $A$) e controlli ridondanti, devi mantenere un insieme (`set`) dei **nodi già controllati** (*visited*): prima di ispezionare un nodo estratto dalla coda, verifichi che non sia già stato visitato.

### Complessità Computazionale (Big O)

* **Tempo di esecuzione:** **$O(V + E)$**, dove $V$ è il numero di vertici/nodi (ogni nodo viene inserito ed estratto dalla coda al massimo una volta: $O(V)$) ed $E$ è il numero di archi (ogni collegamento viene seguito una volta per trovare i vicini: $O(E)$).
* **Spazio in memoria:** **$O(V)$** per mantenere la coda e l'insieme dei nodi già visitati.

---

## 3. Ordinamento Topologico (*Topological Sort*)

Quando un grafo orientato rappresenta **dipendenze** o **prerequisiti** (es. un piano di studi, la compilazione di moduli software, una routine mattutina), l'**ordinamento topologico** permette di trasformare il grafo in una **lista lineare valida** in cui ogni attività compare solo dopo che tutti i suoi prerequisiti sono stati completati.

### Come si legge un grafo delle dipendenze
Se una freccia va da $A$ verso $B$ ($A \to B$) nel modello di Bhargava significa: *"$A$ dipende da $B$"* (cioè **$B$ è un prerequisito di $A$** e deve venire prima di $A$ nella lista).

### Metodo pratico di risoluzione ("Il mazzo delle azioni sbloccate")
1. Individua tutti i nodi che **non hanno frecce in uscita** (nessun prerequisito mancante). Questi formano il "mazzo" dei nodi sbloccati.
2. Scegli **uno qualsiasi** dei nodi sbloccati, inseriscilo nella tua lista e cancellalo dal grafo insieme alle frecce che puntavano verso di lui.
3. Cancellando quel nodo, si sbloccheranno nuovi nodi che ora non hanno più prerequisiti.
4. Ripeti fino a esaurire tutti i nodi.

> **Nota importante:** L'ordinamento topologico **non è unico**. Se ci sono più rami paralleli indipendenti, puoi alternarli nell'ordine che preferisci purché ogni singolo ramo rispetti le proprie frecce interne.

---

## 4. Esercizi Svolti Passo-Passo

### Esercizio 1: Trovare il percorso più breve (BFS)
**Problema:** Dato il seguente grafo orientato di collegamenti tra città, trova il numero minimo di tratte per andare da **Cab** a **Bat**:
* `Cab` $\to$ `Car`, `Cat`
* `Car` $\to$ `Cat`, `Bar`
* `Cat` $\to$ `Mat`, `Bat`
* `Bar` $\to$ `Bat`
* `Mat` $\to$ `Bat`

**Svolgimento passo-passo:**
1. **Inizializzazione:**
   * Coda iniziale con i vicini di `Cab`: `["Car", "Cat"]` (distanza 1).
   * Visitati: `{"Cab"}`.
2. **Passo 1:** Estraggo `"Car"` (distanza 1). Non è `"Bat"`. Aggiungo i suoi vicini in fondo alla coda e segno `"Car"` come visitato.
   * Coda: `["Cat", "Cat", "Bar"]` (nota: `"Cat"` è ancora a distanza 1, `"Bar"` è a distanza 2).
   * Visitati: `{"Cab", "Car"}`.
3. **Passo 2:** Estraggo `"Cat"` (distanza 1). Non è `"Bat"`. Aggiungo i suoi vicini (`"Mat"`, `"Bat"`) in fondo alla coda e segno `"Cat"` come visitato.
   * Coda: `["Cat", "Bar", "Mat", "Bat"]`.
   * Visitati: `{"Cab", "Car", "Cat"}`.
4. **Passo 3:** Estraggo il secondo `"Cat"`. È già in `visitati` $\to$ lo salto.
5. **Passo 4:** Estraggo `"Bar"` (distanza 2). Non è `"Bat"`. Aggiungo `"Bat"` in coda.
6. **Passo 5:** Estraggo `"Mat"` (distanza 2). Non è `"Bat"`. Aggiungo `"Bat"` in coda.
7. **Passo 6:** Estraggo `"Bat"` (distanza 2) $\to$ **Obiettivo trovato!**

**Risultato:** Il percorso più breve richiede **2 tratte**: `Cab` $\to$ `Cat` $\to$ `Bat`.

---

### Esercizio 2: Ordinamento Topologico (La routine mattutina — Fig. 6.36)
**Problema:** Crea una lista valida per il grafo delle attività mattutine dove la freccia $X \to Y$ indica che $X$ dipende da $Y$:
* `Sveglia` (nessuna freccia in uscita)
* `Esercizi` $\to$ `Sveglia`
* `Doccia` $\to$ `Esercizi`
* `Vestirsi` $\to$ `Doccia`
* `Lavare i denti` $\to$ `Sveglia`
* `Colazione` $\to$ `Lavare i denti`
* `Preparare pranzo` $\to$ `Sveglia`

**Svolgimento passo-passo:**
1. **Turno 1:** L'unico nodo senza prerequisiti è `Sveglia`.
   * *Lista:* `[Sveglia]`
   * *Sbloccati ora:* `Esercizi`, `Lavare i denti`, `Preparare pranzo`.
2. **Turno 2:** Scelgo `Esercizi` dal mazzo degli sbloccati.
   * *Lista:* `[Sveglia, Esercizi]`
   * *Sbloccati ora:* `Doccia` (appena liberato), `Lavare i denti`, `Preparare pranzo`.
3. **Turno 3:** Scelgo `Doccia`.
   * *Lista:* `[Sveglia, Esercizi, Doccia]`
   * *Sbloccati ora:* `Vestirsi` (appena liberato), `Lavare i denti`, `Preparare pranzo`.
4. **Turno 4:** Posso pescare uno qualsiasi tra i tre sbloccati (non devono essere collegati tra loro). Ad esempio pesco `Lavare i denti`.
   * *Lista:* `[Sveglia, Esercizi, Doccia, Lavare i denti]`
   * *Sbloccati ora:* `Vestirsi`, `Colazione` (appena liberato), `Preparare pranzo`.
5. **Turni 5–7:** Completo gli ultimi tre nodi sbloccati nell'ordine desiderato, ad esempio `Vestirsi`, `Preparare pranzo`, `Colazione`.

**Due esempi di liste valide (entrambe corrette):**
* **Soluzione A (ramo per ramo):** `Sveglia` $\to$ `Esercizi` $\to$ `Doccia` $\to$ `Vestirsi` $\to$ `Lavare i denti` $\to$ `Colazione` $\to$ `Preparare pranzo`
* **Soluzione B (alternando i rami):** `Sveglia` $\to$ `Esercizi` $\to$ `Doccia` $\to$ `Lavare i denti` $\to$ `Vestirsi` $\to$ `Preparare pranzo` $\to$ `Colazione`

---

### Esercizio 3: Riconoscere un Albero (Esercizio 6.5)
**Problema:** Come distingui se un grafo orientato è anche un **albero**?
* **Regola:** Un albero non ha mai archi che puntano verso l'alto (nessun figlio può puntare a un genitore o a un antenato) e non ha cicli.
* Se un nodo ha **due genitori** che convergono su di lui formando un rombo/ciclo (es. $A \to B$, $A \to C$, $B \to D$, $C \to D$), è un **grafo aciclico orientato (DAG)**, ma **non** è un albero.

---

## 5. Implementazione Completa in Python

In Python un grafo si rappresenta combinando una **Tabella Hash (`dict`)** e gli **Array (`list`)**, mentre la coda della BFS si implementa con `collections.deque` (lista doppiamente concatenata con estrazione $O(1)$).

### A. Ricerca in Ampiezza (BFS) — Trovare il venditore di mango (o il nodo target)

```python
from collections import deque

# 1. Rappresentazione del grafo tramite Tabella Hash (dict)
grafo = {
    "tu": ["alice", "bob", "claire"],
    "bob": ["anuj", "peggy"],
    "alice": ["peggy"],
    "claire": ["thom", "jonny"],
    "anuj": [],
    "peggy": [],
    "thom": [],
    "jonny": []
}

def e_venditore_di_mango(nome: str) -> bool:
    # Condizione di esempio: il nome termina con la lettera 'm'
    return nome.endswith("m")

def ricerca_bfs(nodo_partenza: str) -> bool:
    # Coda FIFO inizializzata con i vicini diretti del nodo di partenza
    coda_ricerca = deque()
    coda_ricerca += grafo[nodo_partenza]
    
    # Set per tracciare i nodi già controllati ed evitare cicli infiniti
    controllati = set()

    while coda_ricerca:
        # Estrae il primo elemento inserito (FIFO) in O(1)
        persona = coda_ricerca.popleft()
        
        if persona not in controllati:
            if e_venditore_di_mango(persona):
                print(f"{persona} è un venditore di mango!")
                return True
            else:
                # Accoda i vicini in fondo alla coda e segna come controllato
                coda_ricerca += grafo[persona]
                controllati.add(persona)
                
    print("Nessun venditore trovato.")
    return False

# Esecuzione
ricerca_bfs("tu")
```

### B. Ricerca in Ampiezza con ricostruzione del percorso più breve

```python
from collections import deque

def percorso_piu_breve(grafo: dict, inizio: str, obiettivo: str) -> list | None:
    # Ogni elemento della coda contiene l'intero percorso percorso fino a quel nodo
    coda = deque([[inizio]])
    visitati = {inizio}

    while coda:
        percorso = coda.popleft()
        nodo_attuale = percorso[-1]

        if nodo_attuale == obiettivo:
            return percorso

        for vicino in grafo.get(nodo_attuale, []):
            if vicino not in visitati:
                visitati.add(vicino)
                nuovo_percorso = list(percorso)
                nuovo_percorso.append(vicino)
                coda.append(nuovo_percorso)

    return None

# Test sull'esercizio Cab -> Bat
rete_citta = {
    "Cab": ["Car", "Cat"],
    "Car": ["Cat", "Bar"],
    "Cat": ["Mat", "Bat"],
    "Bar": ["Bat"],
    "Mat": ["Bat"],
    "Bat": []
}

print(percorso_piu_breve(rete_citta, "Cab", "Bat"))
# Output: ['Cab', 'Cat', 'Bat']
```

### C. Ordinamento Topologico (Algoritmo di Kahn)

```python
from collections import deque

def ordinamento_topologico(prerequisiti: dict) -> list:
    """
    prerequisiti: dizionario {nodo: [lista_di_prerequisiti]}
    Esempio: {"doccia": ["esercizi"]} significa che 'esercizi' va fatto prima di 'doccia'.
    """
    # Calcola quante dipendenze ha ogni nodo (grado di ingresso) e costruisce i successori
    num_prerequisiti = {nodo: len(deps) for nodo, deps in prerequisiti.items()}
    sblocca = {nodo: [] for nodo in prerequisiti}
    
    for nodo, deps in prerequisiti.items():
        for dep in deps:
            sblocca[dep].append(nodo)

    # Inserisce nella coda tutti i nodi inizialmente sbloccati (0 prerequisiti)
    coda_sbloccati = deque([nodo for nodo, count in num_prerequisiti.items() if count == 0])
    lista_ordinata = []

    while coda_sbloccati:
        corrente = coda_sbloccati.popleft()
        lista_ordinata.append(corrente)

        # Riduce di 1 i prerequisiti mancanti per tutti i nodi collegati
        for successivo in sblocca[corrente]:
            num_prerequisiti[successivo] -= 1
            if num_prerequisiti[successivo] == 0:
                coda_sbloccati.append(successivo)

    if len(lista_ordinata) != len(prerequisiti):
        raise ValueError("Il grafo contiene un ciclo: ordinamento topologico impossibile!")

    return lista_ordinata

# Test sulla routine mattutina
routine = {
    "Sveglia": [],
    "Esercizi": ["Sveglia"],
    "Doccia": ["Esercizi"],
    "Vestirsi": ["Doccia"],
    "Lavare i denti": ["Sveglia"],
    "Colazione": ["Lavare i denti"],
    "Preparare pranzo": ["Sveglia"]
}

print(ordinamento_topologico(routine))
```
