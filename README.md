# Tombola
web app per le schede di una tombola 

Consideriamo la tombola tradizionale:
- 90 numeri estraibili, senza reinserimento.
- 6 giocatori.
- 2 schede per giocatore, quindi 12 schede complessive.
- 15 numeri per scheda, distribuiti su 3 righe da 5 numeri.
- L'ambo si realizza quando vengono estratti 2 numeri appartenenti alla stessa riga.
Ogni giocatore dispone quindi di 6 righe, ciascuna delle quali contiene $\binom{5}{2}=10$ possibili ambi, per un totale di 60 combinazioni favorevoli per giocatore, al netto di eventuali ambi duplicati sulle due schede.

Dopo le prime due estrazioni, la probabilità che un determinato giocatore realizzi un ambo, in assenza di combinazioni duplicate, è:

$$
P=\frac{60}{\binom{90}{2}}
=\frac{60}{4005}\approx 1{,}498\%
$$
