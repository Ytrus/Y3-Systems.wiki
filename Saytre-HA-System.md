# Saytre HA System technical documentation
Questa documentazione descrive le variabili ed il loro funzionamento.

### SIGNATURE
Rappresenta il numero univoco con cui il sistema trova i suoi ordini. Non cambiarlo in corso d'opera, altrimenti il sistema non è in grado di gestire gli eventuali suoi ordini aperti. Inoltre usa questo codice per crearsi la libreria dagli ordini storici. Se si cambia il numero lui non trova gli ordini storici e parte da zero con una nuova libreria. Pessima idea. Default 18000
###COMMENT
Rappresenta il commento presente nell'ordine. Viene utilizzato per ricercare gli ordini in [Myfxbook.com](http://www.myfxbook.com). Attraverso l'analyze del sito è possibile analizzare solo gli ordini di questo sistema. Viene salvato anche sul webServer, ma per ora non ha scopo, lì.
###STARTING HOUR
Rappresenta l'orario di inizio attività. Il sistema inizia a lavorare a quest'ora. La prima ora rappresenta SEMPRE il massimo ed il minimo di giornata, quindi il sistema, per la sua logica interna, non trada MAI in questa barra. In pratica se si indicano le 09:00 il sistema inizierà a tradare dalla barra successiva (nell'esempio, considerando barre H1, potrà aprire trades dalle 10:00 in poi)
###ENDING HOUR
Rappresenta l'orario di fine attività. Passato questo orario il sistema non apre più trades e non aggiorna più i massimi ed i minimi di giornata. Ad esempio impostandolo a 17:00 l'ultima barra in cui aprirà trades sarà quella delle 16:00. Appena apre la barra delle 17:00 il sistema si disattiva.