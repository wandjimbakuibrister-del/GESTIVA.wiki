# GESTIVA – Aktualisierung des MVP

## Lernendenverwaltung

- Lernende registrieren, suchen, anzeigen, bearbeiten und archivieren.
- Bei der Registrierung Sprache und Sprachniveau auswählen (A1, A2, B1, B2, C1, C2).
- Lernende nach Name, Schülernummer oder Sprachniveau suchen.
- Alle Lernenden eines bestimmten Niveaus gemeinsam anzeigen.
- Individuelles Lernendenprofil als zentrale Verwaltungsseite verwenden.

## Lernendenprofil

Jedes Profil enthält:

- Persönliche Informationen
- Sprache und aktuelles Sprachniveau
- Anmeldedatum und Status
- Anwesenheiten und Fehlzeiten
- Verspätungen mit Dauer in Minuten
- Prüfungsergebnisse und Noten
- Kursgebühren und Zahlungsplan
- Tranchen, Teilzahlungen und offene Beträge
- Historie wichtiger Änderungen

## Anwesenheitsverwaltung

- Sekretärin und Leiter wählen Datum und Sprachniveau.
- Alle aktiven Lernenden des ausgewählten Niveaus werden angezeigt.
- Für jeden Lernenden wird ein Status erfasst: anwesend, abwesend, entschuldigt oder verspätet.
- Bei Verspätung wird die Dauer in Minuten gespeichert.
- Anwesenheiten können im Lernendenprofil eingesehen werden.

## Notenverwaltung

- Leiter und Sekretärin können Noten aller Lernenden erfassen und bearbeiten.
- Lehrkräfte können ausschließlich Noten der ihnen zugewiesenen Lernenden verwalten.
- Noten sind direkt über das Lernendenprofil zugänglich.
- Änderungen an Noten werden protokolliert.

## Zahlungsverwaltung

- Kursgebühren pro Lernenden erfassen.
- Zahlungspläne mit mehreren Tranchen erstellen.
- Teilzahlungen und Fälligkeitsdaten speichern.
- Offene und überfällige Beträge automatisch berechnen.
- Gesamte Zahlungshistorie im Lernendenprofil anzeigen.

## Datenbank

Zentrale Tabellen:

- sprachzentren
- benutzer
- schueler
- lehrkraft_zuordnungen
- anmeldungen
- anwesenheiten
- pruefungen
- noten
- tranchen
- zahlungen
- audit_logs

In der Tabelle schueler werden die Felder sprache und aktuelles_niveau gespeichert.

Für die Anwesenheit werden Datum, Lernenden-ID, Status, Verspätungsminuten und erfassender Benutzer gespeichert.

Für Noten wird die Zuordnung zum Lernenden und zur Prüfung gespeichert.

Die bisherigen Tabellen kursgruppen und gruppenzuordnungen entfallen.

## Berechtigungen

Leiter:
- Vollständiger Überblick über Lernende, Anwesenheiten, Noten und Zahlungen.
- Lernendendaten bearbeiten und archivieren.
- Mitarbeiter verwalten.

Sekretärin:
- Lernende registrieren, bearbeiten und archivieren.
- Anwesenheiten erfassen.
- Noten eintragen und bearbeiten.
- Tranchen und Zahlungen verwalten.

Lehrkraft:
- Nur Noten der zugewiesenen Lernenden einsehen und bearbeiten.
- Keine Berechtigung für Zahlungen, Stammdaten und Anwesenheitsverwaltung.

## MVP-Ziel

Eine digitale Sprachschulverwaltung ohne separate Kursgruppenverwaltung.

Der zentrale Arbeitsablauf lautet:

Lernenden registrieren → Niveau auswählen → Lernenden suchen → Profil öffnen → Anwesenheit, Noten und Zahlungen verwalten.

Der Leiter kann alle wichtigen Informationen ortsunabhängig über das Dashboard einsehen.