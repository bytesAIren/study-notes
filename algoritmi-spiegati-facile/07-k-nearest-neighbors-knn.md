# Capitolo 10: K-Nearest Neighbors (kNN — I $k$ Vicini Più Prossimi)

Riferimento completo basato su *Grokking Algorithms* (*Algoritmi spiegati in modo semplice*) di **Aditya Bhargava**.  
Include i due compiti fondamentali del kNN (**Classificazione** e **Regressione**), l'estrazione delle caratteristiche (*feature extraction*), le formule matematiche di distanza e similarità, esempi pratici svolti, casi d'uso reali, limiti e implementazioni in Python.

---

## 1. Cos'è l'algoritmo kNN?

Il **k-Nearest Neighbors (kNN)** è uno degli algoritmi fondamentali del **Machine Learning supervisionato**. Si basa su un'intuizione semplice: **elementi simili tendono a trovarsi vicini nello spazio delle caratteristiche**.

Quando devi valutare un nuovo dato sconosciuto, il kNN:
1. Calcola la distanza tra il nuovo dato e tutti i punti già noti nel dataset.
2. Seleziona i **$k$ punti più vicini** (*nearest neighbors*).
3. Usa quei $k$ vicini per prendere una decisione tramite **Classificazione** o **Regressione**.

> **Caratteristica chiave (*Lazy Learner*):** Il kNN non costruisce un modello matematico complesso in anticipo durante una fase di addestramento. Memorizza l'intero dataset e calcola le distanze solo al momento della previsione.

---

## 2. I Due Compiti Principali: Classificazione vs. Regressione

| Compito | Obiettivo | Come decide | Esempio dal libro |
| :--- | :--- | :--- | :--- |
| **Classificazione** | Assegnare il dato a una **categoria / classe** discreta. | **Voto di maggioranza** tra i $k$ vicini più prossimi. | Stabilire se un frutto sconosciuto è un'**arancia** o un **pompelmo** (in base a dimensione e intensità del rosso). |
| **Regressione** | Prevedere un **valore numerico** continuo. | **Media aritmetica** (o media pesata) dei valori dei $k$ vicini. | Prevedere quanti **filoni di pane** sfornare oggi in base a meteo, giorno della settimana e festività. |

---

## 3. Estrazione delle Caratteristiche (*Feature Extraction*)

Per misurare quanto due oggetti siano "vicini", devi prima tradurli in una **lista di numeri** (un vettore di coordinate). Questo processo si chiama **feature extraction**.

### Esempio Pratico 1: Il Sistema di Raccomandazione di Netflix
Supponiamo di rappresentare i gusti cinematografici di tre utenti su una scala da `1` a `5` attraverso 5 generi: `(Commedia, Azione, Drammatico, Horror, Romantico)`.

* **Priyanka:** `(3, 4, 4, 1, 4)`
* **Justin:** `(4, 3, 5, 1, 5)`
* **Morpheus:** `(2, 5, 1, 3, 1)`

Calcolando la distanza tra i vettori, emerge che **Priyanka e Justin** sono molto vicini tra loro: se a Justin piace un film d'azione o drammatico, l'algoritmo lo consiglierà a Priyanka.

### Regole d'oro per scegliere buone *Feature*
1. **Devono essere direttamente correlate all'obiettivo:** Per consigliare film, ha senso usare i voti dati ad altri film, non l'altezza o il colore preferito dell'utente.
2. **Devono essere prive di bias (distorsioni):** Se chiedi agli utenti di valutare solo film di nicchia o estremamente popolari, i dati saranno sbilanciati.
3. **Devono avere la stessa scala (*Normalizzazione*):** Se una feature va da `1` a `5` (voto) e un'altra va da `1` a `100.000` (incasso al botteghino), la seconda dominerà completamente il calcolo della distanza. Vanno normalizzate (es. tutte nell'intervallo `[0, 1]`).

---

## 4. Formule Matematiche di Distanza e Similarità

### 1. Distanza Euclidea (Formula di Pitagora in $N$ dimensioni)
È la distanza geometrica in linea d'aria tra due punti $A = (a_1, a_2, \dots, a_n)$ e $B = (b_1, b_2, \dots, b_n)$:

$$d(A, B) = \sqrt{(a_1 - b_1)^2 + (a_2 - b_2)^2 + \dots + (a_n - b_n)^2} = \sqrt{\sum_{i=1}^{n} (a_i - b_i)^2}$$

* **Esempio Priyanka vs. Justin:**
  $$d = \sqrt{(3-4)^2 + (4-3)^2 + (4-5)^2 + (1-1)^2 + (4-5)^2} = \sqrt{1 + 1 + 1 + 0 + 1} = \sqrt{4} = \mathbf{2}$$
