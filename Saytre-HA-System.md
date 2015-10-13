# Saytre HA System technical documentation
Questa documentazione descrive le variabili ed il loro funzionamento.

### SIGNATURE
Rappresenta il numero univoco con cui il sistema trova i suoi ordini. Non cambiarlo in corso d'opera, altrimenti il sistema non è in grado di gestire gli eventuali suoi ordini aperti. Inoltre usa questo codice per crearsi la libreria dagli ordini storici. Se si cambia il numero lui non trova gli ordini storici e parte da zero con una nuova libreria. Pessima idea. Default 18000
###COMMENT
Rappresenta il commento presente nell'ordine. Viene utilizzato per ricercare gli ordini in [Myfxbook.com](http://www.myfxbook.com). Attraverso l'analyze del sito è possibile analizzare solo gli ordini di questo sistema. Viene salvato anche sul webServer, ma per ora non ha scopo, lì.
###STARTING HOUR
Rappresenta l'orario di inizio attività. Il sistema inizia a lavorare a quest'ora. La prima ora rappresenta SEMPRE il massimo ed il minimo di giornata, quindi il sistema, per la sua logica interna, non trada MAI in questa barra. In pratica se si indicano le 09:00 il sistema inizierà a tradare dalla barra successiva (nell'esempio, considerando barre H1, potrà aprire trades dalle 10:00 in poi). Il sistema inizia a considerare il massimo ed il minimo di giornata A PARTIRE DA QUESTA ORA. se si vuole avere una situazione di trading corretta lungo le 24 ore, indicare 00:00.
###ENDING HOUR
Rappresenta l'orario di fine attività. Passato questo orario il sistema non apre più trades e non aggiorna più i massimi ed i minimi di giornata. Ad esempio impostandolo a 17:00 l'ultima barra in cui aprirà trades sarà quella delle 16:00. Appena apre la barra delle 17:00 il sistema si disattiva. Il sitema TERMINA L'ANALISI DEI MASSIMI E DEI MINIMI a quest'ora. Se si vuole tradare sulle 24 ore con valori corretti impostare questo orario a 23:59.
###MIN. STOP LOSS DISTANCE
E' la distanza minima a cui deve trovarsi lo Stop Loss. Se lo stop loss è più vicino del valore indicato, la posizione non viene aperta. Il settaggio si è reso necessario perchè alcune posizioni vengono aperte con SL molto vicino e si rivelano per la maggior parte perdenti.
###OPEN HOURS
E' l'elenco delle ora nelle quali è concesso aprire posizioni. Ovviamente questi orari DEVONO ESSERE INCLUSI NEL RANGE TRA STARTING HOUR ed ENDING HOUR, altrimenti vengono ignorate.