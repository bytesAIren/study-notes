# 🔐 Security Engineering Cheatsheet — Crittografia, Password & Web Security

Riferimento tecnico basato sui **Capitoli 1, 2 e 3** di *How Software Works* (V. Anton Spraul), integrato con implementazioni pratiche in Python.

---

## 1. 🔑 Crittografia Simmetrica vs Asimmetrica (Cap. 1 & Cap. 3)

### 📊 Tabella Comparativa

| Caratteristica | ⚡ Crittografia Simmetrica (*Symmetric-Key*) | 🛡️ Crittografia Asimmetrica (*Public-Key*) |
| :--- | :--- | :--- |
| **Meccanismo** | Sostituzione, trasposizione ed espansione della chiave su blocchi binari tramite operazioni *bitwise* (`XOR`, rotazione di bit, S-box). | Funzioni matematiche *trapdoor* (facili in una direzione, computazionalmente infattibili nell'inversa senza il segreto), basate sulla fattorizzazione di numeri primi. |
| **Chiavi usate** | **Una sola chiave condivisa** per cifrare e decifrare. | **Coppia di chiavi distinta:** `public key` (distribuibile liberamente, per cifrare) e `private key` (segreta al destinatario, per decifrare). |
| **Dimensione chiavi** | `128`, `192` o `256` bit (in AES). | Minimo `1.024` bit (oggi standard `2.048` / `4.096` bit) per il prodotto di numeri primi in RSA. |
| **Velocità / Costo** | **Molto veloce:** le operazioni bitwise sono banali per la CPU. | **Molto lenta:** richiede elevamenti a potenza modulari su numeri enormi; impraticabile per grandi volumi di dati. |
| **Algoritmi citati** | **AES** (*Advanced Encryption Standard*). | **RSA** (Rivest, Shamir, Adleman). |
| **Casi d'uso** | Cifratura di file locali (dischi, database), archivi `.zip`, reti Wi-Fi, ATM e payload delle sessioni HTTPS. | Risoluzione dello *Shared Key Problem* (scambio iniziale di chiavi su reti non fidate) e firme digitali. |
| **Limite principale** | ***Shared Key Problem*:** non permette di comunicare in sicurezza con chi non possiede già la chiave segreta. | Prestazioni inadeguate per cifrare interi flussi; richiede autorità terze (CA) per certificare l'identità delle chiavi pubbliche. |

### 🤝 Scambio delle Chiavi di Sessione (Modello Ibrido RSA + AES)
Per unire la sicurezza dello scambio asimmetrico alla velocità della cifratura simmetrica, i sistemi moderni usano RSA **solo** per negoziare una chiave simmetrica temporanea di sessione:

1. **Generazione chiave simmetrica:** Il mittente genera una chiave casuale **AES** per cifrare i dati della sessione.
2. **Cifratura del payload:** Il documento/traffico viene cifrato ad alte prestazioni con **AES** (usando tecniche come il *block chaining* per evitare pattern ripetitivi).
3. **Cifratura della chiave:** La piccola chiave AES viene cifrata con **RSA** utilizzando la **chiave pubblica** del destinatario.
4. **Trasmissione:** Il mittente invia sia il payload cifrato con AES sia la chiave AES cifrata con RSA.
5. **Decifratura:** Il destinatario decifra la chiave AES usando la propria **chiave privata RSA** e, con essa, decifra l'intero payload tramite **AES**.

### ✍️ Firme Digitali (Integrità e Autenticità)
* **Integrità tramite Hash (Cap. 2):** Una funzione di hash (es. MD5 a 128 bit o SHA-256 a 256 bit) genera un'impronta digitale a lunghezza fissa. L'utente calcola l'hash del file scaricato e lo confronta con quello pubblicato: se differiscono, il file è stato alterato.
  * *Limite 1 — Collision Attack:* Su algoritmi deboli (come MD5), un attaccante può creare un file malevolo che produce lo stesso identico hash di quello legittimo.
  * *Limite 2 — Problem of Identity:* Un hash dimostra l'integrità del file, ma non chi lo ha pubblicato (un attaccante può clonare il sito e pubblicare malware con il relativo hash).
* **Autenticità tramite RSA (Cap. 3):** Si inverte l'uso delle chiavi asimmetriche. Il mittente calcola l'hash del documento/certificato e lo cifra (**firma**) con la propria **chiave privata**. Chiunque può decifrare la firma con la **chiave pubblica** del mittente e confrontare gli hash: se coincidono, il messaggio proviene con certezza dal possessore della chiave privata e non è stato modificato.

---

## 2. 🛡️ Sicurezza delle Password (Cap. 2)

### ⚠️ Perché l'Hashing Semplice Non Basta
Salvare password in chiaro (*plaintext*) crea un *single point of defense*: in caso di furto del database, l'attaccante accede subito a tutti gli account. L'uso di un hash crittografico (unidirezionale e con *effetto valanga*) nasconde la password, ma lascia esposti a tre vettori di attacco:

1. **📖 Attacchi a Dizionario (*Dictionary Attacks*):**
   * *Online:* L'attaccante prova liste di password comuni (`123456`, `password`, `football`) sul form di login. Si mitiga bloccando i tentativi dopo pochi errori (es. 3–5 tentativi).
   * *Offline:* Se il database viene rubato, l'attaccante calcola gli hash del dizionario una volta sola e li confronta con l'intera tabella rubata.
2. **🔨 Brute-Force e Tabelle Precomputate:**
   * Precalcolare gli hash di tutte le combinazioni (es. $62^{10}$ per 10 caratteri alfanumerici) richiede spazi di archiviazione astronomici (milioni di dischi) e tempi di ricerca lenti.
3. **🌈 Hash Chaining (meccanismo alla base delle *Rainbow Tables*):**
   * Per comprimere lo spazio mantendo la copertura di ricerca, l'attaccante alterna la funzione di hash ($H$) a una *reduction function* ($R$) che riconverte un hash in una stringa nel formato di una password valida.
   * Salvando solo la password iniziale e l'hash finale di catene lunghe $N$ passaggi (es. $N=100$), la tabella occupa **$1/N$ dello spazio**, pur coprendo tutti gli elementi intermedi (al costo di maggior calcolo in fase di ricerca e rischio di *chain merging* per collisioni).

### 🧱 Meccanismi di Difesa

* **🧂 Salt (Salatura):** Alla registrazione di ogni utente, il sistema genera una stringa casuale univoca (`salt`, es. `h38T2`), la concatena alla password (`falconh38T2`) e salva nel database `username`, `salt` e `hash(password + salt)`.
  * *Effetto:* Rende inutili le tabelle precomputate universali. Con 100.000 utenti e salt univoci, l'attaccante deve generare 100.000 tabelle distinte su misura durante l'attacco.
* **⏳ Iterative Hashing (*Key Stretching*):** Consiste nell'applicare la funzione di hash ripetutamente sull'output precedente per migliaia di iterazioni.
  * *Effetto:* Moltiplica linearmente il tempo necessario all'attaccante per testare ogni singola password, restando impercettibile (pochi millisecondi) per l'utente legittimo al login.
* **🛡️ Difesa Combinata:** `Salt` + `Iterative Hashing` lavorano in sinergia: il salt impedisce di riutilizzare i calcoli tra utenti diversi, mentre le iterazioni rallentano drammaticamente il calcolo per singolo utente.

### 🐍 Esempio Pratico in Python (`hashlib.pbkdf2_hmac`)

```python
import os
import hashlib
import hmac

def crea_hash_password(password: str, iterazioni: int = 310_000) -> tuple[bytes, bytes]:
    """Genera un salt casuale a 16 byte e applica iterative hashing (PBKDF2-SHA256)."""
    salt = os.urandom(16)
    pwd_hash = hashlib.pbkdf2_hmac(
        "sha256",
        password.encode("utf-8"),
        salt,
        iterazioni
    )
    return salt, pwd_hash

def verifica_password(password_inserita: str, salt_salvato: bytes, hash_salvato: bytes, iterazioni: int = 310_000) -> bool:
    """Ricalcola l'hash con il salt dell'utente e confronta in tempo costante (anti-timing attack)."""
    nuovo_hash = hashlib.pbkdf2_hmac(
        "sha256",
        password_inserita.encode("utf-8"),
        salt_salvato,
        iterazioni
    )
    return hmac.compare_digest(nuovo_hash, hash_salvato)

# --- Test ---
salt_utente, hash_utente = crea_hash_password("SuperSegreta2026!")
print("Salt (hex):", salt_utente.hex())
print("Hash (hex):", hash_utente.hex())
print("Login corretto:", verifica_password("SuperSegreta2026!", salt_utente, hash_utente))  # True
print("Login errato:  ", verifica_password("PasswordSbagliata", salt_utente, hash_utente))  # False
```

---

## 3. 🌐 Architettura di Sicurezza Web (Cap. 3)

### 🔒 HTTPS / TLS e Certificati Digitali (Anti-MitM)
Senza cifratura, il traffico HTTP attraversa router e ISP intermedi esposti ad attacchi **Man-in-the-Middle (MitM)**, in cui un nodo malevolo intercetta la connessione e si spaccia per il server reale.

#### 🔄 Flusso dell'HTTPS Handshake
1. **Client Hello:** Il browser invia i metodi crittografici supportati e un numero casuale ($R_c$).
2. **Server Hello & Certificato:** Il server risponde con i propri metodi, un proprio numero casuale ($R_s$) e il **Certificato Digitale** (contenente: dominio, nome della *Certification Authority*, chiave pubblica RSA del server e firma digitale).
   * *Validazione Anti-MitM:* Il client verifica l'integrità interna del certificato tramite la chiave pubblica del server e controlla che il certificato sia stato emesso da una **Certification Authority (CA)** presente tra le *Trusted Root CA* del browser.
3. **Premaster Secret:** Il client genera un segreto casuale di `48 byte` (`384 bit`), lo cifra con la chiave pubblica del server e lo invia.
4. **Master Secret e Chiavi di Sessione:** Client e server calcolano indipendentemente il **Master Secret** (`384 bit`, mai trasmesso in rete) combinando *Premaster Secret*, $R_c$ e $R_s$. Il Master Secret viene diviso in **tre chiavi operative da 128 bit**:
   * **Chiave AES:** Cifra il traffico effettivo della sessione.
   * **Starting Variable (IV):** Inizializza il *block chaining* AES, impedendo attacchi basati su *crib* (porzioni di testo noto come gli header HTTP standard).
   * **MAC Key (*Message Authentication Code*):** Genera un *keyed hash* per ogni messaggio prima della cifratura, impedendo a un attaccante MitM di alterare o iniettare pacchetti.

> **⚠️ Attacchi di Downgrade:** Intercettare il clic iniziale su un link per forzare una connessione HTTP in chiaro invece di HTTPS. La contromisura strutturale è imporre HTTPS su tutto il sito (es. tramite HSTS).

### 🕵️ Perimetro delle Vulnerabilità Trattate nel Libro
* **Livello Crittografico (Cap. 1):** Attacchi a cifrari deboli (*brute-force*, *crib*, *known-plaintext*, analisi delle frequenze) e *timing attack* implementativi.
* **Livello Credenziali (Cap. 2):** Collisioni su MD5, furto di tabelle in chiaro, dizionari offline e *hash chaining*.
* **Livello Trasporto/Protocollo (Cap. 3):** Impersonificazione del server (*MitM*) e *downgrade* HTTP/HTTPS. *(Nota: vulnerabilità applicative come SQL Injection, XSS o gestione cookie non sono trattate in questi capitoli, ma operano al livello superiore dell'input/output applicativo).*

---

## 4. ✅ Checklist Operativa di Difesa

* [ ] **Principio di Kerckhoffs:** Non affidarsi mai alla segretezza dell'algoritmo; usare standard pubblici verificati (AES, RSA, SHA-256) e proteggere solo le chiavi.
* [ ] **Cifratura Ibrida:** Negoziare la chiave di sessione con crittografia asimmetrica (RSA/ECC) e cifrare i dati con crittografia simmetrica (AES).
* [ ] **Block Chaining + IV Casuale:** Evitare pattern ripetitivi nei blocchi cifrati per neutralizzare l'analisi delle frequenze e i *crib*.
* [ ] **Integrità + Confidenzialità:** Affiancare sempre un **MAC** (*Message Authentication Code*) alla cifratura per rilevare manomissioni dei pacchetti.
* [ ] **HTTPS End-to-End & Validazione CA:** Forzare HTTPS su ogni risorsa e verificare sempre la catena di fiducia dei certificati.
* [ ] **Zero Password in Chiaro:** Salvare esclusivamente hash crittografici delle password.
* [ ] **Salt Univoco + Iterative Hashing:** Usare sempre un salt casuale per singolo utente abbinato a funzioni lente/iterative (PBKDF2, bcrypt, Argon2id).
* [ ] **Rate Limiting al Login:** Bloccare temporaneamente gli account/IP dopo pochi tentativi falliti per fermare gli attacchi a dizionario online.
* [ ] **Abbandonare MD5 e SHA-1:** Usare funzioni moderne resistenti alle collisioni (`SHA-256` / `SHA-3`) per verificare l'integrità dei file.