# ⚙️ How Software Works - Note di Studio

Questa cartella raccoglie le note, gli schemi concettuali e i cheatsheet realizzati durante lo studio del libro **"How Software Works: The Magic Behind Encryption, CGI, Search Engines, and Other Everyday Technologies"** di **V. Anton Spraul** — [Sito ufficiale dell'autore](https://www.vantonspraul.com/) | [Scheda No Starch Press](https://nostarch.com/howsoftwareworks).

*(Nota: sono stati selezionati e sintetizzati esclusivamente i capitoli che introducono concetti architetturali non già coperti nelle altre sezioni della repository).*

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
| [01-security-engineering-cheatsheet.md](01-security-engineering-cheatsheet.md) | **Crittografia, Password & Web Security**<br>• Cifratura simmetrica (AES) vs asimmetrica (RSA) e modello ibrido<br>• Sicurezza delle password: Salt, Iterative Hashing e Rainbow Tables<br>• Architettura HTTPS/TLS, certificati digitali, CA e difesa da attacchi MitM<br>• Implementazione pratica di hashing sicuro con salt in Python (`pbkdf2_hmac`) | Capitoli 1–3 |
| [02-data-compression-cheatsheet.md](02-data-compression-cheatsheet.md) | **Algoritmi di Compressione Dati**<br>• Compressione Lossless vs Lossy e limiti della percezione umana (JPEG, MPEG)<br>• Run-Length Encoding (RLE), Codifica di Huffman e Sliding Window (`DEFLATE`)<br>• Matrice di trade-off tra CPU, qualità e spazio su disco<br>• Implementazioni funzionanti di RLE e Albero di Huffman in Python | Capitolo 6 |
| [03-concurrency-synchronization-cheatsheet.md](03-concurrency-synchronization-cheatsheet.md) | **Concorrenza, Thread e Sincronizzazione**<br>• Concorrenza su singolo core (*interleaving*) vs parallelismo multi-core e Processi vs Thread<br>• Analisi passo-passo di Race Condition (e legame con TOCTOU) e Deadlock (*Circular Wait*)<br>• Semafori binari, istruzioni atomiche (`test-and-set`) e prevenzione tramite *Lock Ordering*<br>• Esempi pratici di sincronizzazione e prevenzione stalli in Python (`threading`) | Capitolo 8 |

---

## 🎯 Obiettivo degli Appunti

Fornire un riferimento tecnico pratico e duraturo sui meccanismi interni che regolano la sicurezza, la compressione dei dati e l'esecuzione concorrente nei sistemi moderni, traducendo i modelli concettuali del libro in esempi operativi e codice Python eseguibile.