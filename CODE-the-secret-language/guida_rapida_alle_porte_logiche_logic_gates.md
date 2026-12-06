# Guida Rapida alle Porte Logiche (Logic Gates)

Riferimento pratico alle porte logiche fondamentali dell'elettronica digitale, con tabelle di verità, regole mnemoniche per evitare confusione (in particolare tra **NAND** e **XOR**), applicazioni nella cybersecurity, risorse per sperimentare (via web e su banco fisico) e snippet in Python.

---

## 1. Tabella Riepilogativa di Tutte le Porte Logiche

| Porta | Significato | Regola Mnemonica ("Restituisce `1` quando...") | `0, 0` | `0, 1` | `1, 0` | `1, 1` |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **NOT** | Negazione (Inverter) | **Inverte l'unico ingresso** (`0` $\to$ `1`, `1` $\to$ `0`). | `1` *(su 0)* | — | — | `0` *(su 1)* |
| **AND** | Prodotto logico (*E*) | **Entrambi** gli ingressi sono `1` (severa: basta uno `0` per dare `0`). | `0` | `0` | `0` | **`1`** |
| **OR** | Somma logica (*O*) | **Almeno uno** degli ingressi è `1` (permissiva: dà `0` solo se sono entrambi `0`). | `0` | **`1`** | **`1`** | **`1`** |
| **NAND** | *NOT AND* (AND negata) | **NON sono entrambi `1`** (basta che ci sia **almeno uno `0`**). | **`1`** | **`1`** | **`1`** | `0` |
| **NOR** | *NOT OR* (OR negata) | **Entrambi** gli ingressi sono `0` (nessun `1` presente). | **`1`** | `0` | `0` | `0` |
| **XOR** | *Exclusive OR* (OR esclusivo) | Gli ingressi sono **DIVERSI** tra loro (`0` e `1`, oppure `1` e `0`). | `0` | **`1`** | **`1`** | `0` |
| **XNOR** | *Exclusive NOR* (Equivalenza) | Gli ingressi sono **UGUALI** tra loro (`0` e `0`, oppure `1` e `1`). | **`1`** | `0` | `0` | **`1`** |

---

## 2. Come non confondere più NAND e XOR

Entrambe restituiscono `0` quando gli ingressi sono `1, 1` ed entrambe restituiscono `1` con `0, 1` e `1, 0`. **L'unica differenza tra NAND e XOR sta nella prima riga (`0, 0`):**

| Ingressi ($A, B$) | **NAND** (*Almeno uno zero*) | **XOR** (*Ingressi diversi*) | Perché sono diverse? |
| :---: | :---: | :---: | :--- |
| **`0, 0`** | **`1`** | **`0`** | Per **NAND** `0, 0` va bene perché non sono entrambi `1`. Per **XOR** `0, 0` dà `0` perché i due bit sono **uguali**. |
| **`0, 1`** | **`1`** | **`1`** | Coincidono. |
| **`1, 0`** | **`1`** | **`1`** | Coincidono. |
| **`1, 1`** | **`0`** | **`0`** | Coincidono. |

### Il trucco definitivo per riconoscerle a colpo d'occhio

1. **Pensa alla NAND come al "Rilevatore di Zeri":**
   * La NAND ti chiede: *"C'è almeno uno `0` qui dentro?"*
   * Se vedi anche un solo `0` tra i fili in ingresso, la risposta è subito **`1`**. Dà `0` **solo** nel caso estremo in cui tutti i fili siano `1`.
   * *Simbolo grafico:* Ha la forma a "D" della AND con un **pallino (pallino di negazione)** sulla punta.

2. **Pensa alla XOR come al "Rilevatore di Diversità":**
   * La XOR ti chiede: *"I due ingressi sono diversi tra loro?"*
   * `0` e `0` sono uguali $\to$ `0`.
   * `1` e `1` sono uguali $\to$ `0`.
   * `0` e `1` (o `1` e `0`) sono diversi $\to$ **`1`**.
   * *Simbolo grafico:* Ha la forma a mezzaluna della OR con una **doppia linea curva** sul lato degli ingressi.

