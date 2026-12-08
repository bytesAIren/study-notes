# 📦 Data Compression Cheatsheet — Algoritmi, Formati & Trade-off

Riferimento tecnico basato sul **Capitolo 6 (Data Compression)** di *How Software Works* (V. Anton Spraul), integrato con implementazioni pratiche in Python per RLE e la codifica di Huffman.

---

## 1. ⚖️ Compressione Lossless vs Lossy

### 📊 Tabella Comparativa

| Caratteristica | 💎 Compressione Lossless (Senza perdita) | 🎭 Compressione Lossy (Con perdita) |
| :--- | :--- | :--- |
| **Principio di funzionamento** | Sfrutta ridondanze esatte nei dati tramite sequenze ripetute (*runs*), dizionari, codici a lunghezza variabile basati sulla frequenza e codifica predittiva delle differenze. | Scarta informazioni poco percepibili dall'uomo tramite quantizzazione (riduzione di precisione), trasformazioni nel dominio delle frequenze (DCT) e compressione temporale tra frame. |
| **Perdita di dati** | **Nessuna:** i dati decompressi sono identici bit-per-bit all'originale. | **Irreversibile:** i dati ricostruiti differiscono leggermente dall'originale (errore di quantizzazione), ma risultano visivamente quasi indistinguibili. |
| **Rapporto di compressione** | **Moderato:** es. `~8:5` con dizionario base su testo breve; `~10:3` con *deflate* su *War and Peace* (da 3,13M caratteri a ~930 KB). | **Elevato:** es. `~10:1` tipico per JPEG fotografico; `~2×` rispetto a MPEG-2 con MPEG-4/H.264 per video HD (riducendo ~186 MBps non compressi a pochi MBps). |
| **Formati reali citati** | **TGA** (*Truevision Graphics Adapter*, RLE su immagini), **`.zip`** (algoritmo *deflate*). *(PNG usa comunque DEFLATE + filtri predittivi)*. | **JPEG** (immagini fotografiche), **MPEG-2** (Blu-ray, TV digitale), **MPEG-4 / H.264** (Blu-ray, YouTube, Netflix), **Theora** (alternativa open). |
| **Casi d'uso** | Testo, codice sorgente, eseguibili, archivi generali (`.zip`), immagini con ampie aree di colore uniforme (icone, loghi, fumetti). | Fotografie digitali (JPEG), video HD/UHD su disco (Blu-ray) e streaming video su rete (YouTube, Netflix), videoconferenze. |

### 👁️ Come la Compressione Lossy Sfrutta i Limiti della Percezione Umana

* **🖼️ Immagini (JPEG):** L'occhio umano distingue molto più nettamente le variazioni di **luminosità** rispetto alle variazioni di **colore**, e nota soprattutto i contrasti ampi (es. foglia vs cielo) piuttosto che le micro-variazioni tra pixel adiacenti (es. due pixel vicini in una nuvola). JPEG sfrutta entrambi i limiti:
  1. **Spazio colore `YCbCr`:** Converte `RGB` in `Y` (luminanza), `Cb` (differenza blu) e `Cr` (differenza rosso), applicando divisori di quantizzazione più aggressivi sui canali colore `Cb/Cr` rispetto a `Y`.
  2. **DCT (*Discrete Cosine Transform*) + Quantizzazione su blocchi `8×8`:** Trasforma i valori assoluti dei pixel in coefficienti relativi di frequenza (ampie variazioni in alto a sinistra della matrice `8×8`, dettagli fini in basso a destra) e li divide per una *matrice di quantizzazione* con divisori piccoli in alto a sinistra e grandi in basso a destra, azzerando i dettagli fini impercettibili.
* **🎬 Video (MPEG-2 / MPEG-4):** Sfrutta la ridondanza temporale tra frame ravvicinati (24–30 fps) trasmettendo solo gli spostamenti dei macroblocchi `16×16` (*offset*) e le loro differenze residue quantizzate rispetto ai frame di riferimento (**I-Frame**), applicando poi un *deblocking filter* in riproduzione per mascherare i bordi tra macroblocchi.

---

## 2. 🧩 Algoritmi Lossless Fondamentali (con Esempi dal Libro)

