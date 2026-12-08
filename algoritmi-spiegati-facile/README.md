# 📚 Algoritmi Spiegati Facile (Grokking Algorithms) - Note di Studio

Questa cartella raccoglie le note, gli schemi concettuali e i cheatsheet realizzati durante lo studio del libro **"Algoritmi spiegati facile: Una guida illustrata per programmatori e curiosi"** (*Grokking Algorithms*) di **Aditya Y. Bhargava**.

---

## 🧭 Convenzione di Nomenclatura

I file sono organizzati e numerati progressivamente secondo lo standard:
```text
nn-titolo-esplicativo.md
```
* `nn`: indice numerico a due cifre (`01`, `02`, `03`, ...) che riflette l'ordine logico di studio e progressione dei temi affrontati nel testo.
* `titolo-esplicativo`: sintesi descrittiva in minuscolo con parole separate da trattini (`kebab-case`).

---

## 📑 Indice dei Contenuti

| File | Argomenti Principali | Riferimento Libro |
| :--- | :--- | :--- |
| [01-strutture-dati-array-liste-tabelle-hash.md](01-strutture-dati-array-liste-tabelle-hash.md) | **Array, Liste Concatenate e Tabelle Hash**<br>• Confronto Big O (lettura, ricerca, inserimento, eliminazione)<br>• Pro, contro e casi d'uso applicativi<br>• Matrice decisionale di scelta<br>• Implementazioni corrispondenti in Python (`list`, `collections.deque`, `dict`/`set`) | Capitoli 1–5 |
| [02-quicksort-divide-et-impera.md](02-quicksort-divide-et-impera.md) | **Quicksort e Paradigma Divide et Impera**<br>• Caso base e caso ricorsivo<br>• Meccanismo di partizionamento e scelta del pivot randomico<br>• Analisi della complessità asintotica ($O(n \log n)$ medio vs $O(n^2)$ peggiore)<br>• Costante moltiplicativa $c$ vs Merge Sort ed esecuzione passo-passo in Python | Capitolo 4 |
| [03-grafi-e-ricerca-in-ampiezza-bfs.md](03-grafi-e-ricerca-in-ampiezza-bfs.md) | **Grafi e Ricerca in Ampiezza (BFS)**<br>• Teoria dei grafi (nodi, archi, orientati/non orientati, alberi)<br>• Funzionamento della Breadth-First Search a livelli con coda FIFO (`deque`) e insieme dei visitati (`set`)<br>• Complessità temporale $O(V + E)$ e spaziale $O(V)$<br>• Ordinamento topologico per grafi di dipendenze ed esercizi svolti in Python | Capitolo 6 |
| [04-cheatsheet-algoritmo-di-dijkstra.md](04-cheatsheet-algoritmo-di-dijkstra.md) | **Algoritmo di Dijkstra**<br>• esempi svolti passo-passo<br>• Analisi di pro, contro e limiti<br>• Implementazioni complete in Python<br> | Capitolo 7 |
| [05-algoritmi-greedy-e-problemi-np-completi.md](05-algoritmi-greedy-e-problemi-np-completi.md) | **Algoritmi Greedy e Problemi NP-Completi**<br>• Strategia avida: ottimo locale vs ottimo globale<br>• Algoritmi di approssimazione (es. copertura insiemi)<br>• Riconoscimento e caratteristiche dei problemi NP-completi<br>• Implementazioni in Python | Capitolo 8 |
| [06-programmazione-dinamica.md](06-programmazione-dinamica.md) | **Programmazione Dinamica (Dynamic Programming)**<br>• Logica delle griglie e sottoproblemi indipendenti<br>• Confronto operativo Greedy vs DP (3 test pratici)<br>• Problema dello Zaino 0/1 (Itinerario di Londra) con codice Python<br>• Confronto stringhe: Longest Common Substring vs Longest Common Subsequence | Capitolo 9 |
| [07-k-nearest-neighbors-knn.md](07-k-nearest-neighbors-knn.md) | **K-Nearest Neighbors (kNN)**<br>• Classificazione vs Regressione e Feature Extraction<br>• Distanza Euclidea, Similarità del Coseno e scelta di $k$<br>• Esempi svolti (Netflix, Panificio), casi d'uso, limiti e codice Python | Capitolo 10 |
| [08-10-algoritmi-da-approfondire.md](08-10-algoritmi-da-approfondire.md) | **Prossimi Passi: 10 Algoritmi Avanzati da Approfondire**<br>• Panoramica architettonica (Alberi, Indici invertiti, FFT, MapReduce, Programmazione lineare)<br>• Strutture dati probabilistiche (Filtri di Bloom e HyperLogLog)<br>• Crittografia e similarity hashing (`SHA-256`, Diffie-Hellman, LSH) con snippet in Python<br>• Mappa di orientamento per percorsi di specializzazione (Cybersecurity, ML/AI, Backend, Big Data) | Capitolo 11 |


---

## 🎯 Obiettivo degli Appunti

Fornire una consultazione rapida ("cheatsheet" e guide pratiche) che unisca l'intuito visuale del testo originale di Bhargava con implementazioni idiomatiche e analisi prestazionali applicabili allo sviluppo software reale.
