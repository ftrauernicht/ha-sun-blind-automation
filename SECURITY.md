# Sicherheit

## Eine Lücke melden

Bitte **nicht als öffentliches Issue.** Nutzen Sie bei GitHub die private
Meldung: *Security → Report a vulnerability*. Die Funktion ist für dieses
Repository eingeschaltet; was Sie dort schreiben, sieht nur ich.

Dies ist eine Vorlage zum Übernehmen, kein Produkt mit Bereitschaftsdienst.
Eine Antwort kann ein paar Tage dauern. Ein Dankeschön gibt es trotzdem.

## Welche Stände gepflegt werden

Nur `main` und das jeweils neueste Release.

## Angriffsfläche

Hier läuft nichts, und es wird kein Port geöffnet. Was hier liegt, sind
Automationen, die jemand in seine eigene Home-Assistant-Konfiguration
übernimmt — dort **bewegen sie dann echte Rollläden**. Das ist die
bemerkenswerte Eigenschaft dieser Vorlage und der Grund, warum sie hier erwähnt
wird:

- **Sie steuert Physik, nicht Daten.** Eine fehlerhafte Bedingung lässt Rollläden
  offen, wenn sie zu wären, oder schließt sie, wenn jemand sie gerade geöffnet
  hat. Wer darin einen Weg findet, Rollläden gegen den Willen des Bewohners zu
  stellen — etwa über eine manipulierbare Hilfsentität —, hat etwas gefunden,
  das ich wissen will.
- **Die Automationen lesen `customize:`-Metadaten.** Azimut und die drei
  verknüpften Hilfsentitäten kommen aus der eigenen Konfiguration des
  Benutzers, nicht aus dem Netz. Es gibt keine Eingabe von außen.
- **Kein Nachladen, keine Zugangsdaten.** Es wird nichts aus dem Netz geholt
  und nichts gespeichert, was ein Geheimnis wäre.

Dass eine Automation in Ihrer Anlage nicht das Gewünschte tut, ist **keine**
Sicherheitsmeldung — dafür gibt es Issues, und sie sind willkommen.

## Was dafür getan ist

| Maßnahme | Wo |
|---|---|
| Alle Beispiele werden geprüft, nicht nur abgelegt | `.github/workflows/validate.yml`, `scripts/` |
| Keine Eingaben von außen; alle Werte aus der eigenen Konfiguration | `examples/` |
| Verweise werden geprüft | `.github/workflows/link-check.yml` |
| Abhängigkeiten der Workflows: Dependabot wöchentlich | `.github/dependabot.yml` |
| Dependabot-Sicherheitswarnungen und private Meldung | Repository-Einstellungen |
