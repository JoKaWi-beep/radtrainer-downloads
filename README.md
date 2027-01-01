# radtrainer-downloads

Fertige Dateien von Radtrainer. Die App sucht hier nach Updates.

## Eine neue Version ausliefern

1. `radtrainer.html` (genau die fertig gebaute Datei) und `VERSION` (z. B. `1.36`) in **einem** Commit auf `main` pushen.
2. Der Ablauf `.github/workflows/release.yml` legt daraus das Release `vX.Y` als „Latest“ an. Von Hand ist nichts zu tun.
3. Nach etwa einer Minute prüfen, ob das Release da ist: `gh api repos/JoKaWi-beep/radtrainer-downloads/releases/latest`.

Eine schon veröffentlichte Version wird nie überschrieben; für eine geänderte Datei die Version erhöhen.
Solange die Android-Entwicklung pausiert, enthält ein Release keine APK. Danach muss der Ablauf dafür ergänzt werden.