### 1. 🔁 Run-Length Encoding (RLE)
* **Meccanismo:** Sostituisce sequenze consecutive di dati identici (*runs*) con il conteggio delle ripetizioni seguito dal valore.
  * *Esempio numerico:* `777,777,777,555,555,555,222,222,222` (27 cifre) diventa `"9×7, 9×5, 9×2"`.
  * *Esempio reale — Formato TGA:* Comprime riga per riga raggruppando i pixel in pacchetti con un header da `1 byte`: il bit più a sinistra distingue un *run packet* (pixel identici consecutivi, colore salvato una volta sola) da un *raw packet* (pixel tutti diversi, salvati singolarmente); gli altri 7 bit codificano `dimensione - 1` (`0000000` = 1 pixel, `0000001` = 2 pixel).
* **✅ Quando è efficacissimo:** Icone, loghi, illustrazioni stile fumetto con ampi blocchi di colore pieno, oppure dati quantizzati con lunghe sequenze di zeri (come i coefficienti DCT ordinati a zigzag dentro JPEG).
* **❌ Quando peggiora il file:** Su fotografie o frame video con continua variazione cromatica tra pixel adiacenti, dove mancano sequenze ripetute e si paga l'*overhead* del byte di header per ogni pacchetto *raw*.

### 2. 🌳 Codifica di Huffman
* **Meccanismo:** Assegna codici binari a **lunghezza variabile** in base alla frequenza dei simboli: i simboli più frequenti ricevono i codici più corti, quelli rari i più lunghi.
* **Regola dei *Prefix Code* (univocità):** Nessun codice binario può comparire come prefisso iniziale di un altro codice. Poiché i codici hanno lunghezze diverse, questa proprietà permette di separare i simboli in decodifica senza usare delimitatori.
  * *Esempio dal libro (Tabella 6-3):*  
    `the` (25% $\to$ `01`), `a` (20% $\to$ `000`), `princess` (12% $\to$ `100`), `good` (11% $\to$ `110`), `witch` (10% $\to$ `111`), `evil` (8% $\to$ `0010`), `ate` (7% $\to$ `0011`), `magic` (4% $\to$ `1010`), `toadstool` (2% $\to$ `10110`), `forevermore` (1% $\to$ `10111`).  
    *(Poiché `the` è `01`, codici come `011` o `0110` sono vietati; se a `forevermore` fosse assegnato `00`, la sequenza diventerebbe ambigua).*
  * *Codifica della frase:* `"the princess ate a magic toadstool"` $\to$ `01` + `100` + `0011` + `000` + `1010` + `10110` = **`011000011000101010110` (`21 bit` totali)**.
* **📉 Risparmio vs ASCII:** In ASCII ogni carattere occupa `8 bit` (`1 byte`). Le sole 29 lettere della frase richiederebbero **`232 bit`** (272 bit con gli spazi), contro i **`21 bit`** di Huffman.

### 3. 📖 Compressione basata su Dizionario e Sliding Window (`DEFLATE`)
* **Metodo base a Dizionario (Tabella 6-2):** Costruisce una lista numerata di tutte le parole uniche (*case-sensitive*) e sostituisce ogni occorrenza nel testo con il relativo indice binario.
  * *Esempio dal libro:* Un paragrafo di 234 caratteri (`234 byte` in ASCII) contiene 24 parole distinte (indicizzabili con `5 bit` ciascuna). Il dizionario occupa `116 byte` e le 48 occorrenze occupano `235 bit` (`~30 byte`), per un totale di **`146 byte`** (`~8:5`), che scala enormemente su romanzi lunghi.
* **Sliding Window (`DEFLATE` nei file `.zip`, Figura 6-2):** Invece di allegare un vocabolario separato, scorre il testo già letto e sostituisce le sequenze duplicate con una coppia **`[distanza_indietro, lunghezza]`** (approccio *LZ77*), comprimendo poi queste coppie con Huffman:
  * *Esempio dal libro:* `"Then the scar scared them."` diventa `"Then t[5,2] scar[6,5]d t[18,3]m."`
    * `[5,2]` = torna indietro di 5 caratteri e copia 2 caratteri (`"he"` $\to$ `"the"`)
    * `[6,5]` = torna indietro di 6 caratteri e copia 5 caratteri (`"scare"` $\to$ `"scared"`)
    * `[18,3]` = torna indietro di 18 caratteri e copia 3 caratteri (`"the"` $\to$ `"them"`)

---

## 3. 🎯 Casi d'Uso Reali e Trade-off