---

## 3. Perché la porta NAND è così importante nei circuiti?

La **NAND** (insieme alla NOR) è detta **porta universale**: combinando esclusivamente porte NAND è possibile costruire qualsiasi altra porta logica (`NOT`, `AND`, `OR`, `XOR`) e quindi l'intera unità aritmetico-logica (ALU) di un processore.

* **Fare una `NOT` con una `NAND`:** Collega lo stesso segnale a entrambi gli ingressi della NAND.
  * Se entra `0` $\to$ `NAND(0, 0) = 1`
  * Se entra `1` $\to$ `NAND(1, 1) = 0`
* **Fare una `AND` con due `NAND`:** Metti una seconda NAND usata come `NOT` subito dopo la prima NAND (due negazioni si annullano).

---

## 4. Utilità nella Cybersecurity

Conoscere il funzionamento delle porte logiche e delle operazioni bit a bit (*bitwise*) diventa fondamentale appena scendi a livello di analisi binaria, crittografia o sicurezza hardware:

1. **Crittografia e Analisi Malware (il ruolo centrale dello `XOR`):**
   * Lo **`XOR`** è l'operazione cardine della crittografia simmetrica (incluso AES e gli *stream cipher*) e dell'offuscamento dei malware (*XOR encoding*).
   * È **reversibile senza perdita di dati**: se applichi una chiave $K$ a un dato $M$ ottieni il testo cifrato ($M \oplus K = C$); riapplicando lo stesso XOR con la stessa chiave ($C \oplus K$) riottieni esattamente $M$.
   * Durante la *malware analysis* (es. con CyberChef o Ghidra), riconoscere routine di `XOR` consente di decifrare payload nascosti, stringhe offuscate e traffico verso server C2 (*Command & Control*).

2. **Reverse Engineering e Analisi Binaria (Assembly):**
   * A basso livello la CPU manipola i registri tramite porte logiche:
     * **`AND` (Bitmasking):** Usata per isolare singoli bit o verificare permessi/flag specifici (es. controllare se un bit di privilegio è attivo mascherando gli altri).
     * **`XOR EAX, EAX`:** L'istruzione standard nei binari compilati per azzerare un registro (qualsiasi valore in XOR con se stesso dà sempre `0`, ed è più veloce e compatta di `MOV EAX, 0`).
     * **`OR` / `NOT`:** Usati per attivare flag di stato o calcolare maschere di rete (*wildcard mask* nelle ACL).

3. **Hardware Hacking, IoT e Side-Channel Attacks:**
   * L'estrazione di firmware da memorie flash (**NAND Flash** e **NOR Flash**, che prendono il nome proprio dall'architettura delle porte usate per costruirle) e l'analisi di bus fisici (UART, SPI, JTAG) lavorano su livelli logici alti (`1`, tipicamente 3.3V o 5V) e bassi (`0`, 0V).
   * Negli attacchi di *fault injection* (*voltage glitching*), si altera per pochi nanosecondi l'alimentazione di un chip per far fallire la valutazione di una porta logica che controlla il *Secure Boot*, bypassando la verifica della firma crittografica.

---

## 5. Risorse Web Gratuite per Sperimentare

Prima di acquistare componenti fisici, puoi progettare e testare circuiti logici direttamente dal browser a costo zero:

