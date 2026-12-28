## Tombola

# web app per le schede di una tombola 

1.0 Specifiche
Consideriamo la tombola tradizionale con:
- 90 numeri estraibili, senza reinserimento.
- 6 giocatori.
- 2 schede per giocatore, quindi 12 schede complessive.
- 15 numeri per scheda, distribuiti su 3 righe da 5 numeri.
- almeno 28 numeri distinti sui 30 complessivamente assegnati;
- al massimo 2 numeri comuni alle proprie due schede..
- L'ambo si realizza quando vengono estratti 2 numeri appartenenti alla stessa riga.
Ogni giocatore dispone quindi di 6 righe, ciascuna delle quali contiene $\binom{5}{2}=10$ possibili ambi, per un totale di 60 combinazioni favorevoli per giocatore, al netto di eventuali ambi duplicati sulle due schede.



2.0 Modello matematico

Consideriamo due giocatori, ciascuno con due schede.
- Il giocatore A possiede due schede che complessivamente contengono 30 numeri distinti.
- Il giocatore B possiede due schede che condividono alcuni numeri e, eventualmente, alcune combinazioni di ambo.
Se, ad esempio, nelle due schede di B compare sulla stessa riga la coppia 12–48, questa rappresenta un solo evento favorevole, non due eventi distinti.

Dopo due estrazioni avremmo quindi:
Giocatore	Ambi distinti possibili	Probabilità
A	60	1,498%
B	59	1,473%
Entrambi hanno ricevuto schede generate casualmente, ma la loro concreta configurazione può determinare probabilità differenti.
In termini matematici distinguiamo:
- Probabilità a priori: prima della distribuzione delle schede, tutti i giocatori sono statisticamente equivalenti.
- Probabilità condizionata: dopo la distribuzione, conoscendo le schede, possiamo valutare le probabilità associate alle specifiche configurazioni.
Inoltre, per la vincita del primo ambo, contano anche le combinazioni eventualmente condivise con gli altri cinque giocatori.
Per una singola scheda, la probabilità di non realizzare un ambo dopo \(n\) estrazioni è:

$$
q(n)=\frac{\displaystyle\sum_{k=0}^{3}\binom{3}{k}5^k\binom{75}{n-k}}{\binom{90}{n}}
$$

Si ragiona quindi sull'evento complementare: estrarre al massimo un numero per ciascuna delle tre righe.

Per un giocatore con due schede indipendenti:
$P_{\text{giocatore}}(n)=1-q(n)^2$

Per l'insieme dei sei giocatori, con 12 schede:
$P_{\text{gruppo}}(n)=1-q(n)^{12}$

(Un risultato interessante è dunque che già alla quinta estrazione è più probabile che qualcuno abbia realizzato un ambo piuttosto che nessuno lo abbia ancora realizzato.)

Osserviamo che c'è una distinzione fondamentale tra casualità nella generazione delle schede e probabilità condizionata alla loro effettiva composizione.

L'equiprobabilità nell'assegnazione delle schede non implica necessariamente l'equiprobabilità di vincita per ogni possibile configurazione delle schede assegnate.

2.1.1 Probabilità del primo ambo
| Evento riferito a un determinato giocatore | Probabilità |
|---|---:|
|Vincere da solo |	14,29% |
|Vincere a pari merito	|5,00%|
|Essere tra i vincitori	|19,29%|

2.1.2 Probabilità in funzione delle estrazioni con il vincolo al massimo 2 numeri comuni alle proprie due schede

|Numero estrazioni 	|Probabilità del singolo giocatore |	Probabilità dell'ambo di almeno uno dei 6 giocatori|
|---|:---:|---:|
|1	|0	|0|
|2	|1.5	|8.65|
|3	|4.37|	23.51|
|4|	8.45|	41.11|
|5	|13.53|	58.19|
|6	|19.38|	72.55|
|8|	32.51|	90.55|
|10	|46.14|	97.56|

Confrontiamo i due modelli:
|Evento	|Schede senza vincolo	|Almeno 28 numeri distinti|
|---|:---:|---:|
|Primo ambo in esclusiva	|14,32%|	14,29%|
|Primo ambo anche condiviso|	19,25%	|19,29%|
|Primo ambo simultaneo fra più giocatori	|14,08%	|14,26%|

2.2.1 Terno
Ogni riga da 5 numeri contiene:
\[
\binom{5}{3}=10
\]

possibili terni. Ogni giocatore, disponendo di 6 righe, possiede quindi 60 combinazioni favorevoli.

In questo caso, grazie al vincolo dei 28 numeri distinti, nessun terno può essere duplicato nelle due schede dello stesso giocatore.

La probabilità di realizzare un terno con le prime tre estrazioni è pertanto:
\[
P=\frac{60}{\binom{90}{3}}
=\frac{60}{117480}
\approx 0,0511\%
\]
Adottando lo stesso modello al terno emerge un fenomeno interessante: passando dall'ambo al terno, diminuisce sensibilmente la probabilità di vincite simultanee, mentre aumenta la probabilità individuale di vincere in esclusiva.

