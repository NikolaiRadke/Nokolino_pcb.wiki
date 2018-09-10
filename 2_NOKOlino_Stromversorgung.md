# Teil 2: Stromversorgung  
  
NOKOlino stillt seinen Hunger mit einem **1000mAh-Akku**, der über das **Lademodul** aufgeladen wird. Akku und Modul haben ensprechende Überlade- und Überlastungsschutzschaltungen und sind somit sicherer als jede günstige Powerbank, also keine Angst. Ein Step-Up, wie bei NOKO braucht NOKOlino nicht. Der Akku liefert über ca. 60 Stunden eine Spannung von 4,2 bis 2,5V, bevor die Schaltung ihn abriegelt. Der ATtiny läuft bereits ab 1,8V und das MP3-Modul verweigert erst ab 3,3V seinen Dienst. Von dort bis 2,5V sind es nur einige Minuten, daher warnt NOKOlino etwa eine Stunde vorher, bei 3,5V, mit einem *Piep*.  

### USB-Port und Schalter  

Diese Kombination wird NOKOlinos Schnittstelle zur Außenwelt. Zuerst soll der Schalter auf die Rückseite der USB-Platine mit dem **Klebstoff** geklebt werden. Mit gutem Zwei-Komponentenkleber hält das für immer, braucht aber auch 12 Stunden zum Aushärten. Mit schnellklebendem Zwei-Komponentenkleber dauert das ganze nur 20 Minuten, hält aber ähnlich gut. Eine Frage der verfügbaren Zeit. Aufpassen, dass kein Klebstoff in den Port und in den Schalter kommt! Dazu ist es hilfreich, einfach ein Micro-USB-Kabel einzustecken. Beim Fixieren für die Wartezeit darauf achten, dass der Schalter nicht gequetscht wird.    

![NOKOlino USB Port und Schalter](http://www.nikolairadke.de/NOKOlino_2/schalter.png)  

Die **Schalterkabel** werden nun auf ca. **5 cm**, je nach Designvorstellung, gekürzt und an den mittleren und einen der äußeren Pins gelötet am Schalter, je nach gewünschter Einschaltstellung. Die anderen Enden kommen an der Platine an die **On/Off**-Pins, welches Kabel wo liegt, ist dabei unwichtig. Anschließend werden noch **USB+** und **USB-** der Platine an, je nach Ausführung, **VIN** oder **VBUS** (was auch immer das bedeutet) und **GND** angelötet. 

Optional kann die Kombination nun mit etwas breitem Schrumpfschlauch oder Isolierband geschützt werden. Aber auch ohne dieses Schutzes hat sich NOKOlino dank Füllwatte als seeehr robust erwiesen.  
  
### Akku

Auf der Rückseite der Hauptplatine wird nun der Akku angebracht. der Stecker am Akku kann mit einem Seitenschneider entfernt, die Kabel etwas gekürzt und an die Anschlusstellen entsprechend der Beschriftung gelötet werden. Der Akku selbst wird mit Montageband versehen und auf die Rückseite geklebt. Daher müssen die Pins dort gekürzt werden. Es ist wichtig, dass der Akku **auf keinen Fall von den Pins durchstochen** wird - LiPo-Akkus sind die wirkliche Monster! 
  
![NOKOlino Akku](http://www.nikolairadke.de/NOKOlino_2/akku_anschluss.png)  

**Hinweis:** Die LEDs des Lademoduls können durch den Stoff scheinen. So kann man sehen, ob NOKOlino noch geladen wird. Wen das stört, kann sie mit etwas Textil- oder Isolierband abkleben.  
  
### Und weiter

Jetzt sollte die Stromversorgung stehen. Wird ein Kabel am Port angeschlossen, sollte am Lademodul eine Lampe angehen: rot für geladen oder blau für aufgeladen. Zeit, NOKOlino zu erwecken und den Schalter umzulegen. Ein paar Sekunden warten (niemand ist sofort wach!) und eine Taste gedrückt - Du bist fast fertig, NOKOlino! 
  
Es geht zu [Teil 3: Abschließende Arbeiten](3_Abschliessende_Arbeiten)  