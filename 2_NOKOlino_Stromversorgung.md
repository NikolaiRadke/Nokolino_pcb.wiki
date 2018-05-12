# Teil 2: Stromversorgung  
  
NOKOlino stillt seinen Hunger mit einem **1000mAh-Akku**, der über das **Lademodul** aufgeladen wird. Akku und Modul haben ensprechende Überlade- und Überlastungsschutzschaltungen und sind somit sicherer als jede günstige Powerbank, also keine Angst. Ein Step-Up, wie bei NOKO braucht NOKOlino nicht. Der Akku liefert über ca. 60 Stunden eine Spannung von 4,2 bis 2,5V, bevor die Schaltung ihn abriegelt. Der ATtiny läuft bereits ab 1,8V und das MP3-Modul verweigert erst ab 3,3V seinen Dienst. Von dort bis 2,5V sind es nur einige Minuten, daher warnt NOKOlino etwa eine Stunde vorher, bei 3,5V, mit einem *Piep*.  

## USB-Port und Schalter  

Diese Kombination wird NOKOlinos Schnittstelle zur Außenwelt. Zuerst soll der Schalter auf die Rückseite der USB-Platine mit dem **Klebstoff** geklebt werden. Mit gutem Zwei-Komponentenkleber hält das für immer, braucht aber auch 12 Stunden zum Aushärten. Mit schnellklebendem Zwei-Komponentenkleber dauert das ganze nur 20 Minuten, hält aber ähnlich gut. Eine Frage der verfügbaren Zeit. Aufpassen, dass kein Klebstoff in den Port und in den Schalter kommt! Dazu ist es hilfreich, einfach ein Micro-USB-Kabel einzustecken. Beim Fixieren für die Wartezeit darauf achten, dass der Schalter nicht gequetscht wird.    

![NOKOlino USB Port und Schalter](http://www.nikolairadke.de/NOKOlino_2/schalter.png)  

