# Saytre HA System technical documentation
Questa documentazione descrive le variabili ed il loro funzionamento.

### SIGNATURE
Rappresenta il numero univoco con cui il sistema trova i suoi ordini. Non cambiarlo in corso d'opera, altrimenti il sistema non è in grado di gestire gli eventuali suoi ordini aperti. Inoltre usa questo codice per crearsi la libreria dagli ordini storici. Se si cambia il numero lui non trova gli ordini storici e parte da zero con una nuova libreria. Pessima idea. Default 18000
###COMMENT
Rappresenta il commento presente nell'ordine. Viene utilizzato per ricercare gli ordini in [Myfxbook.com](http://www.myfxbook.com). Attraverso l'analyze del sito è possibile analizzare solo gli ordini di questo sistema. Viene salvato anche sul webServer, ma per ora non ha scopo, lì.