* **Esempio Priyanka vs. Morpheus:**
  $$d = \sqrt{(3-2)^2 + (4-5)^2 + (4-1)^2 + (1-3)^2 + (4-1)^2} = \sqrt{1 + 1 + 9 + 4 + 9} = \sqrt{24} \approx \mathbf{4.9}$$

### 2. Similarità del Coseno (*Cosine Similarity*)
Usata spesso nei sistemi di raccomandazione e nell'analisi testuale al posto della distanza euclidea. Misura **l'angolo** tra due vettori anziché la distanza assoluta:

$$\text{cos}(\theta) = \frac{A \cdot B}{\|A\| \|B\|} = \frac{\sum_{i=1}^{n} a_i b_i}{\sqrt{\sum_{i=1}^{n} a_i^2} \cdot \sqrt{\sum_{i=1}^{n} b_i^2}}$$

* **Perché è utile:** Se l'utente A vota sempre in modo severo `(1, 2, 1)` e l'utente B vota in modo generoso `(3, 5, 3)`, hanno gli stessi gusti proporzionali. La distanza euclidea li vedrebbe lontani, mentre la similarità del coseno rileva che i loro vettori puntano nella **stessa direzione** (valore vicino a `1`).

### 3. Come scegliere il valore di $k$?
* Una regola empirica classica (citata nel libro) per un dataset di $N$ elementi è scegliere:
  $$k \approx \sqrt{N}$$
* **Nei problemi di classificazione binaria (2 classi):** Scegliere sempre un **numero dispari** (es. `k = 3`, `k = 5`, `k = 7`) per evitare pareggi durante il voto di maggioranza.
* **Troppo piccolo (`k = 1`):** Sensibile al rumore e ai dati anomali (*overfitting*).
* **Troppo grande (`k = N`):** Appiattisce le differenze locali e finisce per scegliere sempre la classe più numerosa nell'intero dataset (*underfitting*).

---

## 5. Esempio Pratico 2: Regressione (Previsione Filone di Pane)

Un panificio vuole stimare quanti filoni di pane vendere oggi. Le feature sono: `(Meteo da 1=pessimo a 5=ottimo, Weekend/Festivo 1=sì / 0=no, Partita in città 1=sì / 0=no)`.

Storico dei dati passati:
* **Giorno A:** `(5, 1, 0)` $\rightarrow$ `300` filoni
* **Giorno B:** `(3, 1, 1)` $\rightarrow$ `225` filoni
* **Giorno C:** `(1, 1, 0)` $\rightarrow$ `75` filoni
* **Giorno D:** `(4, 0, 1)` $\rightarrow$ `200` filoni
* **Giorno E:** `(4, 0, 0)` $\rightarrow$ `150` filoni
* **Giorno F:** `(2, 0, 0)` $\rightarrow$ `50` filoni

**Oggi:** Meteo `4`, Weekend `1`, Nessuna partita `0` $\rightarrow$ vettore **`(4, 1, 0)`**.

1. Calcolando le distanze euclidee da `(4, 1, 0)`:
   * **Giorno A `(5, 1, 0)`:** $d = \sqrt{(4-5)^2 + 0 + 0} = \mathbf{1.0}$ (`300` filoni)
   * **Giorno D `(4, 0, 1)`:** $d = \sqrt{0 + (1-0)^2 + (0-1)^2} = \sqrt{2} \approx \mathbf{1.41}$ (`200` filoni)
   * **Giorno E `(4, 0, 0)`:** $d = \sqrt{0 + (1-0)^2 + 0} = \mathbf{1.0}$ (`150` filoni)
   * **Giorno B `(3, 1, 1)`:** $d = \sqrt{(4-3)^2 + 0 + (0-1)^2} = \sqrt{2} \approx \mathbf{1.41}$ (`225` filoni)
2. Prendendo i **$k = 4$ vicini più prossimi** (`A, B, D, E`) e facendo la media:
   $$\text{Previsione} = \frac{300 + 225 + 200 + 150}{4} = \mathbf{218.75 \text{ filoni}}$$

---

## 6. Casi d'Uso Reali e Limiti del kNN

