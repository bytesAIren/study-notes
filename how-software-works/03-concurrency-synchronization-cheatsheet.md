# ⚙️ Concurrency & Synchronization Cheatsheet — Sistemi Operativi e Bug Critici

Riferimento tecnico basato sul **Capitolo 8 (Concurrency)** di *How Software Works* (V. Anton Spraul), integrato con il confronto Processi vs. Thread e implementazioni pratiche in Python (`threading`).

---

## 1. 🔄 Concorrenza vs. Parallelismo e Processi vs. Thread

### ⚡ Concorrenza su Singolo Core vs. Parallelismo Multi-Core
* **Definizione di Concorrenza:** È la gestione sovrapposta dell'accesso agli stessi dati o risorse da parte di più flussi di esecuzione (programmi, thread, core o nodi in rete). È indispensabile in tre scenari: **prestazioni**, **ambienti multiutente** (es. server MMO condivisi) e **multitasking**.
* **Interleaving su Singolo Core:** Anche con un solo core fisico, il sistema operativo commuta rapidamente l'esecuzione tra più task (*context switch*) molte volte al secondo. Le istruzioni di programmi diversi che operano sugli stessi dati si intrecciano (*interleaving*), generando esattamente gli stessi conflitti di un sistema multi-processore.
* **Parallelismo Hardware (Multi-Core):** Quando la frequenza di un singolo core non può più aumentare senza superare i limiti fisici di consumo energetico e dissipazione termica, il sistema distribuisce l'esecuzione realmente simultanea su più core indipendenti.

