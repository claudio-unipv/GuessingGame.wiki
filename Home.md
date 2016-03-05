# Guessing Game

Si tratta di un semplice gioco che viene utilizzato come base per un'esercitazione
sull'utilizzo di git e github.

**I vincitori del gioco avranno diritto di prelazione sulla scelta dei progetti d'esame.**


## Regole del gioco

Al Guessing Game possono giocare un numero qualunque di giocatori.
Il gioco procede con una successione di round.  In ciascun round si eseguono i seguenti passi:

1. il gestore del gioco chiede a ciascun giocatore un numero segreto nell'intervallo 1-10;
2. il gestore del gioco chiede a ciascun giocatore di indicare un numero nell'intervallo 1-10, cercando
di indovinare i numeri segreti degli altri giocatori;
3. il gestore del gioco assegna un punteggio a ciascun giocatore calcolato come il prodotto tra il numero indicato al punto 2 e il numero degli **altri** giocatori che avevano scelto quello come numero segreto.

I punti ottenuti nei round vengono sommati per determinare il punteggio finale (5 round nel corso dell'esercitazione,
ma potenzialmente un numero superiore durante la valutazione finale).


### Esempio

Ci sono quattro giocatori che scelgono i seguenti numeri segreti:

* G1 sceglie 5;
* G2 sceglie 3;
* G3 sceglie 5;
* G4 sceglie 7.

Poi i quattro giocatori indicano le loro predizioni:

* G1 indica 7;
* G2 indica 5;
* G3 indica 4;
* G4 indica 6.

I punteggi assegnati saranno quindi:

* G1 guadagna 7 punti (ha predetto 7 che è il numero segreto di un giocatore);
* G2 guadagna 10 punti (ha predetto 5 che è il numero segreto di due giocatori);
* G3 e G4 non ottengono nessun punto in quanto le loro predizioni non corrispondono
a nessun numero segreto.


## Esercizio

L'esercitazione prevede i passi descritti nel seguito.

### 1. Clonazione del repository

Utilizzando l'IDE netbeans clonare il progetto tramite il menu `Team -> Remote -> Clone`.

### 2. Creazione di un giocatore

Creare una nuova classe estendendo la superclasse astratta `Player`.
La sottoclasse dovrà essere inizializzata indicando un nome ed un identificativo
(ciascuno studente userà il proprio cognome come nome del giocatore, e il numero di matricola come identificativo).
Si consiglia di utilizzare il numero di matricola anche nel nome della classe (es. Giocatore481123) in modo
che risulti univoco rispetto a quelle degli altri studenti impegnati nell'esercitazione.

Si consiglia di iniziare con un giocatore che implementi una strategia semplice per la scelta dei numeri
(ad esempio una coppia di numeri fissi o generati casualmente, come nella classe di esempio `RandomPlayer`).

Dopo aver terminato la classe, la si dovrà registrare aggiungendo il comando opportuno
nel metodo `knownPlayers` della classe `PlayersRegistry`.

### 3. Pubblicazione del nuovo giocatore.

Verificato il corretto funzionamento del progetto si dovrà procedere con la pubblicazione delle modifiche,
il che avviene:

1. aggiungendo le modifiche introdotte  (`Team->Add`);
1. eseguendo il "commit" (`Team->Commit...`) indicando anche una descrizione delle modifiche;
2. aggiornando la working copy del progetto tramite un "pull" dal repository (`Team->Remote->Pull from upstream`)
3. risolvendo eventuali conflitti tra le modifiche di utenti diversi;
4. eseguendo un "push" verso il repository remoto (`Team->Remote->Push to upstream`).

### 4. Documentazione del giocatore implementato

Si modifichi l' [[Elenco dei Giocatori]] introducendo una breve descrizione del nuovo giocatore.

### 5. Raffinamento della strategia di gioco

Si provi ad implementare una strategia di gioco più complessa per ottenere un punteggio superiore.
Ad esempio, si può fare uso delle informazioni che il gestore del gioco fornisce ai giocatori chiamando
il metodo `lastRoundStatistics` definito nella superclasse `Player`.

Si pubblichi la nuova strategia sul repository remoto come descritto in precedenza e se ne modifichi la descrizione sulla pagina wiki.

Ciascuno studente può pubblicare un giocatore.  Chi lavora in coppia può scegliere se pubblicare un
giocatore condiviso oppure due giocatori distinti.

