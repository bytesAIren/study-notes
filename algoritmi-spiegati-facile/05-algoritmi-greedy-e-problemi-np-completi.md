# Capitolo 8: Algoritmi Greedy e Problemi NP-Completi

Guida operativa completa al Capitolo 8 di *Grokking Algorithms* (Aditya Bhargava): strategia avida (*Greedy*), quando garantisce la soluzione esatta e quando fallisce, algoritmi di approssimazione, teoria e riconoscimento dei problemi NP-completi e implementazioni in Python.

---

## 1. Cosa sono gli Algoritmi Greedy (Avidi)?

Un **algoritmo greedy** (avido/goloso) è una strategia risolutiva molto semplice ed intuitiva: **a ogni singolo passaggio sceglie la mossa localmente ottimale**, cioè l'opzione che appare migliore *in quel preciso momento*, nella speranza di arrivare alla fine con una soluzione globalmente ottimale.

* **Caratteristica chiave:** È "miope" e non torna mai indietro sulle proprie decisioni. Non simula le conseguenze future a lungo termine e non esplora tutte le combinazioni possibili.
* **Vantaggi principali:** Sono facilissimi da progettare, semplici da scrivere in codice e **velocissimi** nell'esecuzione.

---

## 2. Quando funzionano (Soluzione Esatta) vs Quando falliscono

### A. Quando funzionano perfettamente (Ottimo Locale = Ottimo Globale)
* **Programmare le lezioni (*Interval Scheduling*):** Hai un'aula e una lista di lezioni con orari di inizio e fine che si sovrappongono. Vuoi far entrare il maggior numero possibile di lezioni.
  * *Regola greedy:* Scegli la lezione che **finisce prima** di tutte; poi scegli la successiva compatibile che **finisce prima**, e così via.
  * *Risultato:* **Soluzione ottimale garantita** in tempo $O(n \log n)$.
* **Algoritmo di Dijkstra (Cap. 7):** Sceglie a ogni passo il nodo non ancora elaborato con il costo cumulativo minore. Finché i pesi non sono negativi, garantisce il percorso minimo assoluto.
* **Albero di ricopertura minimo (Kruskal / Prim):** Collegare tutti i punti di una rete (es. cavi in fibra) spendendo il minimo possibile.

### B. Quando falliscono (Trappola dell'Ottimo Locale)
* **Il Problema dello Zaino (*Knapsack Problem*) / Il camion dei mobili / L'itinerario di viaggio:**
  Hai uno zaino da $35\text{ kg}$ (o 7 giorni di vacanza) e oggetti con pesi e valori diversi:
  * Stereo: $3000\text{ €}$ ($30\text{ kg}$)
  * Laptop: $2000\text{ €}$ ($20\text{ kg}$)
  * Chitarra: $1500\text{ €}$ ($15\text{ kg}$)
  * *Scelta greedy:* Prendi subito lo stereo ($3000\text{ €}$). Ti restano $5\text{ kg}$ inutilizzabili $\to$ **Totale: $3000\text{ €}$**.
  * *Soluzione ottimale:* Prendi Laptop + Chitarra ($20 + 15 = 35\text{ kg}$) $\to$ **Totale: $3500\text{ €}$**.
  * *Lezione:* L'algoritmo greedy non dà la soluzione perfetta, ma ti dà una soluzione **"abbastanza buona"** in una frazione di secondo.

---

## 3. Algoritmi di Approssimazione e il Problema della Copertura

Quando un problema richiede troppo tempo per essere risolto in modo esatto, non si cerca più la perfezione: si usa un **algoritmo di approssimazione**.

Un algoritmo di approssimazione si valuta in base a due criteri:
1. **Quanto è veloce.**
2. **Quanto si avvicina alla soluzione ottimale.**

### Il Problema della Copertura degli Insiemi (*Set Covering Problem*)
**Scenario:** Hai aperto un programma radiofonico e vuoi raggiungere tutti gli ascoltatori di **8 stati** (`mt`, `wa`, `or`, `id`, `nv`, `ut`, `ca`, `az`). Ogni stazione radio copre un certo sottoinsieme di stati e costa denaro. Vuoi selezionare il **minor numero possibile di stazioni** che coprano tutti gli 8 stati.

