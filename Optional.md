# Optionale Features

**SEITE IST IN ARBEIT!**  

Das reicht nicht? Na gut. Nokolino kann tatsächlich erweitert werden. Allerdings nicht nachträglich, daher sollte der geneigte Schöpfer sorgfältig wählen und **vor** dem Zusammenbau den entsprechenden Absatz genau lesen.    
  
## NOKOlino piepst nicht beim Start  

Manche Nokolinohalter wollen ihn heimlich einschalten, damit Nokolino sich nicht vorher verrät. Dazu zwei **Kommentarstriche** // in **Zeile 47** hinzufügen. ATtiny neu flashen. Fertig. Nix Piep.  
  
## NOKOlino mit Fototransistor

Idee: **Horst Friedrich**  
Ja, das ist ja sehr lustig, Nokolino nachts unter das Bett gelegt zu bekommen, aber beim fünften mal wünscht sich auch der gutmütigste Monsterfreund seinen wohlverdienten Schlaf. Dazu braucht es nur zwei kleine, günstige Bauteile, für die auch schon Anschlüsse auf der Platine vorgesehen sind und Nokolino schweigt, sobald es dunkel ist.   

### Benötigtes Material  
  
* 1 Fototransistor **SFH300**  
* 1 Widerstand **220k**  
  
Die Platinen sind bereits vorbereitet. Der **Widerstand** wird auf die Hauptplatine gelötet, der **Fototransistor** mit etwas Abstand auf die **obere Platine**. Hinterher werden in den Stoffen entsprechend Löcher gebohrt. Die unteren Beine des Fototransistors werden mit **Kabeln** an den noch freien Anschlüssen **VCC** und **GND** gelötet.  
  
Danach muss die **Programmierung** angepasst werden, der Fototransistor muss aktiviert werden. In **Zeile 49** müsseen die Kommentarstriche entfernt werden. Soll Nokolino schimpfen, wenn sein Bauch in der Dunkelheit gedrückt wird, und das während seines wohlverdienten Schlafes, so muss dafür ebenfalls **Zeile 50** auskommentiert werden.  
  
In **Zeile 32** kann der Fototransitor noch getuned werden. Je kleiner der Wert, desto dunkler muss es sein, bis Nokolino sich schlafen legt.  
  
**Foto folgt in Kürze**  
   
## Nokolino kabellos  
  
Idee: [Daniel Bachfeld (Make:)](https://www.heise.de/mediadaten/make/Die-Macher-2453985.html)  
So ein USB-Port ist doch recht filigran. Einmal drauf getreten und Nokolino muss in die Monster-OP. Abhilfe schaffen ein **QI-Lademodul**. 

**Folgt in Kürze.** Wurde bereits getestet und funktioniert tadellos.  
  
### Und weiter... immer noch?
  
Wer seine Erfahrungen beim Bau teilen möchte, kann das sehr gerne tun. Mehr im folgenden Kapitel [Mitmachen](Mitmachen).  