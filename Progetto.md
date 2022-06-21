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
    * `CARTELLARICORSIVA 'a'`
    * `INTESTAZIONE_REPORT " \t  !--REPORT  FILE--!\n" ` (utilizzata per creare il report)
    * `MESSAGGIOAIUTO "\nLista comandi opzione\n\t-c restituisce il numero di caratteri; \n\t -o restituisce il nome del proprietario; \n\t -d restituisce la data dell'ultima modifica;\n -l restituisce il numero di righe;\n\t -s restituisce la dimensione del file;\n -p restituisce i permessi del file;\n\t -a analizza tutti i file di una cartella\n\t -r crea un report con tutti i dettagli su un nuovo\n\t -a crea un report con i dettagli di tutti i file contenenti nella cartella\n";`Messaggio di aiuto che viene lanciato quando l'utente sbaglia parametro.
    * `MESSAGGIOERROREPERCOSOFILE "ERRORE inserire un percorso ad un file\n"`
  * `"utility.h"` (per utilizzare le funzioni)
 * `"utility.h"` ([vai al codice](https://github.com/BrachettaMatteo/So2022/blob/main/fileInformation/library/utility.h))
    * **Macro** 
      * `MAX_DIM_FILEPATH 200` dimensione massima che il filepath puo raggiungere
      * `MAX_BUFFER 10000` dimensione massima che il buffer puo raggiungere
      * `MAX_DIM_PERMESSI 32` dimensione massima della stringa che conterrà i permessi
      * ` PERCORSOREPORTCARTELLA "./reportAnalisi.txt"` percorso report della cartella
    * `<stdio.h>` utilizzata per richiamare le funzioni principali (printf,ecc)
    * `<time.h>` utilizzata per creare data di creazione report e la data di ultima modifica.
    * `<string.h>` utilizzata per operazioni con le stringhe
    * `<errno.h>` utilizzata per gestire i messaggi di errore
    * `<pwd.h>` utilizzata per determinare il nome del proprietario del file 
    * `<sys/types> <sys/stat.h> <fcntl.h>` utilizzata per System Call input
    * `<stdlib.h>` utilizzata per malloc 

 ## Funzioni
 Di seguito verrano elencate le funzione divisi per i relativi file dove sono implementate.
   ### `config.c` 
[Vai al codice](https://github.com/BrachettaMatteo/So2022/blob/main/fileInformation/library/config.c)
 ``` c    
 // permette di gestire la configurazione con parametro aggiuntivo
 
int configurazioneParametri( char *filepath, char **opzione);


//permette di gestire la configurazione di default, ovvero senza opzioni

int configurazioneDefault(char *pathFile);
```
### `opzioni.c`
 [Vai al codice](https://github.com/BrachettaMatteo/So2022/blob/main/fileInformation/library/opzioni.c)
 ``` c  
 // permette di gestire la configurazione con parametro aggiuntivo
char *opzioneC(char *pathfile);

// gestisce l'opzione -o, quindi stampera il nome del proprietario 
char *opzioneO(char *pathfile);

// gestisce l'opzione -d, quindi stampera la data dell'ultima modifica;
char *opzioneD(char *pathfile);

//gestisce l'opzione -l, quindi stampera il numero di righe;
char *opzioneL(char *pathfile);

// gestisce l'opzione -s, quindi stampera  la dimensione del file;
char *opzioneS(char *pathfile);

// gestisce l'opzione -p, quindi stampera  i permessi del file;
char *opzioneP(char *pathfile);

// gestisce l'opzione  -r crea un report con tutti i dettagli  su un nuovo file chiamato report.txt
int opzioneR(char *pathfile);
```
### `utility.c` 
[Vai al codice](https://github.com/BrachettaMatteo/So2022/blob/main/fileInformation/library/utility.c)
 ``` c  

// determina la dimensione del file in byte
int dimensioneFile(char *pathFile);

// determina il numero di righe
int numeroRighe(char *pathFile);

// determina il nome del proprietario
char *nomeProprietario(char *pathFile);

// permette di detreminare il numero dei caratteri del file
int numeroCaratteri(char *pathFile);

// retituisce i permessi del file
char *permessi(char *pathFile);

// determina l'ultima modifica fatta
time_t dataUltimaModifica(char *pathFile);

//determina se il percorso è corretto, ovvero verifica se il file esiste o meno
int checkPath(char *pathFile);
```