* **Metodo esatto (Forza Bruta):** Devi generare ogni possibile sottoinsieme di stazioni ($2^n$ combinazioni) e scegliere il più piccolo che copre tutti gli stati.
  * Complessità: **$O(2^n)$** (esponenziale). Con 100 stazioni richiederebbe $4 \times 10^{21}$ anni.
* **Metodo di approssimazione (Strategia Greedy):**
  1. Scegli la stazione che copre il **maggior numero di stati non ancora coperti** (anche se copre già qualche stato già raggiunto).
  2. Ripeti finché tutti gli stati non sono coperti.
  * Complessità: **$O(n^2)$** (polinomiale). Con 100 stazioni impiega meno di 17 minuti (o millisecondi su CPU moderne).

---

## 4. Cosa sono i Problemi NP-Completi?

I **problemi NP-completi** (*Non-deterministic Polynomial-time complete*) sono una classe di problemi celebri nell'informatica per cui **non esiste alcun algoritmo veloce (polinomiale) conosciuto** in grado di trovare la soluzione esatta.

### Le 3 caratteristiche fondamentali
1. **Esplosione combinatoria:** Al crescere dell'input $n$, il numero di combinazioni cresce in modo **esponenziale** ($O(2^n)$) o **fattoriale** ($O(n!)$).
2. **Facili da verificare, difficili da risolvere:** Trovare la risposta richiede tempi astronomici, ma se qualcuno ti dà una risposta già pronta, verificare che sia valida è rapidissimo.
3. **Tutti collegati tra loro:** Se un giorno qualcuno trovasse un algoritmo rapido per risolvere *anche uno solo* dei problemi NP-completi, risolverebbe automaticamente *tutti* gli altri (dimostrando $P = NP$).

### Esempi classici di problemi NP-Completi
* **Problema del Commesso Viaggiatore (*Traveling Salesperson Problem* — TSP):** Trovare il percorso più breve che visita $N$ città esattamente una volta. Per $N$ città esistono $N!$ percorsi possibili (es. 5 città = 120 percorsi; 10 città = 3.628.800 percorsi).
  * *Approssimazione greedy:* Parti da una città a caso e vai ogni volta nella città non ancora visitata più vicina (*Nearest Neighbor*).
* **Copertura degli insiemi (*Set Covering*):** Scegliere il minimo numero di gruppi per coprire tutti gli elementi.
* **Problema dello Zaino (*Knapsack Problem*):** Massimizzare il valore entro un limite di capacità.
* **Ricerca della Cricca massima (*Clique Problem*):** Trovare il gruppo più numeroso di persone in cui tutti conoscono tutti.
* **Colorazione dei grafi (*Graph Coloring*):** Colorare una mappa geografica col minor numero di colori senza che due regioni confinanti abbiano lo stesso colore.

---

## 5. Checklist: Come riconoscere un problema NP-Completo?

Quando ti trovi davanti a un problema nuovo, usa questi **5 indizi pratici** per capire se è NP-completo (e quindi se conviene usare subito un algoritmo greedy di approssimazione):

1. **Funziona con pochi elementi, ma esplode con tanti:** L'algoritmo è veloce con 5–10 elementi ma diventa inutilizzabile con 30–50.
2. **Devi calcolare *"ogni versione possibile"*:** La soluzione richiede di generare tutte le combinazioni o permutazioni e non riesci a spezzare il problema in sottoproblemi indipendenti (a differenza di *Divide et Impera*).
3. **Riguarda una sequenza:** Devi trovare l'ordine ottimale di una serie di elementi (es. la sequenza delle città del commesso viaggiatore o delle case di un postino).
4. **Riguarda un insieme:** Devi selezionare il sottoinsieme migliore da un gruppo più grande (es. stazioni radio, cricca di amici).
5. **Puoi riformularlo come un problema già noto:** Se cambiando i nomi agli oggetti (es. "case" al posto di "città", "giorni" al posto di "chilogrammi") ottieni il *Commesso Viaggiatore* o la *Copertura degli Insiemi*, allora **è sicuramente NP-completo**.

---

## 6. Snippet di Codice in Python

### A. Algoritmo di Approssimazione per la Copertura degli Insiemi (Stazioni Radio)

In Python gli **insiemi (`set`)** rendono questo algoritmo estremamente pulito grazie alle operazioni matematiche di intersezione (`&`) e differenza (`-`).

