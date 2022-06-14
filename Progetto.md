## Struttura
 il progetto è diviso nella seguente struttura:
* `library`  conterrà tutti i `file.h` del progetto
  * `config.h` ->  contiene la dichiarazione delle funzioni della configurazione.
  * `fileInformation.h` 
  * `opzioni.h` -> contiene la dichiarazione delle funzioni che riguardano le opzioni del progetto
  * `utility.h`-> contiene la dichiarazione delle funzioni che vengo richiamate durante l'opzioni del progetto
* `src` conterrà tutti i `file.c` del progetto
  * `config.c`
  * `fileInformation.c` 
  * `opzioni.c`
  * `utility.c`
* `FileXTest` conterrà dei file di pova per vedere il funzionamento del progetto
## Librerie
 per il progetto sono state utilizzate librerie esterne e dichiarate delle macro nel dettaglio:
* `opzioni.h` ([vai al codice](https://github.com/BrachettaMatteo/So2022/blob/main/fileInformation/library/opzioni.h))
  * **Macro** (vengono utilizzate per dichiarare le varie opzioni ovvero: `[-c ; -o ; -d ; -l ; -s ; -p ; -r]`)
    * `NUMERO_CARATTERI 'c' `
    * `PROPRIETARIO 'o'`
    * `ULTIMA_MODIFICA 'd'`
    * `NUMERO_RIGHE 'l'`
    * `DIMENSIONE 's'`
    * `PERMESSI 'p'`
    * `REPORT 'r'`
    * `INTESTAZIONE_REPORT " \t  !--REPORT  FILE--!\n" ` (utilizzata per creare il report)
  * `"utility.h"` (per utilizzare le funzioni)
 * `"utility.h"` ([vai al codice](https://github.com/BrachettaMatteo/So2022/blob/main/fileInformation/library/utility.h))
    * **Macro** 
      * `MAX_SIZE_FILEPATH 200` dimensione massima che il filepath puo raggiungere
      * `MAX_BUFFER 10000` dimensione massima che il buffer puo raggiungere
      * `MAX_SIZE_PERMISSIONS 30` dimensione massima della stringa che conterrà il i permessi
    * `<stdio.h>` utilizzata per richiamare le funzioni principali (printf,ecc)
    * `<time.h>` utilizzata per creare data di creazione report e la data di ultima modifica.
    * `<string.h>` utilizzata per operazioni con le stringhe
    * `<errno.h>` utilizzata per gestire i messaggi di errore
    * `<pwd.h>` utilizzata per determinare il nome del proprietario del file 
    * `<sys/types> <sys/stat.h> <fcntl.h>` utilizzata per System Call input
    * `<stdlib.h>` utilizzata per malloc 

 