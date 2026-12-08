# Capitolo 11: Prossimi Passi — Mappa di Orientamento sugli Algoritmi Avanzati

Riferimento conclusivo basato su *Grokking Algorithms* (*Algoritmi spiegati in modo semplice*) di **Aditya Bhargava**.  
Questo documento non è un manuale di implementazione, ma una **mappa architettonica**: serve a identificare rapidamente quale strumento algoritmico esiste per risolvere uno specifico collo di bottiglia e dove approfondire in base al proprio percorso.

---

## 1. Panoramica dei 10 Argomenti del Capitolo

| # | Algoritmo / Struttura | Problema che risolve | Idea chiave / Compromesso (*Trade-off*) |
| :--- | :--- | :--- | :--- |
| **1** | **Alberi (*Trees*)** (BST, B-Tree, AVL, Rosso-Neri) | Ricerca, inserimento e cancellazione veloci su dati ordinati senza dover spostare blocchi di memoria come negli array. | Mantiene tempi $O(\log n)$ bilanciando i rami; i **B-Tree** sono la struttura portante di quasi tutti i database relazionali. |
| **2** | **Indici Invertiti (*Inverted Indexes*)** | Trovare istantaneamente tutti i documenti o le pagine web che contengono una certa parola chiave. | Una tabella hash che mappa ogni parola alla lista dei documenti in cui compare (motore base di Elasticsearch e dei motori di ricerca). |
| **3** | **Trasformata di Fourier (*FFT*)** | Scomporre un segnale complesso (audio, immagine, onda radio) nelle singole frequenze che lo compongono. | Fondamentale per compressione (MP3, JPEG), riconoscimento vocale, analisi spettrale e telecomunicazioni. |
| **4** | **Algoritmi Paralleli** | Velocizzare calcoli pesanti distribuendoli su più core CPU/GPU contemporaneamente. | Il guadagno non è mai lineare a causa dell'*overhead* (tempo perso per coordinare i thread e bilanciare il carico). |
| **5** | **MapReduce** | Elaborare terabyte di dati distribuiti su centinaia di server in parallelo. | Divide il lavoro in due fasi: **Map** (trasforma/filtra i dati sui singoli nodi) e **Reduce** (aggrega i risultati parziali). |
| **6** | **Filtri di Bloom e HyperLogLog** | Rispondere a domande su dataset enormi usando pochissima RAM. | **Strutture probabilistiche:** sacrificano la certezza al 100% (ammettono falsi positivi o un piccolo margine d'errore) in cambio di memoria minima. |
| **7** | **Algoritmi SHA** (es. `SHA-256`) | Verificare l'integrità dei file, archiviare password in sicurezza e creare firme digitali. | **Funzione unidirezionale:** facile da calcolare, impossibile da invertire; anche un singolo bit cambiato stravolge l'hash (*effetti valanga*). |
| **8** | **Hashing Sensibile alla Posizione (*LSH*)** | Trovare elementi *simili* (non identici) in grandi dataset (es. immagini duplicate, plagio, ricerca vettoriale). | Opposto di SHA: mentre SHA produce hash diversissimi per input quasi identici, LSH assegna **lo stesso hash a input simili**. |
| **9** | **Scambio di chiavi Diffie-Hellman** | Concordare una chiave segreta condivisa su un canale pubblico intercettato, senza essersi mai scambiati nulla prima. | Sfrutta la difficoltà del logaritmo discreto per creare un segreto comune partendo da numeri pubblici e due segreti privati. |
| **10** | **Programmazione Lineare** | Massimizzare un profitto o minimizzare un costo rispettando molteplici vincoli contemporaneamente. | Usa l'**algoritmo del Simplesso**; generalizza molti problemi visti nel libro (inclusi alcuni problemi su grafi e allocazione risorse). |

---

## 2. Focus Pratico con Snippet Python

### A. Hashing Crittografico (`SHA-256`) e Verifica di Integrità
A differenza delle tabelle hash viste nel Capitolo 5 (progettate per distribuire chiavi in memoria), gli algoritmi **SHA** (*Secure Hash Algorithm*) sono progettati per resistere alle collisioni e alla manomissione.

```python
import hashlib

def calcola_sha256(testo: str) -> str:
    return hashlib.sha256(testo.encode("utf-8")).hexdigest()

msg_originale = "Bonifico di 100 EUR a Alice"
msg_alterato  = "Bonifico di 100 EUR a alice"  # Cambia solo una minuscola

print("Originale:", calcola_sha256(msg_originale))
print("Alterato: ", calcola_sha256(msg_alterato))
# I due digest sono completamente diversi (effetto valanga)
```

### B. Scambio di Chiavi Diffie-Hellman (Simulazione Didattica)
Mostra come Alice e Bob ottengano lo stesso identico segreto condiviso trasmettendo solo valori pubblici su una rete non sicura.

```python
# Parametri pubblici (noti anche a un eventuale intercettatore)
p = 23  # Numero primo (nella realtà ha migliaia di bit)
g = 5   # Generatore

# 1. Segreti privati (mai trasmessi in rete)
segreto_alice = 6
segreto_bob = 15

# 2. Calcolo delle chiavi pubbliche da scambiare: (g ^ segreto) mod p
pubblica_alice = pow(g, segreto_alice, p)  # Inviata a Bob
pubblica_bob = pow(g, segreto_bob, p)      # Inviata ad Alice

# 3. Calcolo del segreto condiviso: (pubblica_altro ^ proprio_segreto) mod p
chiave_condivisa_alice = pow(pubblica_bob, segreto_alice, p)
chiave_condivisa_bob = pow(pubblica_alice, segreto_bob, p)

assert chiave_condivisa_alice == chiave_condivisa_bob
print(f"Chiave segreta condivisa ottenuta da entrambi: {chiave_condivisa_alice}")
```

### C. Filtro di Bloom (Intuizione in Python)
Ideale per controllare rapidamente se un URL malevolo o una password compromessa sia presente in una blacklist enorme prima di interrogare il disco o il database.

```python
import hashlib

class SimpleBloomFilter:
    def __init__(self, size: int = 100):
        self.size = size
        self.bit_array = [0] * size

    def _hashes(self, item: str) -> list[int]:
        h1 = int(hashlib.md5(item.encode()).hexdigest(), 16) % self.size
        h2 = int(hashlib.sha1(item.encode()).hexdigest(), 16) % self.size
        return [h1, h2]

    def add(self, item: str) -> None:
        for idx in self._hashes(item):
            self.bit_array[idx] = 1

    def might_contain(self, item: str) -> bool:
        # Se almeno un bit è 0, l'elemento NON è sicuramente presente (zero falsi negativi)
        return all(self.bit_array[idx] == 1 for idx in self._hashes(item))

bf = SimpleBloomFilter(size=50)
bf.add("dominio-malevolo.test")

print("Presente 'dominio-malevolo.test'?", bf.might_contain("dominio-malevolo.test"))  # True
print("Presente 'sito-sicuro.it'?", bf.might_contain("sito-sicuro.it"))                # False (o raro falso positivo)
```

---

## 3. Dove Andare Ora: Mappa di Approfondimento per Area di Interesse

A seconda dell'ambito su cui vuoi specializzarti, ecco quali concetti di questo libro riprendere e quali nuovi algoritmi studiare subito dopo.

### 1. Cybersecurity & Crittografia
* **Dal libro:** Algoritmi `SHA`, Scambio di chiavi `Diffie-Hellman`, Funzioni Hash, Operazioni Bitwise (`XOR`).
* **Prossimi passi da studiare:**
  * **Crittografia Asimmetrica:** **RSA** (basato sulla fattorizzazione di numeri primi) ed **ECC** (*Elliptic Curve Cryptography*, variante moderna e più compatta usata in TLS 1.3 e WireGuard).
  * **Crittografia Simmetrica:** **AES-GCM** e **ChaCha20-Poly1305** (come viene usata la chiave concordata con Diffie-Hellman per cifrare i dati reali).
  * **Derivazione delle password (KDF):** Perché `SHA-256` puro *non* basta per le password (serve lentezza intenzionale) e come funzionano **Argon2id**, **bcrypt** e **PBKDF2** con il *Salt*.
  * **Crittografia Post-Quantistica (PQC):** Cenni agli algoritmi basati sui reticoli (*Lattices*, come **ML-KEM / Kyber**) che sostituiranno RSA e Diffie-Hellman contro i computer quantistici.

### 2. Machine Learning, AI & Data Science
* **Dal libro:** `k-Nearest Neighbors (kNN)`, `Hashing Sensibile alla Posizione (LSH)`, `Alberi`, `Trasformata di Fourier`.
* **Prossimi passi da studiare:**
  * **Alberi Decisionali e Metodi Ensemble:** Come gli alberi visti nel Cap. 11 diventano modelli predittivi (**Decision Trees**, **Random Forest**, **XGBoost**).
  * **Database Vettoriali e Ricerca Semantica (RAG):** Come **LSH** e gli algoritmi **HNSW** (*Hierarchical Navigable Small World*) permettono agli LLM di cercare tra milioni di *embeddings* in millisecondi.
  * **Ottimizzazione tramite Discesa del Gradiente (*Gradient Descent*):** L'algoritmo fondamentale con cui vengono addestrate le reti neurali.
  * **Trasformata di Fourier (FFT):** Indispensabile se lavori con elaborazione audio, serie temporali o segnali biomedici.

### 3. Motori di Ricerca, Database & Backend
* **Dal libro:** `Indici Invertiti`, `Alberi (B-Tree / LSM-Tree)`, `Filtri di Bloom`, `Tabelle Hash`.
* **Prossimi passi da studiare:**
  * **Internals dei Database:** Come funzionano i **B+Tree** (usati da PostgreSQL/MySQL) rispetto agli **LSM-Tree** accoppiati ai **Filtri di Bloom** (usati da RocksDB, Cassandra e ScyllaDB per velocizzare le scritture).
  * **Algoritmi di Ranking:** **BM25** (evoluzione di TF-IDF per misurare la rilevanza dei testi negli indici invertiti) e **PageRank** (basato su grafi).
  * **Trie (Alberi dei Prefissi):** Struttura dati specifica per l'autocompletamento istantaneo nelle barre di ricerca.

### 4. Ottimizzazione, Logistica & Ricerca Operativa
* **Dal libro:** `Programmazione Lineare`, `Programmazione Dinamica`, `Algoritmi Greedy`, `Dijkstra`.
* **Prossimi passi da studiare:**
  * **Algoritmo del Simplesso e Programmazione Lineare Intera (MILP):** Per risolvere problemi complessi di pianificazione turni, logistica, allocazione budget e supply chain (librerie Python: `SciPy`, `PuLP`, `Google OR-Tools`).
  * **Euristiche e Meta-euristiche:** **Simulated Annealing**, **Tabu Search** e **Algoritmi Genetici** per trovare soluzioni quasi ottime a problemi NP-completi (come il commesso viaggiatore su migliaia di nodi).

### 5. Big Data & Sistemi Distribuiti
* **Dal libro:** `Algoritmi Paralleli`, `MapReduce`, `HyperLogLog`, `Filtri di Bloom`.
* **Prossimi passi da studiare:**
  * **Streaming Algorithms & Sketching:** Oltre a **HyperLogLog** (conteggio elementi unici), approfondire **Count-Min Sketch** (stima delle frequenze su flussi continui di dati).
  * **Algoritmi di Consenso Distribuito:** **Raft** e **Paxos** (come più nodi di un cluster si mettono d'accordo sullo stato dei dati anche se alcuni server vanno offline).
