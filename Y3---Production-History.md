Questa pagina contiene la history delle versioni messe in produzione. Serve a verificare cosa ha fatto un sistema specifico, sapendo da quando è partito.

**27/05/2015:** Messa in produzione ver. 5 del HA_System  
**14/06/2015:** Messa in produzione ver. 7 del HA_System  
**26/06/2015:** messo in produzione HA_Trend_System con medie mobili ottimizzate da Paolone sul GER30  
**02/07/2015:** messo in produzione HA_Trend_System con medie mobili ottimizzate da Paolone su EURUSD, AUDUSD, NZDUSD, GBPUSD  
**30/07/2015:** Sostituito HA_Trend (media ottimizzata) con HA_Trend_AMA solo sul GER30, perchè le performance di luglio lo giustificano, su gli altri simboli no perchè sono uguali a quelle della versione con media ottimizzata  
**21/08/2015:** Stoppato tutto (0.01) escluso HA su GER30 e GBPUSD  
**07/09/2015 14:00:** Sostituiti HA_Trend_AMA e HA col nuovo sistema di generazione della libreria dai trade storici  
**07/09/2015 21:49:** Sostituita la HA_Trend (media_ottimizzata) con HA_Trend_AMA su GBPUSD, perchè le performance sembrano più stabili  
**14/09/2015 00:00:** Messi in produzione i nuovi sistemi con RECOVERY e registrazione ordini su web server  
**17/09/2015:** fermati HA Trend su tutto, esclusi EURUSD e GBPUSD  
**18/09/2015:** Fermati sistemi HA su NZDUSD ed AUDUSD  
**02/10/2015 01:30:** Sostituiti tutti i sistemi HA (GER30, EURUSD, GBPUSD) con nuova libreria che utilizza l'AMA al posto della GAU, ed i valori: Lotti GER30 5, EURUSD e GBPUSD 0.1 - RecoveryStopper: 0.1 - rLoose: 100 - rWin: -50  
**07/10/2015:** Modificati orari di HA System EURUSD in 09:00-17:00 perchè prima delle 10 perde sempre  
**14/10/2015:** messa ver. 0.3.2 con filtri orari e sulla distanza minima dallo SL. Tolti tutti gli HA Trend.  
**26/11/2015:** messa ver. 0.3.4 che aggiunge il protector (in uso a 87/80)