Il primo terno viene realizzato mediamente dopo 13,36 estrazioni.

Si può predire una probabilità maggiore di fare terno per un giocatore che abbia già realizzato un ambo, alle successive estrazioni di numeri dopo quella l  ambo realizzato?Sì, e il vantaggio è tutt'altro che trascurabile.

In questo caso passiamo dalla probabilità a priori alla probabilità condizionata al verificarsi dell'ambo.

Le estrazioni rimangono casuali, ma la configurazione delle schede non è più statisticamente equivalente per tutti i giocatori.
Vediamo il vantaggio combiunatorio
Riga del giocatore che ha realizzato un ambo

12


24


37


48


76
Supponiamo che il primo ambo venga realizzato in esclusiva alla quinta estrazione.

Restano 85 numeri da estrarre. Per la riga sulla quale è stato realizzato l'ambo, la probabilità di ottenere immediatamente un terno è:
$P(T\mid A)=\frac{3}{85}\approx3,53\%$

Per ciascuno degli altri cinque giocatori, invece, la probabilità di realizzare un terno alla medesima estrazione è zero.
Applicando il nostro modello combinatorio completo, con almeno 28 numeri distinti per giocatore:
Ulteriori estrazioni dopo l'ambo	Vincitore dell'ambo	Un singolo avversario
1	3,55%	0%
2	7,18%	0,24%
3	10,89%	0,77%
5	18,59%	2,75%
10	39,20%	13,85%
Questi valori rappresentano la probabilità di raggiungere un terno entro il numero di ulteriori estrazioni indicato, indipendentemente da chi lo raggiunga per primo.Questo è forse il dato più interessante.

Sempre nell'ipotesi che l'ambo sia stato vinto in esclusiva alla quinta estrazione:
Vincitore dell'ambo
37,10%

Singolo avversario
11,06%

Probabilità condizionate di vincere il primo terno in esclusiva.
Il vincitore dell'ambo ha quindi una probabilità di vincere il primo terno circa 3,35 volte superiore a quella di ciascun avversario.
Quanto conta la precocità dell'ambo?
Primo ambo in esclusiva alla	Probabilità di vincere anche il terno in esclusiva
2ª estrazione	39,93%
5ª estrazione	37,10%
8ª estrazione	35,25%
Il vantaggio dipende dunque anche dal momento in cui viene realizzato l'ambo.

Possiamo concludere che le vincite successive nella tombola non sono eventi statisticamente indipendenti: aver realizzato l'ambo costituisce un'informazione predittiva significativa rispetto alla possibilità di realizzare il terno.

Ciò non significa che alcuni numeri diventino più probabili di altri, ma che il giocatore si trova in uno stato combinatorio più favorevole.

Il caso particolare della tombola
Con la tombola cambia la geometria del problema: non si considera più una singola riga, ma l'intera scheda di 15 numeri.

Consideriamo due giocatori:
Giocatore A — Ha vinto la cinquina
5 numeri estratti su 15Giocatore B — Non ha vinto la cinquina
12 numeri estratti su 15

È evidente che il giocatore B, pur non avendo realizzato alcuna cinquina, è molto più vicino alla tombola.

Il numero di precedenti vincite non è quindi necessariamente il miglior indicatore della probabilità di realizzare la tombola. Per quest'ultima bisogna considerare quanti numeri mancano su ciascuna delle due schede.
Sarebbe interessante costruire una matrice delle probabilità condizionate:
Vincita già ottenuta	Terno	Quaterna	Cinquina	Tombola
Ambo	P	P	P	P
Terno	—	P	P	P
Quaterna	—	—	P	P
Cinquina	—	—	—	P
Potremmo così misurare quanto ogni vincita precedente costituisca un indicatore predittivo delle successive.
Per verificare quantitativamente questa ipotesi, ho eseguito una simulazione Monte Carlo di 400.000 partite di tombola, mantenendo il modello concordato:
- 6 giocatori con 2 schede ciascuno;
- almeno 28 numeri distinti per giocatore;
- estrazioni casuali senza reinserimento;
- tutti i giocatori rimangono in gara per ciascun premio.
Ho considerato le vincite in esclusiva, distinguendole da quelle a pari merito.
1. Matrice delle probabilità condizionate
La tabella indica la probabilità che lo stesso giocatore vinca un premio successivo, avendone già vinto uno precedente.
Vincita precedente	Terno	Quaterna	Cinquina	Tombola
Nessuna informazione	15,38%	15,74%	15,90%	15,16%
Ambo	37,27%	26,13%	21,12%	17,27%
Terno	—	40,74%	26,52%	18,32%
Quaterna	—	—	38,39%	19,75%
Cinquina	—	—	—	22,34%
La prima riga rappresenta la probabilità a priori, senza informazioni sulle vincite precedenti.
Incremento della probabilità tra vincite consecutive
A priori
Avendo vinto il premio precedente