| Scenario Pratico | Algoritmo / Formato Consigliato | Trade-off (CPU / Qualità vs Spazio / Banda) |
| :--- | :--- | :--- |
| **📄 Testo, codice, log e archivi generali** | **DEFLATE** (*Sliding Window + Huffman*) / `.zip` | Ottimo rapporto (`~10:3` su *War and Peace*); richiede ricerca nella finestra scorrevole e codifica Huffman, ma garantisce integrità bit-per-bit. |
| **🎨 Grafiche con blocchi uniformi** *(icone, loghi, fumetti)* | **RLE** / **TGA** *(o PNG)* | Bassissimo costo CPU e ottima compressione su aree piene; controproducente su immagini ricche di sfumature. |
| **📸 Immagini fotografiche** | **JPEG** (`YCbCr` + `DCT` + Quantizzazione + Zigzag RLE + Huffman) | Rapporto tipico `~10:1`; il cursore qualità regola i divisori di quantizzazione (meno spazio = artefatti a blocchi più visibili). |
| **🎬 Video HD / Blu-ray / Streaming** | **MPEG-2**, **MPEG-4 (H.264)**, **Theora** | Altissimo costo CPU in encoding (ricerca macroblocchi fino a 32 frame e DCT ripetute); decodifica out-of-order e *deblocking filter* in playback. **GOP lunghi** (pochi I-Frame, molti B-Frame) massimizzano la compressione (streaming/call); **GOP corti** massimizzano la qualità (Blu-ray). |

---

## 4. 🐍 Implementazioni Pratiche in Python

### A. Run-Length Encoding (RLE) — Encode & Decode

```python
def rle_encode(data: str) -> list[tuple[int, str]]:
    """Comprimi una stringa in coppie (conteggio, carattere)."""
    if not data:
        return []
    
    encoded = []
    count = 1
    current_char = data[0]

    for char in data[1:]:
        if char == current_char:
            count += 1
        else:
            encoded.append((count, current_char))
            current_char = char
            count = 1

    encoded.append((count, current_char))
    return encoded


def rle_decode(encoded: list[tuple[int, str]]) -> str:
    """Ricostruisce la stringa originale dalle coppie RLE."""
    return "".join(count * char for count, char in encoded)


# --- Test ---
immagine_riga = "WWWWWWWWWWWWBWWWWWWWWWWWWBBBWWWWWWWWWWWWWWWWWWWWWWWWB"
compressa = rle_encode(immagine_riga)
print("Originale (len):", len(immagine_riga))
print("RLE compressa:  ", compressa)
print("Decompressa OK: ", rle_decode(compressa) == immagine_riga)
```

### B. Albero di Huffman Completo (Costruzione Bottom-Up + Codifica)

```python
import heapq
from collections import Counter


class HuffmanNode:
    def __init__(self, char: str | None, freq: int, left=None, right=None):
        self.char = char
        self.freq = freq
        self.left = left
        self.right = right

    # Necessario per ordinare i nodi nella coda a priorità (min-heap)
    def __lt__(self, other: "HuffmanNode") -> bool:
        return self.freq < other.freq


def build_huffman_codes(text: str) -> dict[str, str]:
    """Costruisce l'albero di Huffman dalle frequenze e restituisce la mappa dei prefix code."""
    freq_map = Counter(text)
    heap = [HuffmanNode(char, freq) for char, freq in freq_map.items()]
    heapq.heapify(heap)

    # Caso limite: testo con un solo carattere ripetuto
    if len(heap) == 1:
        return {heap[0].char: "0"}

    # Unisce ripetutamente i due nodi con frequenza minore
    while len(heap) > 1:
        left = heapq.heappop(heap)
        right = heapq.heappop(heap)
        merged = HuffmanNode(None, left.freq + right.freq, left, right)
        heapq.heappush(heap, merged)

    codes = {}
    def traverse(node: HuffmanNode | None, current_code: str):
        if node is None:
            return
        if node.char is not None:
            codes[node.char] = current_code
            return
        traverse(node.left, current_code + "0")
        traverse(node.right, current_code + "1")

    traverse(heap[0], "")
    return codes


# --- Test ---
frase = "the princess ate a magic toadstool"
codici = build_huffman_codes(frase)
bitstream = "".join(codici[c] for c in frase)

print("Codici Huffman generati:", codici)
print(f"Bit in ASCII (8 bit/char): {len(frase) * 8} bit")
print(f"Bit con Huffman:           {len(bitstream)} bit")
print(f"Bitstream compresso:       {bitstream}")
```