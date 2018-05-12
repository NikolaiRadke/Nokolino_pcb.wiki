# Teil 2: Stromversorgung  
  
NOKOlino stillt seinen Hunger mit einem **1000mAh-Akku**, der über das **Lademodul** aufgeladen wird. Akku und Modul haben ensprechende Überlade- und Überlastungsschutzschaltungen und sind somit sicherer als jede günstige Powerbank, also keine Angst. Ein Step-Up, wie bei NOKO braucht NOKOlino nicht. Der Akku liefert über ca. 60 Stunden eine Spannung von 4,2 bis 2,5V, bevor die Schaltung ihn abriegelt. Der ATtiny läuft bereits ab 1,8V und das MP3-Modul verweigert erst ab 3,3V seinen Dienst. Von dort bis 2,5V sind es nur einige Minuten, daher warnt NOKOlino etwa eine Stunde vorher, bei 3,5V, mit einem *Piep*.  