```python
# 1. Insieme degli stati da coprire
stati_da_coprire = {"mt", "wa", "or", "id", "nv", "ut", "ca", "az"}

# 2. Dizionario delle stazioni e degli stati coperti da ciascuna
stazioni = {
    "kone": {"id", "nv", "ut"},
    "ktwo": {"wa", "id", "mt"},
    "kthree": {"or", "nv", "ca"},
    "kfour": {"nv", "ut"},
    "kfive": {"ca", "az"}
}

stazioni_finali = set()

# Continua finché restano stati da coprire
while stati_da_coprire:
    stazione_migliore = None
    stati_coperti_migliori = set()

    # Scelta Greedy: cerca la stazione che copre più stati NON ancora coperti
    for stazione, stati_della_stazione in stazioni.items():
        # Intersezione (&): trova gli stati in comune tra quelli mancanti e quelli della stazione
        coperti = stati_da_coprire & stati_della_stazione
        if len(coperti) > len(stati_coperti_migliori):
            stazione_migliore = stazione
            stati_coperti_migliori = coperti

    # Differenza (-): rimuove gli stati appena coperti da quelli mancanti
    stati_da_coprire -= stati_coperti_migliori
    stazioni_finali.add(stazione_migliore)

print(f"Stazioni selezionate: {stazioni_finali}")
# Output tipico: {'kone', 'ktwo', 'kthree', 'kfive'} (4 stazioni su 5)
```

### B. Strategia Greedy Esatta: Programmazione delle Lezioni (*Interval Scheduling*)

```python
def programma_lezioni_greedy(lezioni: list[tuple[str, float, float]]) -> list[tuple[str, float, float]]:
    """
    lezioni: lista di tuple (nome_materia, ora_inizio, ora_fine)
    """
    # 1. Ordina tutte le lezioni in base all'orario di FINE crescente
    lezioni_ordinate = sorted(lezioni, key=lambda x: x[2])
    
    programma = []
    fine_ultima_lezione = 0.0

    for materia, inizio, fine in lezioni_ordinate:
        # 2. Scegli la prima lezione disponibile che inizia dopo la fine della precedente
        if inizio >= fine_ultima_lezione:
            programma.append((materia, inizio, fine))
            fine_ultima_lezione = fine

    return programma

# Test con le lezioni del Capitolo 8
elenco_lezioni = [
    ("Arte", 9.0, 10.0),
    ("Inglese", 9.5, 10.5),
    ("Matematica", 10.0, 11.0),
    ("Informatica", 10.5, 11.5),
    ("Musica", 11.0, 12.0)
]

scelte = programma_lezioni_greedy(elenco_lezioni)
for materia, inizio, fine in scelte:
    print(f"{materia}: {inizio} - {fine}")
# Output: Arte (9.0-10.0), Matematica (10.0-11.0), Musica (11.0-12.0)
```

### C. Approssimazione Greedy per il Commesso Viaggiatore (*Nearest Neighbor*)

```python
def commesso_viaggiatore_greedy(distanze: dict, partenza: str) -> tuple[list[str], float]:
    """
    Approssimazione O(n^2): a ogni passo va nella città non ancora visitata più vicina.
    """
    non_visitate = set(distanze.keys()) - {partenza}
    percorso = [partenza]
    citta_attuale = partenza
    distanza_totale = 0

    while non_visitate:
        # Trova la città non visitata con la distanza minima dalla città attuale
        prossima_citta = min(non_visitate, key=lambda citta: distanze[citta_attuale][citta])
        distanza_totale += distanze[citta_attuale][prossima_citta]
        
        percorso.append(prossima_citta)
        non_visitate.remove(prossima_citta)
        citta_attuale = prossima_citta

    # Ritorno alla città di partenza
    distanza_totale += distanze[citta_attuale][partenza]
    percorso.append(partenza)

    return percorso, distanza_totale

# Esempio su 4 città
mappa_citta = {
    "Milano": {"Milano": 0, "Torino": 140, "Bologna": 215, "Venezia": 270},
    "Torino": {"Milano": 140, "Torino": 0, "Bologna": 330, "Venezia": 400},
    "Bologna": {"Milano": 215, "Torino": 330, "Bologna": 0, "Venezia": 155},
    "Venezia": {"Milano": 270, "Torino": 400, "Bologna": 155, "Venezia": 0}
}

itinerario, km = commesso_viaggiatore_greedy(mappa_citta, "Milano")
print(f"Itinerario: {' -> '.join(itinerario)} ({km} km)")
```