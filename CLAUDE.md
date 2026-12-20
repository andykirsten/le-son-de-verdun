# Le son de Verdun
## Hörsimulation der Schlacht von Verdun 1916

Browseranwendung: Audiosimulation des deutschen Feuerschlags vom 21. Februar 1916 bei Verdun, gehört aus einer französischen Stellung (Bois des Caures). Ziel ist ein Hörerlebnis, das den Schrecken der Schlacht klanglich nachvollziehbar macht, mit melancholischer, trister Visualisierung.

## Stand

- Eine einzige Datei `index.html`, kein Build-Schritt, keine Abhängigkeiten außer zwei Google-Fonts.
- Klang: Web Audio API, alles synthetisiert (gefiltertes Rauschen, Sinusstöße, Faltungshall), keine Samples.
- Bild: Canvas 2D, Winterlandschaft, Mündungsfeuer am Horizont, Einschläge, Rauch, Bäume werden zu Stümpfen.
- Raum: nahe Ereignisse über HRTF (`PannerNode`), ferne über Stereo; Hallanteil je Ereignis; `tanh`-Sättigung vor dem Kompressor.
- Gemessen, nicht abgehört: Spitzen bei Lautstärke 45 unter −12 dBFS, Kompressor im Trommelfeuer im Mittel −4 dB. Die Klangbalance wurde nie nach Gehör geprüft, Pegel in `boom`, `howl`, `debris` und der Grollschicht (`rumA`, `rumB`) bleiben Schätzwerte.

## Aufbau des Skripts

- `PH`: fünf Phasen (Vor dem Morgen, Feuerschlag, Trommelfeuer, Feuerverlegung, Danach) mit Dauer, historischer Uhrzeit und Ereignisraten pro Sekunde.
- `tick()`: läuft alle 50 ms, zieht Ereignisse als Poisson-Prozess je Geschützart.
- `dist(d)`: Entfernung in Metern → Laufzeit, Pegel, Tiefpass, Hallanteil, Anstiegszeit. Alle Ereignisse leiten ihre Werte daraus ab.
- `out(pan,wet,near,y)`: Panner samt Hall-Send; `near` schaltet HRTF ein.
- `evFar`, `evMid`: ferne Einschläge, Licht vor Schall (fern 9–23 s Laufzeit).
- `evOver`: Überflieger, zieht über den Hörer nach hinten, Einschlag weit dahinter.
- `evField`: Feldkanone (75 mm / 7,7 cm), Überschall, kurzes Zischen, Abschussknall erst nach dem Einschlag.
- `evHow`: Haubitze / 21-cm-Mörser, 2,4–4,8 s pulsierender Anflug.
- `evHeavy`: 38 / 42 cm, 6–8 s Anrollen "wie ein Schnellzug", danach `deafen()` (dumpfes Gehör, Pfeifton).
- `evShr`: Schrapnell, Windstoß, Luftdetonation, surrende Kugeln.
- `frame()`: Zeichenschleife.

## Historische Grundlage

- 21.2.1916: ab 4.00 Uhr drei Marinegeschütze auf die Stadt; 7.15–8.00 Uhr über 1 200 Rohre mit Höchstrate; bis zum späten Nachmittag über 1 Mio. Granaten (Zahl umstritten), rechnerisch ca. 30 Einschläge/s.
- Gesamte Schlacht: ca. 26 Mio. Granaten in 300 Tagen.
- Feuerraten: 75 mm 15–30/min kurz, 3–4/min dauerhaft; 21-cm-Mörser ca. 1/min; 38 cm ca. 40/Tag; 42 cm 8/Stunde.
- Klangbeschreibungen stammen aus britischen und deutschen Zeugnissen der Westfront allgemein, nicht speziell von Verdun.

## Hinweise

- Texte auf der Seite sind Deutsch.
- Audio darf erst nach einem Klick starten (Browser-Regel).
- Lichtblitze müssen dämpfbar bleiben (`#damp`), `prefers-reduced-motion` beachten.
- Lautstärke über Kompressor begrenzt; keine Pegel bauen, die das Gehör gefährden.

## Offene Ideen

- Klangbalance nach Gehör abstimmen.
- Rechenlast der HRTF-Panner auf Mobilgeräten prüfen.
- Deutsche Perspektive als zweite Hörposition.
