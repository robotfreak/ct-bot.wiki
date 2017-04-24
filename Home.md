Der c't-Bot ist ein Roboter Projekt der Zeitschrift c't aus dem Jahre 2006. Da mir der Einstieg mit der Original Software für Einsteiger als zu hoch erscheint, starte ich hier von vorne Schritt für Schritt auf Arduino Basis.

## Installation Arduino IDE

Um den c't-Bot unter der Arduino IDE zu programmieren wird neben der Arduino IDE (v1.6.x oer höher) eine Board Konfiguration für den Prozessor des c't-Bots benötigt. Ursprünglich war der c't-Bot mit einem ATmega32 (32kB Flash, bestückt. Pinkompatible Prozessoren mit mehr Speicher gibt es unter der Bezeichnung ATmega644 (64kB Flash), bzw. ATmega1284 (128kB Flash). DIe Board Konfiguration [Arduino Mighty Core]https://github.com/MCUdude/MightyCore) unterstützt diese Prozessor Reihe.

Zur Installation zusätzlicher Boards muss zunächst unter den Arduino IDE Voreinstellungen eine **zusätzliche Boardverwalter-URLs** eingetragen werden. In diesem Fall:
`ttps://mcudude.github.io/MightyCore/package_MCUdude_MightyCore_index.json`

Danach kann man die Board Konfiguration unter **Werkzeuge > Board > Boardmanager...** unter dem Namen **MightyCore** finden und installieren. Nun stehen die zusätzlichen Boards zur Verfügung.

## Arduino Bootloader installieren

Der nächste Schritt besteht darin, den Arduino Bootloader auf den Prozessor zu flashen. Dadurch besteht dann die Möglichkeit Programme direkt aus der Arduino IDE über einen USB-seriell Wandler zu laden. Dazu muss aber zunächst der Bootloader geflashed werden. Der Bootloader wird am Ende des Flash Bereich des Prozessors geladen und der Prozessor so programmiert, das dieser Flash Bereich geschützt wird, und nach einem Neustart immer zuerst ausgeführt wird. Der Bootloader selbst machts nichts anderes, als auf Befehle der seriellen Schnittstelle zu lauschen, um ein neues Progrmm zu laden. Oder  das zuletzt geladene Programm im Flash Speicher zu starten.

Für das einmalige Flashen des Bootloaders wird ein ISP Programmer benötigt. Wer keinen ISP Programmer hat, kann auch ein Arduino Board als ISP Programmer benutzen.
   