### Dove funziona molto bene
1. **Riconoscimento Ottico dei Caratteri (OCR):** Per riconoscere una cifra scritta a mano (es. dataset MNIST), l'immagine viene divisa in una griglia di pixel, ciascuno trasformato in un numero (intensità di grigio), e confrontata con migliaia di cifre già etichettate.
2. **Sistemi di Raccomandazione:** Suggerire prodotti, brani musicali o film confrontando i vettori di preferenze degli utenti.
3. **Rilevamento Anomalie e Cybersecurity:** Identificare traffico di rete insolito o accessi fraudolenti misurando la distanza di una sessione rispetto al cluster delle attività legittime (l'algoritmo *LOF — Local Outlier Factor* è un'estensione diretta del kNN).
4. **Filtri Antispam (introdotti nel Capitolo 10 insieme a *Naive Bayes*):** Classificare email come spam o legittime analizzando la frequenza di parole chiave sospette.

### Quando NON funziona (e perché)
* **Previsioni di Borsa / Mercati Finanziari:** È quasi impossibile estrarre feature deterministiche che catturino tutte le variabili psicologiche, geopolitiche e macroeconomiche che muovono i prezzi.
* **Dataset enormi o con troppe dimensioni (*Curse of Dimensionality*):** Poiché il kNN deve calcolare la distanza tra il nuovo punto e *tutti* i punti esistenti a ogni interrogazione, diventa lento su milioni di record e perde precisione quando le feature sono centinaia (nello spazio ad alte dimensioni tutti i punti tendono a risultare equidistanti).

---

## 7. Codice Python Pronto all'Uso

### Implementazione 1: Python Puro (Didattica — Classificazione e Regressione)

```python
import math
from collections import Counter


def euclidean_distance(v1: list[float], v2: list[float]) -> float:
    return math.sqrt(sum((a - b) ** 2 for a, b in zip(v1, v2)))


def knn_classify(dataset: list[tuple[list[float], str]], query: list[float], k: int = 3) -> str:
    """
    dataset: lista di tuple (vettore_feature, etichetta_classe)
    """
    distances = [
        (euclidean_distance(features, query), label)
        for features, label in dataset
    ]
    # Ordina dalla distanza minore alla maggiore e prende i primi k
    k_nearest = sorted(distances, key=lambda x: x[0])[:k]
    labels = [label for _, label in k_nearest]
    # Restituisce l'etichetta più frequente
    return Counter(labels).most_common(1)[0][0]


def knn_regress(dataset: list[tuple[list[float], float]], query: list[float], k: int = 4) -> float:
    """
    dataset: lista di tuple (vettore_feature, valore_numerico)
    """
    distances = [
        (euclidean_distance(features, query), value)
        for features, value in dataset
    ]
    k_nearest = sorted(distances, key=lambda x: x[0])[:k]
    return sum(val for _, val in k_nearest) / k


# Test Classificazione: Frutta (dimensione, rossore) -> Arancia vs Pompelmo
frutta = [
    ([1.0, 1.0], "Arancia"),
    ([1.2, 1.5], "Arancia"),
    ([1.5, 1.2], "Arancia"),
    ([3.0, 4.0], "Pompelmo"),
    ([3.5, 4.5], "Pompelmo"),
    ([4.0, 3.8], "Pompelmo"),
]
print("Frutto sconosciuto:", knn_classify(frutta, [3.2, 4.1], k=3))
# Output: Pompelmo

# Test Regressione: Panificio (meteo, weekend, partita) -> filoni venduti
storico_pane = [
    ([5, 1, 0], 300),
    ([3, 1, 1], 225),
    ([1, 1, 0], 75),
    ([4, 0, 1], 200),
    ([4, 0, 0], 150),
    ([2, 0, 0], 50),
]
print("Filoni previsti oggi:", knn_regress(storico_pane, [4, 1, 0], k=4))
# Output: 218.75
```

### Implementazione 2: Standard Professionale con `scikit-learn` (con Normalizzazione)

```python
from sklearn.preprocessing import StandardScaler
from sklearn.neighbors import KNeighborsClassifier
from sklearn.pipeline import make_pipeline

# Dataset: [dimensione_cm, intensita_rosso_1_10]
X_train = [
    [7.0, 2],
    [7.5, 3],
    [8.0, 2],
    [11.0, 8],
    [12.0, 9],
    [11.5, 7],
]
y_train = ["Arancia", "Arancia", "Arancia", "Pompelmo", "Pompelmo", "Pompelmo"]

# Pipeline: normalizza automaticamente le scale delle feature + applica kNN (k=3)
model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=3, metric="euclidean"))
model.fit(X_train, y_train)

nuovo_frutto = [[10.8, 8]]
print("Previsione:", model.predict(nuovo_frutto)[0])
print("Probabilità per classe:", dict(zip(model.classes_, model.predict_proba(nuovo_frutto)[0])))
```
