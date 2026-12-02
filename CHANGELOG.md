# Änderungen

## Unveröffentlicht

- **Istplan:** Abwesenheiten (`5ABSEN`) und Sonderdienste (`5SPSHI`) nur noch aus dem Istplan (`TYPE` 0). Die
  Einträge des ursprünglichen Plans (`TYPE` 1) eines später geänderten Eintrags nahmen sonst Dienste weg oder
  ersetzten sie. Die Warnung zu Sonderdiensten mit `TYPE` ungleich 0 entfällt.
- **Sonderdienste mit eigenen Zeiten:** Jeder Sonderdienst zählt mit seinen eigenen Zeiten aus `STARTEND` (auch
  geteilte Dienste mit `;`), nicht mehr als ganzer Dienst zu den Standardzeiten seiner Schicht, und ersetzt den
  geplanten Dienst des Tages nicht mehr. Beide zählen ihre eigenen Minuten für die Stunden der Historie und den
  Bedarf aus der Historie; der längste ist der Dienst des Tages ([README](README.md#was-übernommen-wird)).
- **Sonderdienste auf nicht übernommenen Schichten:** Ein Sonderdienst auf einer Schicht, die nicht übernommen wird
  (etwa eine Schulung), nimmt seine Zeiten dem geplanten Dienst weg. Der geplante Dienst zählt nur die Minuten
  daneben; deckt der Sonderdienst ihn ganz ab, gilt an dem Tag kein Dienst. Bisher blieb der geplante Dienst ganz
  stehen.
- **Krankmeldung:** Die Abwesenheitsart für Krankmeldungen ist im Datensatz markiert (`sick`), damit Dispofold sie
  beim Eintragen einer Abwesenheit im Dienstplan vorschlägt: die erste Art mit dem Kürzel `K`, `KR`, `KS`, `KH` oder
  einem Namen, der mit „Krank“ beginnt, oder aus dem neuen Schlüssel `sickAbsences` der Zuordnung. Ohne eine solche
  Art warnt der Export.
- **Angewendete Korrekturen im Datensatz:** Der Datensatz hält im Abschnitt `appliedCorrections` fest, welche
  Einträge der Korrekturdatei angewendet wurden (Format der Korrekturdatei, Version 2, ohne `note`; ohne
  `--corrections` leer). Dispofold ab 0.15.0 exportiert damit eine vollständige Korrekturdatei, die
  `korrekturen.json` einfach ersetzt; das Zusammenführen von alter und neuer Datei von Hand entfällt
  ([docs/ablauf.md](docs/ablauf.md#3-bereinigen-korrekturen-in-dispofold)). Ältere Versionen von Dispofold
  ignorieren den Abschnitt.
- **Bericht:** neuer `status` `gleich_quelle` in den Zeilen `korrektur` für eine Korrektur, deren Wert derselbe wie
  der exportierte ist. Sie wird trotzdem angewendet und zählt als angewendet.
- **Datenformat:** Schema, `docs/datenformat.md` und Beispieldateien von Dispofold aktualisiert, auch mit dem
  optionalen Feld `excludedFrom` je Person aus Dispofold 0.16.0.
- **Anleitung:** Personen, die nicht mehr geplant werden sollen, schließt man in Dispofold ab 0.16.0 mit **Aus dem
  Quellsystem nicht mehr übernehmen** aus, auch wenn sie in abgeschlossenen Monaten vorkommen; ausschalten nimmt
  den Ausschluss in der nächsten Korrekturdatei zurück, ohne `korrekturen.json` von Hand zu ändern
  ([docs/ablauf.md](docs/ablauf.md#3-bereinigen-korrekturen-in-dispofold)).