Ambo → Terno
15,38%

37,27%


Terno → Quaterna
15,74%

40,74%


Quaterna → Cinquina
15,90%

38,39%


Cinquina → Tombola
15,16%

22,34%
Vincere il premio precedente moltiplica la probabilità a priori di vincere quello successivo per:
Successione	Fattore moltiplicativo
Ambo → Terno	× 2,42
Terno → Quaterna	× 2,59
Quaterna → Cinquina	× 2,41
Cinquina → Tombola	× 1,47
Anche nel caso della tombola persiste dunque un vantaggio statisticamente significativo: vincere la cinquina aumenta di circa il 47% la probabilità relativa di vincere anche la tombola.

Tuttavia, il vantaggio si attenua sensibilmente rispetto alle precedenti successioni.
Conclusione
Possiamo individuare nella tombola una sorta di memoria statistica delle vincite precedenti, nonostante il processo di estrazione rimanga casuale.

La memoria non risiede nel meccanismo di estrazione, bensì nello stato progressivo di completamento delle schede.

La simulazione non costituisce una dimostrazione combinatoria esaustiva, ma con 400.000 partite e un margine di errore campionario indicativamente inferiore a ±0,2 punti percentuali per le probabilità condizionate, fornisce una robusta evidenza numerica a sostegno della nostra ipotesi, nelle condizioni assunte.
adotterei la regola «vince chi dichiara per primo», purché la combinazione venga verificata e sia valida.

Regola in caso di vincite simultanee
Se due giocatori dichiarano la vincita in maniera indistinguibilmente simultanea, ricorrerei al sorteggio soltanto in quel caso.

..
Distribuzione dei 12 premi
Probabilità che tutti e sei ricevano almeno un premio40,93%
Nel restante 59,07% dei casi almeno un giocatore rimane senza premi.
Giocatori senza premi	Probabilità
Nessuno	40,93%
Uno	46,81%
Due	11,63%
Tre o più	0,63%
Quanti premi può vincere un singolo giocatore?
0%8%16%24%32%0123456 o più
Ulteriori risultati della simulazione:
- 68,77% di probabilità che almeno un giocatore vinca quattro o più premi nell'intera serata.
- 7,39% di probabilità che entrambe le tombole di uno stesso turno siano vinte dal medesimo giocatore.
- 0,50% di probabilità che un solo giocatore si aggiudichi tutti e quattro i premi di un turno.
Quindi, pur disponendo mediamente di due premi a persona, rimane più probabile che qualcuno finisca la serata a mani vuote piuttosto che tutti ricevano almeno un premio.

Naturalmente la simulazione non considera eventuali differenze individuali nella rapidità con cui i giocatori controllano le schede e dichiarano le vincite.
A — Sei coppie precostituite

Ogni coppia contiene una scheda della serie A e una della serie B, rispettando il vincolo dei 28 numeri distinti.
Coppia 1
A1
B1



Coppia 2
A2
B2



Coppia 3
A3
B3



Coppia 4
A4
B4



Coppia 5
A5
B5



Coppia 6
A6
B6




Ciascun giocatore sceglie una coppia diversa, coordinandosi verbalmente con gli altri.


È una soluzione semplice, naturale e adatta a una tombola conviviale.

- Sei coppie precostituite e identiche su tutti gli smartphone.
- Schede tradizionali da 3 righe e 9 colonne.
- Scelta e conferma definitiva della coppia.
- Marcatura dei numeri mediante tocco.
- Riconoscimento automatico delle combinazioni, dall'ambo alla tombola.
- Gestione dei tre turni senza rigenerazione delle schede.

  Svolgimento della serata
1. Distribuisci lo stesso file ai sei giocatori.potrai distribuire semplicemente questo indirizzo a tutti e sei i giocatori:

https://adlaisantopadre.github.io/Tombola/
2. Ciascuno lo apre con Chrome, sceglie verbalmente una coppia ancora disponibile e la conferma.
3. Durante le estrazioni, ciascun giocatore marca i numeri sulle proprie schede.
4. Al termine di ogni turno, preme Inizia turno successivo: vengono azzerate soltanto le marcature.
Se un numero compare su entrambe le schede, basta marcarlo una volta: l'app aggiorna automaticamente entrambe.
Premi per ciascuno dei tre turni:
1. Ambo
2. Cinquina
3. Prima tombola
4. Seconda tombola
L'applicazione delle schede utilizza HTML, CSS e JavaScript standard, senza dipendenze specifiche da Android.

La scelta della coppia e le marcature vengono memorizzate localmente nel browser. Consiglio quindi di:
- Evitare la navigazione privata.
- Utilizzare lo stesso browser per tutti e tre i turni.
- Non cancellare i dati di navigazione durante la serata.
Per azzerare la tua prova possiamo aggiornare l'app introducendo un pulsante «Azzera serata», protetto da una doppia conferma, che consenta di tornare alla schermata iniziale di scelta delle coppie.



