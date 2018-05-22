# Teil 1: Platinen  
  
Auf die Hauptplatine werden der **Sockel** für den ATtiny, das **MP3-Modul**, das **Lademodul**, die **Lautsprecheranschlüsse**, die **vier Taster** und die Anschlüsse für USB und Schalter gelötet sowie der Attiny
eingesetzt.

### Teile auflöten

Nun geht es um die Wurst! Die **Bauteile** werden gemäß der **Beschriftung** auf die **Hauptlatine** gelötet, der **Lautsprecher** an die **obere Platine** geschraubt und mit der Hauptplatine verbunden. Beim **Lademodul** fehlen jedoch die Beinchen: Entweder können hier Pins einer Stiftleiste verwendet werden, oder einfach etwas Draht durchgeführt und oben und unten angelötet und dann gekürzt werden. Alternativ kann auch das Modul mit Lötzinn direkt angelötet werden.    
  
**Vier Kabel** für **USB+**, **USB-** und den **Schalter** werden, großzügig bemessen, an die entsprechenden Anschlüsse gelötet und nach unten geführt. 

Als **Zugentlastung** wird der **Kabelbinder** mit Verschluss nach oben durch die beiden **Löcher** geführt, um die vier Kabel festzuhalten. Ein Seitenschneider stutzt den Schlingel zurecht.  

(**Achtung:** Auf dem Foto stimmen die Anschlussbezeichnungen nicht, die Position ist aber korrekt. In den Gerber-Files und den erhältlichen Platinen stimmen die Bezeichnungen.)  

![NOKOlino Platinen](http://www.nikolairadke.de/NOKOlino_2/platinen.png)  

 Anschließend werden auf der Rückseite die Lötpins mit einem Seitenschneider gekürzt und mit **Schmirgelpapier** etwas geschliffen, damit keine Spitzen unnötig Platz zwischen **Akku** und Platine wegnehmen oder sich später durch die Hülle bohren.  

Wer mag, kann NOKOlino nun testen. Die Schalterkabel verbinden, eine Spannung von **5V** an die Stromversorungskabel anlegen, kurz warten, Taste drücken. NOKOlino lacht. Mitlachen.  
  
### Und weiter
Funktioniert? Prima. Dann soll NOKOlino nun eine eigene Spannungsversorgung bekommen. Das passiert in [Teil 2: Stomversorgung](2_NOKOlino_Stromversorgung).