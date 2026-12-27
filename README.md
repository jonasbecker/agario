# Satzpause

Simpler Pausen-Timer fürs Gym, gebaut fürs Handy. Nach jedem Satz auf **„Satz fertig – Pause“** tippen – die App piept über die Kopfhörer:

- 10 s vor Ende ein leiser Hinweiston
- 3 – 2 – 1 Countdown-Piepser
- Doppelton = nächster Satz

Pausenlänge per Preset (1:00 / 1:30 / 2:00 / 3:00) oder ±15 s, Lautstärke per Regler, Sätze werden mitgezählt.
Die Töne mischen sich mit laufender Musik – die Musik wird nicht gestoppt.
Eine einzige Datei: `index.html` – einfach im Handy-Browser öffnen (z. B. über GitHub Pages).

# Dartzähler

`dart/index.html` – zählt 301/501 per Handykamera mit: Spieler eintragen, Handy schräg zur Scheibe fest hinstellen, werfen. Die Scheibe wird automatisch erkannt (rot-grüne Ringe) und nach einem Rempler neu ausgerichtet.
Neue Pfeile werden per Bildvergleich gefunden und die Spitze über ein 3D-Pfeilmodell bestimmt, alles lokal im Browser. Unsichere Würfe sind mit „knapp?“ markiert und lassen sich antippen und korrigieren.
Nach dem Ziehen der Pfeile ist automatisch der nächste Spieler dran. Braucht HTTPS (Kamerazugriff).