* **[NandGame](https://nandgame.com/):** Gioco educativo interattivo in cui parti da un semplice interruttore e una porta `NAND` per costruire progressivamente `NOT`, `AND`, `OR`, `XOR`, sommatori binari, registri di memoria e un intero processore funzionante.
* **[CircuitVerse](https://circuitverse.org/simulator):** Simulatore digitale completo e gratuito con interfaccia drag-and-drop, ideale per collegare interruttori, porte logiche, display a 7 segmenti e generare automaticamente le tabelle di verità.
* **[Falstad Circuit Simulator](https://www.falstad.com/circuit/):** Simulatore elettronico in tempo reale che mostra visivamente il flusso di corrente e lo stato alto/basso dei segnali sui fili.
* **[Logic.ly (Demo Online)](https://logic.ly/demo/):** Ambiente visuale molto intuitivo con interruttori a levetta e lampadine per testare al volo combinazioni di porte logiche.

---

## 6. Lista della Spesa per Sperimentare nella Realtà (IRL — Zero Saldature)

Nella pratica, le porte logiche non si comprano singole, ma dentro **circuiti integrati (IC) a 14 piedini** (formato *DIP-14*) che si incastrano direttamente su una breadboard. Ogni chip contiene al suo interno 4 o 6 porte indipendenti.

Con una spesa complessiva di circa **25–35 €** puoi allestire un banco di prova completo:

### 1. Kit base di prototipazione (~20–25 €)
Cerca un *Starter Kit Breadboard / Elettronica Base* che includa:
* **1x Breadboard da 830 punti** (basetta sperimentale senza saldature).
* **1x Modulo alimentatore per breadboard (es. MB102) a 5V** (alimentabile tramite cavo USB o alimentatore da 9V).
* **Cavi jumper maschio-maschio** di varie lunghezze e colori.
* **Pulsanti tattili (*push-button*)** per simulare gli ingressi `0` e `1`.
* **LED (rossi/verdi)** per visualizzare gli output (`0` = spento, `1` = acceso).
* **Resistenze:** pacco misto che includa almeno resistenze da **220 $\Omega$ / 330 $\Omega$** (da mettere in serie ai LED per non bruciarli) e da **10 k$\Omega$** (da usare come *pull-down* sui pulsanti).

### 2. Assortimento di chip logici serie `74HCxx` (~10–15 €)
Cerca un kit misto **`74HCxx` DIP-14** oppure acquista i singoli integrati:
* **`74HC00`** $\rightarrow$ 4 porte **NAND**
* **`74HC02`** $\rightarrow$ 4 porte **NOR**
* **`74HC04`** $\rightarrow$ 6 porte **NOT** (Inverter)
* **`74HC08`** $\rightarrow$ 4 porte **AND**
* **`74HC32`** $\rightarrow$ 4 porte **OR**
* **`74HC86`** $\rightarrow$ 4 porte **XOR**

*(Consiglio tecnico: preferisci la famiglia **`74HC...`** rispetto alla vecchia `74LS...`; lavora stabilmente tra 2V e 6V, consuma pochissimo e tollera meglio eventuali errori di cablaggio).*

### Due regole d'oro sul banco fisico
1. **Alimenta sempre il chip:** Sui chip DIP-14 della serie 7400, il **pin 14** (in alto a sinistra rispetto alla tacca di riferimento) va collegato al positivo (**`+5V`**) e il **pin 7** (in basso a destra) va collegato a massa (**`GND`**).
2. **Niente ingressi "volanti":** Non lasciare mai un pin di ingresso scollegato: nei chip `74HC` un ingresso aperto capta interferenze ambientali e oscilla casualmente tra `0` e `1`. Collegalo sempre a `+5V`, a `GND` oppure a un pulsante con resistenza di *pull-down* da 10 k$\Omega$ verso `GND`.

---

## 7. Verifica rapida in Python (Operatori Bitwise)

In Python puoi testare immediatamente il comportamento di ogni porta logica sui bit `0` e `1`:

```python
def porte_logiche(a: int, b: int) -> dict:
    return {
        "AND":  a & b,
        "OR":   a | b,
        "NAND": int(not (a & b)),
        "NOR":  int(not (a | b)),
        "XOR":  a ^ b,          # Operatore bitwise XOR in Python
        "XNOR": int(not (a ^ b))
    }

for a in (0, 1):
    for b in (0, 1):
        print(f"Ingressi ({a}, {b}) -> {porte_logiche(a, b)}")
```