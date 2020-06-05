# MP3s aufspielen

Nun werden die Sprachdateien auf das Modul geladen. Der geneigte Schöpfer hat die Wahl zwischen einem männlichen Sprachset im Verzeichnis [mp3/male](https://github.com/NikolaiRadke/NOKOlino_2/tree/master/mp3/male/) oder einem weiblichen Sprachset im Verzeichnis [mp3/female](https://github.com/NikolaiRadke/NOKOlino_2/tree/master/mp3/female/).  

## JQ8400
  

## JQ6500
  
### Linux  
  
Für Linux gibt es im Verzeichnis [linux_uploader](https://github.com/NikolaiRadke/NOKOlino_2/tree/master/linux_uploader) ein praktisches **Kommandozeilen-Tool** von [Reinhard Max](https://chiselapp.com/user/rmax/repository/jq6500/home) und liegt bereits kompiliert (x86_64) vor. Das Tools ist OpenSource, aber es ist auch *Beerware* :-). Sein Programmierer ist durstig...  
  
1. Testen, ob ``` ./jq6500 ``` läuft.  
2. Wenn nicht, muss es selbst kompiliert werden. Dazu einfach ``` make ``` eingeben. 
3. Noch einmal testen.
4. Das JQ6500-Modul mit einem Micro-USB-Kabel am System verbinden.  
5. Mit dem Kommando ``` ./jq6500 -S ``` zeigt das Tool die Speichergröße an.  
6. Die MP3s mit einem der folgenden Kommandos aufspielen:  
  ``` ./jq6500 -W ../mp3/male/mp3_32MBit/* ``` (32 MBit, männlich)   
  ``` ./jq6500 -W ../mp3/female/mp3_32MBit/* ``` (32 MBit, weiblich)   
  ``` ./jq6500 -W ../mp3/male/mp3_16MBit/* ``` (16 MBit, männlich)   
  ``` ./jq6500 -W ../mp3/female/mp3_16MBit/* ``` (16 MBit, weiblich)   

### Windows  
  
Hier ergibt sich eine Besonderheit: Sobald NOKO eingesteckt wird, öffnet das MP3-Modul eine **Benutzeroberfläche**, mit der einfach Dateien kopiert werden können. Sehr praktisch. Aber leider auf Chinesisch...   
1. Zweiten Tabulator anwählen.  
2. Den Knopf rechts drücken.  
3. Im Auswahlmenü das Quellverzeichnis und anschließend die MP3s zum Aufspielen wählen.  
4. Ersten Tabulator anwählen.  
5. Den Knopf drücken.  
  
[James Sleeman](https://github.com/sleemanj) hat ein [kurzes Video](http://sparks.gogo.co.nz/jq6500/index.html) erstellt, um den chinesischen Kopiervorgang zu veranschaulichen.  
  
Nun werden die Dateien hochgeladen, was anhand eines Fortschrittsbalkens extrem eindrucksvoll dargestellt wird.
Anschließend kann das Fenster geschlossen werden. Fertig. 

**Hinweis**: Es kann sein, dass auf manchen Modulen diese Oberfläche nicht enthalten ist. Damit ist das Modul unter Windows leider nutzlos. Doch auch hier gibt es eine Lösung, siehe im nächsten Abschnitt.

### Die Oberfläche reparieren  

Als heitere Idee fehlt auf etlichen Modulen die Oberfläche. Sie manuell im Internet zu suchen und zu starten wird nicht funktionieren, sie muss auf dem Modul liegen. Wer Linux zur Verfügung hat, sollte wie im oberen Abschnitt verfahren. Wem ein modernes Betriebsystem (hihihi) nicht vergönnt ist, für den habe ich ein Mini-Linux erstellt.  
  
**1.** Im Repository [JQ6500-rescue-tool](https://github.com/NikolaiRadke/JQ6500-rescue-tool) stelle ich ein kleines (ca. 8MB), bootfähiges **ISO-Image** bereit (BIOS und UEFI), um eine CDROM, DVD oder einen USB-Stick zu erstellen und mit nur einem Tastendruck die fehlende Software - sogar in englischer Übersetzung - auf das Modul zu spielen.

**2**. Wer Zugang zu einem **Linux**-System hat, kann mit dem Linux-Tool ganz einfach die Oberfläche, sogar in englischer Übersetzung aufspielen. Das geht mit dem Kommando ``` ./jq6500 -X```.  
  
### Mac
Das konnte ich mangels Hardware leider noch nicht testen, sollte aber wie unter **Linux** ablaufen

### Ich kann mich nicht entscheiden... ich möchte das Modul später beschreiben!  
Das ist kein Problem. Allerdings wird ein fertiger NOKOlino durch den USB-Port des MP3-Moduls mit Strom versorgt und kann so nicht beschrieben werden. Dazu muss vorher der **ATtiny** aus dem **Sockel** genommen werden. Außerdem sollte dann der **Taster** vor dem Modul noch nicht eingelötet sein, da es sonst nur ein Winkel-USB-Stecker verwendet werden kann.    

### Das Modul ist beschrieben. Und nun?

Nun wird ein Prototyp erstellt, um NOKOlino auszuprobieren! [Endlich!](https://github.com/NikolaiRadke/NOKOlino_2/wiki/Prototyp)  