### 🧵 Processi vs. Thread (Panorama Operativo)
Il libro analizza la gestione dal punto di vista del **processo** gestito dal Sistema Operativo (assegnazione di un `PID` univoco, sospensione/*sleep* in attesa di risorse, comunicazione sicura tramite *shared buffer* come la coda di stampa o il buffer della tastiera). Nel software moderno, però, la concorrenza avviene spesso tramite **thread** all'interno dello stesso processo:

| Caratteristica | 🏗️ Processo (*Process*) | 🧵 Thread (*Lightweight Process*) |
| :--- | :--- | :--- |
| **Spazio di memoria** | **Isolato:** ogni processo ha il proprio spazio di indirizzamento virtuale privato. | **Condiviso:** tutti i thread dello stesso processo condividono heap e variabili globali (ognuno ha solo il proprio stack). |
| **Comunicazione** | Richiede meccanismi espliciti del Sistema Operativo (**IPC**: pipe, socket, shared buffer). | Diretta e immediata tramite le variabili in memoria condivisa. |
| **Costo di creazione e Context Switch** | **Elevato:** il SO deve allocare nuove tabelle di memoria e salvare l'intero contesto. | **Basso:** condivide gran parte delle risorse del processo padre. |
| **Sicurezza e Stabilità** | Un crash o un bug di memoria in un processo non corrompe direttamente gli altri. | **Alto rischio:** una *race condition* o un'eccezione non gestita può corrompere i dati o far terminare l'intero processo. |

---

## 2. 🐛 I Bug Classici della Concorrenza (con Esempi Passo-Passo)

### 🏎️ Race Condition (Corsa Critica)
* **Causa strutturale:** La CPU non modifica i dati direttamente in RAM; esegue sempre un ciclo in **tre fasi atomiche separate**:
  1. **Read:** Legge il valore dallo storage (RAM/disco) nei registri interni.
  2. **Modify:** Esegue il calcolo (es. circuito *adder*).
  3. **Write:** Riscrive il nuovo valore nello storage.
* **Meccanismo:** Quando due flussi leggono e modificano la stessa variabile in modo sovrapposto, l'ultimo che esegue la scrittura ("vince la corsa") **sovrascrive e cancella** l'aggiornamento dell'altro.

#### Ricostruzione cronologica dal libro (Tabella 8-1 — Conto bancario condiviso della gilda)
> **Stato iniziale:** Saldo banca = `10.000`. **Trina** deposita `200`, **Skylar** preleva `300`.  
> **Risultato atteso:** `9.900`.

| Step | Processo & Azione | Copia locale Skylar | Copia locale Trina | Saldo in Banca |
| :---: | :--- | :---: | :---: | :---: |
| **1** | **Trina (Read):** Legge il saldo della gilda dalla banca. | — | `10.000` | `10.000` |
| **2** | **Skylar (Read):** Legge il saldo della gilda dalla banca. | `10.000` | — | `10.000` |
| **3** | **Trina (Modify):** Somma `200` alla propria copia locale. | — | `10.200` | `10.000` |
| **4** | **Skylar (Modify):** Sottrae `300` alla propria copia locale. | `9.700` | — | `10.000` |
| **5** | **Trina (Write):** Scrive `10.200` nel saldo bancario. | — | `10.200` | `10.200` |
| **6** | **Skylar (Write):** Scrive `9.700` in banca, **sovrascrivendo Trina**. | `9.700` | — | **`9.700`** ❌ |

> **🔐 Nota Cybersecurity — Vulnerabilità TOCTOU (*Time-of-Check to Time-of-Use*):**  
> È lo stesso identico difetto logico sfruttato negli exploit di sicurezza basati su race condition: il programma controlla un permesso o uno stato al tempo $t_1$ (*Check*, es. verifica se un file temporaneo appartiene all'utente o se un semaforo vale `1`), ma tra il controllo e l'azione effettiva al tempo $t_2$ (*Use*), un attaccante altera la risorsa (es. sostituendo il file con un link simbolico a `/etc/passwd`).

---

### 🔒 Deadlock (Stallo)
* **Definizione:** Situazione di blocco permanente in cui due o più flussi di esecuzione restano fermi all'infinito perché ciascuno attende il rilascio di una risorsa bloccata dall'altro.
* **Meccanismo (*Circular Wait*):** Due processi acquisiscono semafori diversi e poi tentano di acquisire quello detenuto dall'altro, creando un ciclo chiuso di attesa (come due auto che si incrociano volendo svoltare entrambe a sinistra in una strada stretta).

#### Ricostruzione cronologica dal libro (Tabella 8-2 — Trasferimenti opposti tra due conti)
> **Skylar** trasferisce `200` da `Main` a `Secondary`. **Trina** trasferisce `200` da `Secondary` a `Main`.

| Step | Azione | Semaforo `Main` | Semaforo `Secondary` |
| :---: | :--- | :---: | :---: |
| **0** | Stato iniziale. | `1` (libero) | `1` (libero) |
| **1** | **Skylar:** Acquisisce il semaforo di `Main`. | **`0` (occupato)** | `1` (libero) |
| **2** | **Skylar:** Legge il saldo di `Main`. | `0` | `1` |
| **3** | **Trina:** Acquisisce il semaforo di `Secondary`. | `0` | **`0` (occupato)** |
| **4** | **Trina:** Legge il saldo di `Secondary`. | `0` | `0` |
| **5** | **Skylar:** Tenta di acquisire `Secondary` $\rightarrow$ **BLOCCO** (attende Trina). | `0` | `0` |
| **6** | **Trina:** Tenta di acquisire `Main` $\rightarrow$ **BLOCCO** (attende Skylar). | `0` | `0` |

---

## 3. 🛡️ Meccanismi di Sincronizzazione e Prevenzione

### 🔐 Semafori Binari, Operazioni Atomiche e Gestione dell'Attesa
* **Limiti degli approcci estremi:** Rendere i dati *read-only* impedisce gli aggiornamenti; serializzare tutto con una **transazione globale** (un solo lock su tutto il sistema) annulla i vantaggi del multi-core trasformando il server in una banca con un solo sportello.
* **Semafori Binari (*Binary Semaphores / Mutex*):** Flag numerici (`1` = libero, `0` = occupato) associati a singole unità logiche di dati (es. un lock per ciascun conto bancario). Prima di accedere ai dati si esegue `acquire()`, al termine `release()`.
* **Istruzioni Atomiche Hardware (`test-and-set`):** Per evitare che `acquire()` soffra esso stesso di una race condition tra lettura (`== 1`) e scrittura (`= 0`), la CPU fornisce istruzioni hardware indivisibili come **`test-and-set`**, che legge il valore in memoria e lo imposta a `0` in un singolo ciclo di clock indivisibile. Solo il primo chiamante riceve `1` e prosegue.
* **Spin Lock vs. Wait List del Sistema Operativo:**
  * **Spin Lock (Attesa attiva):** Il thread continua a interrogare il lock in un ciclo continuo finché non si libera. Spreca cicli di CPU ed espone i processi più lenti alla **starvation** (attesa indefinita).
  * **Wait List (Sospensione / Sleep):** Se il lock è occupato, il Sistema Operativo mette il processo in *sleep* e lo accoda in una **wait list FIFO**. Al `release()`, il SO risveglia il primo processo in coda, azzerando lo spreco di CPU ed evitando la starvation.
* **Read/Write Lock e Granularità:**
  * Più lettori possono acquisire contemporaneamente un **Read Lock**, mentre uno scrittore richiede un **Write Lock** esclusivo (bloccando nuovi lettori appena uno scrittore si mette in coda, per evitare starvation degli scrittori).
  * **Granularità:** Lock troppo ampi (*coarse-grained*) rallentano processi che lavorano su dati diversi; lock troppo granulari (*fine-grained*) introducono overhead e aumentano il rischio di deadlock.

### 🧭 Strategie Pratiche per Prevenire i Deadlock
1. **Ordinamento Fisso dei Lock (*Lock Ordering*):** Assegnare un ID univoco a ogni risorsa e imporre che tutti i thread acquisiscano i lock **rigorosamente in ordine crescente**.
   * *Applicazione al caso Skylar/Trina:* Assegnando `Main = 39785` e `Secondary = 87685`, entrambi devono acquisire prima `Main` e poi `Secondary`. Chi ottiene `Main` per primo completa l'intera operazione e li rilascia entrambi: il *circular wait* diventa matematicamente impossibile.
2. **Timeout sull'acquisizione (`acquire(timeout=...)`):** Imporre un tempo massimo di attesa; se il secondo lock non si libera entro la scadenza, il thread rilascia i lock già detenuti, attende un intervallo casuale (*random backoff*) e riprova.

---

## 4. 🐍 Esempi Pratici in Python (`threading`)

### ❌ Snippet 1: Dimostrazione concreta di una Race Condition
*(Nota: su versioni recenti di Python come 3.10+, il GIL commuta meno frequentemente su cicli brevi; per rendere evidente il problema in modo deterministico anche su CPU veloci, forziamo un minimo rilascio con `time.sleep(0)` tra lettura e scrittura).*

```python
import threading
import time

saldo_banca = 10_000

def deposita_senza_lock(importo: int):
    global saldo_banca
    # 1. READ
    copia_locale = saldo_banca
    # 2. MODIFY (simuliamo un minimo context switch tra lettura e scrittura)
    time.sleep(0.001)
    copia_locale += importo
    # 3. WRITE
    saldo_banca = copia_locale

def preleva_senza_lock(importo: int):
    global saldo_banca
    copia_locale = saldo_banca
    time.sleep(0.001)
    copia_locale -= importo
    saldo_banca = copia_locale

t_trina = threading.Thread(target=deposita_senza_lock, args=(200,))
t_skylar = threading.Thread(target=preleva_senza_lock, args=(300,))

t_trina.start()
t_skylar.start()
t_trina.join()
t_skylar.join()

print(f"Saldo finale (atteso 9900): {saldo_banca}")
# Output tipico: 9700 oppure 10200 (uno dei due aggiornamenti viene perso!)
```

### ✅ Snippet 2: Risoluzione sicura con `threading.Lock()`

```python
import threading
import time

saldo_banca = 10_000
lock_conto = threading.Lock()

def aggiorna_saldo_sicuro(variazione: int, nome_utente: str):
    global saldo_banca
    # Il context manager 'with' garantisce acquire() all'ingresso e release() all'uscita (anche in caso di errori)
    with lock_conto:
        copia_locale = saldo_banca
        time.sleep(0.001)
        copia_locale += variazione
        saldo_banca = copia_locale
        print(f"{nome_utente} ha completato l'operazione. Nuovo saldo: {saldo_banca}")

t_trina = threading.Thread(target=aggiorna_saldo_sicuro, args=(+200, "Trina"))
t_skylar = threading.Thread(target=aggiorna_saldo_sicuro, args=(-300, "Skylar"))

t_trina.start()
t_skylar.start()
t_trina.join()
t_skylar.join()

print(f"Saldo finale garantito: {saldo_banca}")
# Output garantito: 9900
```

### 🛡️ Snippet 3: Prevenzione Deadlock con Lock Ordering

```python
import threading

class ContoBancario:
    def __init__(self, id_conto: int, nome: str, saldo: int):
        self.id = id_conto
        self.nome = nome
        self.saldo = saldo
        self.lock = threading.Lock()

def trasferisci_sicuro(origine: ContoBancario, destinazione: ContoBancario, importo: int):
    # Ordina sempre i lock in base all'ID crescente per impedire il Circular Wait
    primo, secondo = (origine, destinazione) if origine.id < destinazione.id else (destinazione, origine)

    with primo.lock:
        with secondo.lock:
            if origine.saldo >= importo:
                origine.saldo -= importo
                destinazione.saldo += importo
                print(f"Trasferiti {importo} da {origine.nome} a {destinazione.nome}")

main_account = ContoBancario(39785, "Main", 1000)
secondary_account = ContoBancario(87685, "Secondary", 1000)

t1 = threading.Thread(target=trasferisci_sicuro, args=(main_account, secondary_account, 200))
t2 = threading.Thread(target=trasferisci_sicuro, args=(secondary_account, main_account, 200))

t1.start()
t2.start()
t1.join()
t2.join()

print(f"Main: {main_account.saldo}, Secondary: {secondary_account.saldo}")
```