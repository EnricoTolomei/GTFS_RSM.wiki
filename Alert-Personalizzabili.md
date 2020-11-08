Il programma è in grado di rilevare le "violazioni istantanee" in base a delle regole scritte su dei file di testo (all'interno della cartella `Config\Regole_Alert`) e di riportarlo nel relativo tab; gli alert del file **`Garantite.txt`** sono riportati nel tab **`Garantite`**

Ogni violazione è rappresentata da una riga contenente le seguenti informazioni
Linea|Giorno|Da|VetturaDa |VetturaA
------------- | -------------| -------------| -------------|-----------------------------


Continuando ad analizzare le linee garantite ai disabili, le vetture **senza pedana** sono quelle della serie **5xxx**, per cui si avrà una violazione se un bus di quella serie è utilizzato su una delle linea garantitea.

_Il fle contenete gli alert deve indicare la situazione anomale per cui la regola per la linea **H** sarà_
Linea|Giorno|Da|VetturaDa |VetturaA
------------- | -------------| -------------| -------------|-----------------------------
**H**|      0-1-2-3-4-5-6|          00:00|    23:59|         5000|    6000

con questa regola stiamo dicendo che se nella linea H in un qualsiasi giorno della settimana(0-1-2-3-4-5-6) in qualsiasi orario (dalle 00:00 a 23:59:59) è rilevata una vettura della serie 5xxx (matricola compresa tra 5000 e 6000) allora segnala l'errore nel relativo tab


Ripetendo lo stesso discorso per le altre linee si ottiene

Linea|	Giorno|			Da|		A|      VetturaDa|  VetturaA
-|-|-|-|-|-
H|      0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
81|		0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
85|     0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
90|     0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
170|    0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
490|    0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
44|     0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
46|     0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
60|     0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
360|    0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
80|     0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
590|    0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
87|     0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
671|    0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
664|    0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
558|    0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
20|     0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
786|    0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
781|    0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
990|    0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
72|     0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
73|     0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
74|     0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000
542|    0-1-2-3-4-5-6|  00:00|  23:59|  5000|       6000

che corrisponde al file Garantite.txt

***

E' possibile scrivere altri file di "alert istantaneo personali" per verificare che,ad esempio, su alcune linee siano utilizzate solo vetture lunghe/corte oppure a 2 porte o elettriche è semplice: basta riportare le violazioni in un file e salvarlo nella cartella `Config\Regole_Alert` ed al riavvio del programma il nuovo tab apparirà automaticamente.


E' possibilie usare il usare il carattere `*` per indicare tutte le linee.
Es.: Per sapere se sta circolando la vettura **4105** basta scrivere un nuovo file la seguente regola

Linea|	Giorno|			Da|		A|      VetturaDa|  VetturaA
-|-|-|-|-|-
*|      0-1-2-3-4-5-6|  00:00|  23:59|  **4105**|       **4105**


