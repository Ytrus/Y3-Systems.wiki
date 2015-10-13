Questo documento inizia dalla versione 0.3.2. Le modifiche precedenti sono visibili solo attraverso il versioning git.
## ver. 0.3.2
Inseriti 2 nuovi filtri: min_SL_Distance e OpenHours.
Modificata la libreria in addOrderToHistory(), che aveva un problema sul setAsSeries dell'historicPips Array.
Modificata la partenza del bot in assenza di history: ora se non ho un numero di trade pari ad almeno 9, spengo i lotti completamente. Da 9 in poi la AMA inizia a calcolare la libreria e, a quel punto, è lei a decidere dove e quando aprire.