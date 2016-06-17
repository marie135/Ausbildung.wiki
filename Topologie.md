##Definition
Als Topologie bezeichnet man die Struktur der Verbindungen mehrerer Geräte um Daten auszutauschen. Wichtig für die Ausfallsicherheit ist, dass es mehrere Ersatzwege gibt, falls eine Leitung ausfällt. Man unterscheidet physikalische und logische Topologien, die in einem Netzwerk nicht gleich sein müssen. Physikalische Topologien beschreiben den Aufbau der Netzwerkkabelung und logische Topologien den Datenfluss zwischen den Endgeräten.

##Kennwerte
+ **Durchmesser**: Maximale direkte Verbuindung zwischen zwei Knoten (in *Hops*). Je größer der Durchmesser desto länger die Transferzeit.

+ **Grad**: Anzahl der Links (Verbindungen) pro Knoten. Vorteilhaft ist es, wenn alle Knoten die gleiche Anzahl haben und je höher der Grad ist, desto teurer ist es meistens.

+ **Bisektionsweite**: Maß für die Leistungsfähigkeit (minimale Anzahl an Links die durchschnitten werden müssen um aus einer Topologie zwei zu machen. Je niedriger die Bisektionsweite desto schlechter für den Zeitbedarf.

+ **Symmetrie**: Bei symmetrischen Topologien haben alle Knoten die gleiche Anzahl an Links und damit die gleichen Eigenschaften. Also ist es egal von wo man drauf guckt, es sieht gleich aus.

+ **Skalierbarkeit**: Kleinste Anzahl an Knoten/Links die man zu einer Topologie hinzufügen kann ohne das es negative Auswirkungen hat.

+ **Konnektivität**: Minimale anzahl von Knoten/Links die durchtrennt werden müssen bis nichts mehr funktioniert. Je höher die Konnektivität ist, desto ausfallsicherer ist das Netz.

##physikalische Topologien
+ **Punkt-zu-Punkt-Topologie**: Zwei Geräte sind direkt miteinander verbunden. (Grundlage)
+ **Stern-Topologie**: Jedes Gerät ist mit einem Hub/Switch verbunden, aber nicht untereinander. Hub/Switch sind das Zentrum.
+ **Ring-Topologie**: Jedes Gerät ist mit zwei anderen verbunden.
+ **Bus-Topologie**: Alle Geräte mit selben übertragungsmedium (Bus) verbunden, nur einer kann senden (nicht zwei gleichzeitig)
+ **Baum-Topologie**: Mehrere Stern Topologien miteinander vernetzt, hierachisch
+ **Vermaschtes Netz**: Ein Gerät ist mit mehreren oder allen anderen Geräten Verbunden. 
+ **Zell-Topologie**: Ohne Kabel (WLAN)
+ **Hybride Topologien**: Mehrere Topologien in einem
