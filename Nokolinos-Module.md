# Module

NOKOlino benötigt einige Module und elektronische sowie mechanische Teile, die hier einzeln aufgeführt werden. Zunächst werden die Module beschrieben. Auf der nächsten Seite folgt eine Liste aller verwendeten Bauteile.

*Fotos: Nikolai Radke*

### ATtiny  
  
![ATtiny](http://www.nikolairadke.de/NOKOlino_2/attiny.png)  
  
Ein Microcontroller aus dem Hause ATMEL, eng verwandt mit den **Arduinos**: Ebenso einfach zu programmieren, robust, stromsparend und sehr SEHR klein - ideal für ein kleines Monster oder andere kleinere Projekte. Für NOKOlino kommen der **ATtiny85** (8kb Flash, 512 Bytes RAM, 512 Bytes EEPROM) oder der **ATtiny45** (4kb Flash, 256 Bytes RAM, 256 Bytes EEPROM) in Frage. Der preisliche Unterschied liegt bei nur wenigen Cent. Die Controller gibt es ab etwa **1€**.  

Programmiert wird auch der ATiny über die Arduino-IDE. Die muss jedoch erst noch entsprechend angepasst werden. Außerdem benötigt er zum Flashen einen Programmierer oder wie in diesem Wiki beschrieben einen **Arduino** (Uno, Nano,...)  

Auch für dieses Wiki gilt: **Es sind keine Programmierkenntnisse nötig**. Die Kompilierung der NOKOlino-Software wird ausführlich auch für Programmierunkundige beschrieben.  
  
### MP3-Modul JQ6500 für V3.0  
  
![JQ6500](http://www.nikolairadke.de/NOKOlino_2/mp3modul.png)  
  
Wie auch bei NOKO verrichtet im NOKOlino ein **JQ6500** seinen Dienst. Allerdings handelt es sich hierbei um die 16P-Variante, also mit 16 statt mit 28 Pins, wie beim JQ6500-28p. Anstelle einer SD-Karte wird hier der moduleigene Flashspeicher verwendet. Die verwendete Variante ist mit **32 MBit**, also **4 MByte** ausgestattet, um das Sprachset zu speichern. Es gibt auch Module mit weniger Speicher, also auf die Speichergröße achten! Wer Pech hat und nur eine **16 MBit**-Variante, also mit **2 MByte** zu ergattern, soll nicht verzagen, es gibt in diesem Repository auch reduzierte Sprachsets.  
  
Bespielt wird das Modul unter Windows über eine attraktive chinesische Oberfläche, für Linux befindet sich ein Tool in diesem GitHub. Es ist auch in dieser Variante ein schreckliches Modul, da es kaum dokumentiert ist. Dafür hat es, im Gegensatz zu seinem großen Bruder, einen effizienten und auch funktionierenden Stromsparmodus. Zu haben sind diese einfach anzusteuernden Module ab **2€**.  
  
### Oder: MP3-Modul JQ8400 für V3.1  
  
![JQ8400](http://www.nikolairadke.de/Nokolino/jq84001.jpg)  
  
Da die JQ6500-Module mit 4 MByte rar werden, git es mit dem **JQ8400** eine Alternative. Es ist der Nachfolger und kommt mit etwas weniger Strom und weniger Pins aus. Bespielt wird es wie ein USB-Stick, eine spezielle Software, wie bei seinem Vorgänger, ist nicht erforderlich. Naja, fast. Windows hat natürlich seine Eigenheiten, doch dazu später. Gibt es ab **2€**.    
  
### Lautsprecher
  
![Nokolino Lautsprecher](http://www.nikolairadke.de/NOKOlino_2/lautsprecher.png)

Damit Nokolino ordentlich Krach machen kann, wird ein VISATON K20.40 **2W 8Ohm** Lautsprecher verwendet. Er hat für seine geringen Maße von **20x40x7,5mm** einen erstaunlich satten Klang, Bauform und Tiefe machen den Einbau in die obere Platine des Nokolinos besonders einfach und platzsparend. Preis pro Stück: ca. **6€**.
  
### Akku  
  
![Nokolino Akku](http://www.nikolairadke.de/NOKOlino_2/akku.png)  
  
Als netzunabhängige Stromversorgung dient ein Lithium-Polymer Akku mit 3,7V und 1000mAh oder 1200mAh, damit sollte Nokolino etwa **60 Stunden** ohne Stromnetz überstehen. Der verwendete Akku hat die Maße 48x30x9mm und verfügt über einen Überlastungsschutz. Zu haben ist er ab etwa **5€**. Es können auch andere Akkus verwendet werden, sie sollten nur nicht größer als 6x5 cm sein, um unter die Hauptplatine zu passen.    
  
### Lademodul TP4056-Protect  

![NOKOlino Lademodul](http://www.nikolairadke.de/NOKOlino_2/lademodul.png)  
  
Geladen wird NOKOlinos Akku über dieses Modul mit **5V, 1A**. Im Gegensatz zu NOKOs TP4056 hat dieses Modul einen Entladeschutz, der bei NOKO durch den Step-Up gewährleistet wird. Dieses Modul kostet aber ähnlich viel bzw. wenig. Es ist ab **1€** zu haben. Aus China gibt es 10 für 2€... Beim Kauf auf die **6 Anschlüsse** achten!  
  
### Micro-USB-Buchse
  
![NOKOlino Ladebuchse](http://www.nikolairadke.de/NOKOlino_2/usb_buchse.png)  
  
Über diese Buchse wird NOKOlino aufgeladen. Die beiden Löcher dienen zur Zugentlastung der Anschlusskabel. Sie ist klein und kann seitlich in seinem Bein angebracht werden. So kann NOKOlinos ansonsten geringer Stromhunger mit einem handelsüblichen Handyladegerät mit Micro-USB-Kabel aufgeladen werden. Ab etwa **1€** ist sie zu haben.     
  
An dieser Buchse wird auch später der Schalter befestigt, um NOKOlino in den Schlaf zu schicken.
  
## Weiter...
Das waren alle verwendeten Module. Erhältlich sind sie beim Elektronikhändler des Vertrauens oder allesamt bei einschlägigen Internet-Auktionshäusern.

Auf der nächsten Seite sind alle elektronischen Bauteile, die verwendet werden, [aufgelistet](NOKOlinos-Bauteile-Liste).
