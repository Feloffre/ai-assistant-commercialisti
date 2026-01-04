# 🔍 Deep Search - Applicazione di Ricerca Avanzata File

## Descrizione

Deep Search è un'applicazione web moderna per effettuare ricerche avanzate in cartelle del file system. Permette di cercare file per nome, estensione e contenuto con funzionalità avanzate come regex e case sensitivity.

## Funzionalità

### ✨ Caratteristiche Principali

- **Selezione Cartella**: Seleziona qualsiasi cartella dal tuo file system
- **Ricerca Ricorsiva**: Scansione profonda di tutte le sottocartelle
- **Ricerca per Nome**: Trova file per nome o estensione
- **Ricerca nel Contenuto**: Cerca parole chiave all'interno dei file di testo
- **Modalità Regex**: Utilizza espressioni regolari per ricerche avanzate
- **Case Sensitive**: Opzione per ricerche sensibili alle maiuscole/minuscole
- **Statistiche in Tempo Reale**: Visualizza il numero di file trovati, cartelle analizzate e tempo di ricerca
- **Interfaccia Moderna**: UI responsive e intuitiva

### 🎯 Opzioni di Ricerca

1. **Case Sensitive**: Attiva la sensibilità alle maiuscole/minuscole
2. **Cerca nel Contenuto**: Estende la ricerca al contenuto dei file di testo
3. **Modalità Regex**: Abilita l'uso di espressioni regolari

## Come Utilizzare

### Requisiti

- Browser moderno (Chrome 86+, Edge 86+, Opera 72+)
- File System Access API supportata

### Istruzioni

1. **Apri l'applicazione**: Apri il file `deep-search.html` nel browser
2. **Seleziona una cartella**: Clicca su "📁 Seleziona Cartella" e scegli la cartella da analizzare
3. **Attendi la scansione**: L'app eseguirà automaticamente una scansione completa
4. **Effettua la ricerca**:
   - Inserisci il termine di ricerca nella barra di ricerca
   - Seleziona le opzioni desiderate
   - Clicca su "🔎 Avvia Ricerca" o premi Invio

### Esempi di Ricerca

#### Ricerca Base
```
query: documento.pdf
```
Trova tutti i file che contengono "documento.pdf" nel nome o nel percorso.

#### Ricerca per Estensione
```
query: \.pdf$
opzioni: [Modalità Regex]
```
Trova tutti i file PDF.

#### Ricerca nel Contenuto
```
query: fattura
opzioni: [Cerca nel contenuto]
```
Trova tutti i file di testo che contengono la parola "fattura".

#### Ricerca Avanzata con Regex
```
query: file_[0-9]{3}\.txt
opzioni: [Modalità Regex]
```
Trova file come `file_001.txt`, `file_123.txt`, etc.

## Dettagli Tecnici

### Tecnologie Utilizzate

- **HTML5**: Struttura semantica
- **CSS3**: Styling moderno con gradients e animazioni
- **JavaScript (ES6+)**: Logica applicativa
- **File System Access API**: Accesso al file system del browser

### Tipi di File Supportati per Ricerca nel Contenuto

L'app può cercare nel contenuto dei seguenti tipi di file (< 1MB):

- File di testo (.txt)
- Codice sorgente (.js, .ts, .jsx, .tsx, .py, .java, .c, .cpp, .h)
- Web (.html, .css, .xml)
- Configurazione (.json, .yml, .yaml, .ini, .cfg, .conf)
- Documentazione (.md)
- Log (.log)

### Limitazioni

- La File System Access API è supportata solo su browser moderni (Chrome, Edge, Opera)
- La ricerca nel contenuto è limitata a file di testo < 1MB
- Le prestazioni dipendono dal numero di file nella cartella selezionata

## Sicurezza e Privacy

- **Esecuzione Locale**: Tutta l'elaborazione avviene nel browser
- **Nessun Server**: Nessun dato viene inviato a server esterni
- **Permessi Espliciti**: L'utente deve autorizzare esplicitamente l'accesso alle cartelle

## Compatibilità Browser

| Browser | Versione Minima | Supportato |
|---------|----------------|------------|
| Chrome  | 86+            | ✅ Sì      |
| Edge    | 86+            | ✅ Sì      |
| Opera   | 72+            | ✅ Sì      |
| Firefox | -              | ❌ No*     |
| Safari  | -              | ❌ No*     |

*Firefox e Safari non supportano ancora la File System Access API

## Roadmap Future

- [ ] Esportazione risultati in CSV/JSON
- [ ] Filtri avanzati (dimensione file, data modifica)
- [ ] Preview dei file trovati
- [ ] Salvataggio ricerche preferite
- [ ] Supporto per altri browser tramite polyfill

## Licenza

Parte del progetto AI Assistant per Commercialisti di Federico Loffredo

## Supporto

Per problemi o suggerimenti, apri una issue nel repository.
