
Progetto realizzato per il corso di laboratorio sistemi operativi dell'università di camerino.

**Componenti del gruppo:**
* Brachetta Matteo brachetta.matteo@studenti.unicam.it
* Maiellaro Giuseppe maiellaro.giuseppe@studenti.unicam.it
## Descrizione

**Presentazione progetto:** [vai alla presentazione](https://github.com/BrachettaMatteo/fileInformation/blob/main/doc/PresentazioneFileInformation.pdf)

Il programma dato un percorso di un file in input, esamina il file e restituisce il seguente output:
``` bash

                FILEINFORMATION 

PATHFILE: /LabSO/So2022/fileInformation/FileXTest/prova1.txt 
NUMERO CARATTERI: 88 
NOME PROPRIETARIO: user 
NUMERO RIGHE: 7 
DIMENSIONE FILE: 88  bytes
DATA ULTIMA MODIFICA:10/6/2022 15:00 
PERMESSI: WRITE READ  
```
può essere eseguito anche accompagnato con uno dei parametri parametri [[elenco parametri](#Opzioni)]

Funzione report: con l'opzione -r è possibile creare un report, ovvero un file di testo chiamato report.txt, con l'inserimento di tutte i dati ricavati.

## Esecuzione 

Il progetto implementa il file cmake utile per compilare il progetto, eseguire i comandi sotto elencati

### Preparazione
[Posizione di partenza `./fileInformation`]
``` bash
mkdir build
cd build
cmake ..
cmake --build .
```
### Esecuzione
[Posizione attuale `./fileInformation/build`]
``` bash
./fileInformation  [option]... [filepath]...
```
### Opzioni
``` bash
./fileInformation [option]... [filepath]...
```
- `-c` restituisce il numero di caratteri;
- `-o` restituisce il nome del proprietario;
- `-d` restituisce la data dell'ultima modifica;
- `-l` restituisce il numero di righe;
- `-s` restituisce la dimensione del file;
- `-p` restituisce i permessi del file;
- `-r` crea un report con tutti i dettagli  su un nuovo file chiamato report.txt
- `-a` crea un report con i dettagli di tutti i file della cartella
