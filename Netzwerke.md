##Allgemein
Ein Netzwerk ist ein Zusammenschluss verschiedener Geräte, die miteinander verbunden sind.

##Osi Modell
![Osi Modell](https://mplsnet.files.wordpress.com/2014/06/osi-model.gif)

Das Osi Modell beschreibt ein Netzwerk auf sieben Ebenen. Die unterste ist die Bit-Übertragung (pysical layer). Dazu gehören zum Beispiel Kabel und Spannungen. Außerdem kann man einen Hub dazu zählen. Ein Hub gibt alle Signale, die er bekommt an alle anderen damit verbundenen Geräte weiter. Ein Tranceiver übersetzt zum Beispiel von Glasfaser auf RS45 und ein Repeater erweitert ein Signal, zum Beispiel WLAN.

Die zweite Ebene heißt Sicherung (Datalink). Dabei gibt es schon logische und nicht wie bei der ersten Ebene ausschließlich physikalische verbindungen. Es geht um Adressierungen und ein Switch kann anders als ein Hub Signale an bestimmte Geräte weiter senden. Dabei spielt die Mac-Adresse eine Rolle, die als Adresse dient.

Die dritte Schicht ist die Vermittlungs-und Paketschicht (Network), wobei es um die Vermittlung von Paketen geht. Hier ist die IP-Adresse von bedeutung. Diese wird innerhalb eines Netzwerkes vergeben und ist quasi der Name, damit eindeutig ist welches Gerät "angesprochen" wird. Dazu gibt es Quality of Service (QoS), was der Priorisierung dient.

In der vierten Ebene nennt sich Transport (transport), wobei es um die Prüfung geht, dass Signale auch in der Reihenfolge ankommen in der sie abgeschickt wurden. Dazu wird zum Beispiel UDP oder TCP verwendet. UDP ist schneller, kann aber nicht so viel wie TCP und wird deshalb zum Beispiel für Internettelefonate genutzt.

Die oberen drei Ebenen gehören alle zu Programmen und lassen sich nicht so klar voneinander abgrenzen wie die unteren.

##Netzwerkarten
In einem Netzwerk können nicht zwei Geräte gleichzeitig ein Signal senden. Deshalb gibt es verschiedene Möglichkeiten wie man dies verhindern kann. Eine Möglichkeit ist, dass wenn zwei gleichzeitig ein Signal senden, beide eine zufällige Zeit abwarten um es dann nochmal zu schicken, da davon ausgegangen wird, dass die zufällige Zeit nicht bei beiden gleich ist. Ein anderen Modell ist, dass es einen Master und Slaves gibt, wobei der Master bestimmt wer ein Signal senden darf. Eine dritte Möglichkeit ist, dass den einzelnen Geräten Prioritäten zugeordnen werden, wobei das Gerät mit der niedrigsten IP-Adresse die höchste Priorität hat. Noch eine andere Möglichkeit ist, dass jedes Gerät einen bestimmten Zeitabschnitt hat, in welchem es senden darf. Das ist jedoch ineffizient, da jedes Gerät die Zeit auch hat wenn es die grade nicht braucht. Dafür ist aber genau deffiniert wie lange es noch dauert, bis es senden kann. 

##Bus
+ ###I^2C
Es gibt einen Master und Slaves. Diese sind durch SCL und SDA Leitungen verbunden. SCL ist die Abkürzung für Signal Clock und ist die Taktleitung für den Bus. SDA steht für Signal Data und ist die Datenleitung. Da es eine Taktleitung gibt handelt es sich um eine Synchrone Datenübertragung. Es ist ein einfaches Prinzip, auf dem CANbus aufbaut. (http://www.cc-zwei.de/wiki/index.php?title=I2C_Bus_Hintergrundwissen)

+ ###CAN
Can ist erweiteres I^2C. Um Fehler zu vermeiden sind Leitungen ummantelt, es gibt mehr Spannung und diffenrenziale Signale, also zwei die voneinander abgezogen werden (siehe Aufzeichnungen).

+ ###LIN
Bei LINbus gibt es nur eine Leitung, weshalb der Takt vorher vorgegeben sein muss, den alle Geräte kennen (asynchrone Signalübertragung)

+ ###SPI
Es gibt einen Master und Slaves, die durch MOSI bzw. MISO Leitungen verbunden sind. MOSI heißt Master Output Slave Input (Signale von Master zu Slave), MISO bedeutet Master Input Slave Output (Signale von Slave zu Master). Außerdem gibt es eine Verbindungsleitung die nur zum ansprechen dient.

##IP-Adressen
IP-Adressen für Heimnetze fangen meistens mit 192.168.0.0 an. Die letzten beiden Stellen gehen bis 255, dabei gibt die 3. Stelle die Anzahl an Netzwerken und die letzt Stelle die Anzahl an Geräten an.

##RJ-Steckverbindungen
+ von FCC (US-amerikanischen Federal Communications Commission) genormt
+ Steckverbindungen für Telekommunikation
+ RJ = registered jack (genormte Buchse)
+ RJ45: Computernetzwerke