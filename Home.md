### Willkommen im openWB_v1.x wiki von hawa-lc4.
Die einzig offizielle wiki zu openWB ist die [snaptec openWB wiki](https://github.com/snaptec/openWB/wiki).

Dies hier ist ein fork der openWB Sourcen von snaptec mit einer Adaption auf meinen Banana-Pi BPI-M2.
Diesen habe ich auf "Raspbian GNU/Linux 9 (stretch)" migriert und darauf die openWB 1.9 installiert.  
Der Zweig [adapt_BPI-M2](https://github.com/hawa-lc4/openWB_v1.x/tree/adapt_BPI-M2) beinhaltet neben Anpassungen an die Hardware des BPI-M2 auch einige funktionelle Änderungen die mir vorteilhafter erscheinen als im Original.  

Der Zweig [adapt_RPI-4B](https://github.com/hawa-lc4/openWB_v1.x/tree/adapt_RPI-4B) beinhaltet ebenfalls Anpassungen an die Hardware des Raspberry Pi 4B sowie die funktionellen Änderungen aus dem Zweig des BPI-M2.
Da der RPI-4B mit dem aktuellen Raspberry OS 'Bookworm' (Debian 12) installiert wurde funktionieren die meisten Python Skripte mit den aktuellem Python Paketen, vor allem pymodbus, nicht mehr.  
Daher wurde hier für den Benutzer 'pi' das aktuell mitgelieferte Python 3.11.2 in einem virtuellen Environment eingerichtet und dieses auf die erforderlichen shell-Skripte angewendet.

Weitere Anpassungen werden zu beiden Zweigen bei Zeiten kommen; `work in progress` .....