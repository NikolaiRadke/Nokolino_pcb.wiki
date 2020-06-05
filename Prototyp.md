# Bauanleitung Prototyp mit JQ6500  

Bevor es ans Löten geht, ist es doch sinnvoll, erst einmal einen Prototypen zu bauen, um den programmierten ATtiny und das bespielte MP3-Modul zu testen und natürlich um sich von den mannigfaltigen Möglichkeiten eines Nokolinos zum Weiterbauen zu ermutigen. Wer dazu überhaupt keine Lust hat oder ein **JQ8400** Modul hat, kann dieses Kapitel getrost überspringen.  
  
Für den Prototyp werden, neben dem obligatorischen Steckbrett samt Kabeln bzw. Steckbrücken folgende Komponenten benötigt:  

* ATtiny45 oder ATtiny85  
* Taster  
* JQ6500-16p  
* Lautsprecher, 8 Ohm  
* Spannungsquelle, 3,3V-5V  

![Steckbrettnokolino](http://www.nikolairadke.de/NOKOlino_2/nokolino_prototyp.png)  

### JQ6500-16p  

Das MP3-Modul wird nun mit dem ATtiny verbunden. Im Wesentlichen sind das zwei Leitungen: **Busy**, um festzustellen, ob gerade eine MP3 abgespielt wird, damit fällt NOKOlino sich nicht selbst ins Wort, und **RX**, worüber die Steuersignale vom ATtiny an das Modul gesendet werden:  

* **Busy** (Pin 8) an **A2** (Pin 3)
* **RX** (Pin 10) an **D1** (Pin 7)  

### Button 

Mit dem Knopf wird Nokolinos Bauch gekitzelt. Später werden es vier Buttons sein. Der Button wird auf der einen Seite mit **D2** (Pin 7) und auf der anderen Seite mit **GND** verbunden.  

### Lautsprecher

Der Lautsprecher kommt direkt an den Verstärkerausgang des MP3-Moduls:

* **Pin 16** (SPK+) an **+**  
* **Pin 15** (SPK-) an **-**  

### Stromquelle  

Zum Schluss braucht Nokolino natürlich Strom. Dazu kann der Akku, sofern er geladen ist, oder ein Netzteil verwendet werden. Die Spannung sollte zwischen **3,3V** und **5,0V** liegen. Hierfür wird die obere Reihe des Steckbrettes mit GND, die untere mit Plus verbunden.  

Nun kann Nokolino nach ca. drei Sekunden getestet werden. Wird der Knopf gedrückt, sollte Nokolino das mit einer Reaktion quittieren. Kurz danach gleich nochmal. Sollte die Pause zwischen den Reaktionen zu lang sein (etwa acht Sekunden), so stimmt was mit der Busy-Verbindung nicht. Dazu die Leitung prüfen und ggf. den Sketch anpassen. 

Nach einiger Zeit sollte sich Nokolino auch von alleine melden. Fällt die Spannung unter **3,6V**, so warnt er mit einem *Piep*. Bei einer Spannung unter **3,3V** sollte er keinen Mucks mehr von sich geben.  

### Testen
  
Spricht Nokolino, wenn die Taste gedrückt wird? Dann sieht es gut aus. Wird die Taste dauerhaft gedrückt, so sollte Nokolino auch ununterbrochen quatschen. Ist dem nicht so, so sollte, wie bei [Der ATtiny](https://github.com/NikolaiRadke/Nokolino_pcb/wiki/Attiny) beschrieben, *maxInput* in Zeile **49** auf 50 oder höher gesetzt werden. Soll es nicht beim Breadboard bleiben, nicht vergessen, den Wert wieder auf 1 herab zu setzen.  
  
## Fertig  

Naja, fast. Nun muss Nokolino noch alltagstauglich gemacht werden. Wie das geht, wird in den nächsten Kapiteln beschrieben, beginnend mit der technischen [Bauanleitung](Nokoino_Technik)  
