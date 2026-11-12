
# GESTIVA – Datenbankmodell Version 1.0

## 1. Projektübersicht

GESTIVA ist eine Webanwendung zur digitalen Verwaltung einer bestehenden Sprachschule.

### Hauptfunktionen

- Benutzerverwaltung (Leiter, Sekretärin, Lehrkraft)
- Lernende registrieren, suchen, bearbeiten und archivieren
- Lernende nach Sprachniveau (A1, A2, B1, B2, C1, C2) filtern
- Tägliche Anwesenheitskontrolle
- Abwesenheiten und Verspätungen dokumentieren
- Prüfungen und Noten verwalten
- Kursgebühren und Ratenzahlungen (Tranchen) verwalten
- Einnahmen und offene Beträge überwachen
- Dashboard für den Schulleiter
- Änderungen und Aktivitäten protokollieren

### Technische Grundlage

- Datenbank: PostgreSQL
- Backend: Python / FastAPI
- Frontend: React / TypeScript
- Benutzerrollen: LEITER, SEKRETARIAT, LEHRKRAFT

**Wichtig:**
- Die Anwendung ist zunächst für eine einzige Sprachschule vorgesehen.
- Es werden keine Kursgruppen erstellt.
- Jeder Lernende erhält bei der Anmeldung ein Sprachniveau.


---

## 2. Datenbanktabellen

### 2.1 Benutzer (`benutzer`)

Speichert die Benutzerkonten des Leiters, der Sekretärin und der Lehrkräfte.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | INT PK | Benutzer-ID |
| vorname | VARCHAR(50) | Vorname |
| nachname | VARCHAR(50) | Nachname |
| email | VARCHAR(100) UNIQUE | Login-E-Mail |
| telefon | VARCHAR(30) | Telefonnummer |
| passwort_hash | VARCHAR(255) | Sicherer Passwort-Hash |
| rolle | VARCHAR(20) | LEITER, SEKRETARIAT, LEHRKRAFT |
| aktiv | BOOLEAN | Konto aktiv oder gesperrt |
| erstellt_am | TIMESTAMP | Erstellungsdatum |
| letzter_login | TIMESTAMP | Letzte Anmeldung |


### 2.2 Sprachniveaus (`sprachniveaus`)

Speichert alle verfügbaren Sprachen und Sprachniveaus.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | INT PK | Niveau-ID |
| sprache | VARCHAR(50) | Deutsch, Englisch usw. |
| niveau | VARCHAR(5) | A1, A2, B1, B2, C1, C2 |
| bezeichnung | VARCHAR(100) | z. B. Deutsch A1 |
| aktiv | BOOLEAN | Niveau verfügbar |


### 2.3 Lernende (`schueler`)

Speichert die persönlichen Daten aller Lernenden.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | INT PK | Lernenden-ID |
| schuelernummer | VARCHAR(30) UNIQUE | Eindeutige Schülernummer |
| vorname | VARCHAR(50) | Vorname |
| nachname | VARCHAR(50) | Nachname |
| geburtsdatum | DATE | Geburtsdatum |
| geschlecht | VARCHAR(20) | Optional |
| telefon | VARCHAR(30) | Telefonnummer |
| email | VARCHAR(100) | E-Mail-Adresse |
| adresse | VARCHAR(255) | Wohnadresse |
| notfallkontakt_name | VARCHAR(100) | Kontaktperson |
| notfallkontakt_telefon | VARCHAR(30) | Telefonnummer |
| aktuelles_niveau_id | INT FK | Aktuelles Sprachniveau |
| status | VARCHAR(20) | AKTIV, INAKTIV, ARCHIVIERT |
| registriert_am | DATE | Registrierungsdatum |
| erstellt_von | INT FK | Registrierender Benutzer |
| aktualisiert_am | TIMESTAMP | Letzte Änderung |
| archiviert_am | TIMESTAMP NULL | Archivierungsdatum |


### 2.4 Anmeldungen (`anmeldungen`)

Speichert Einschreibungen und frühere Sprachniveaus.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | INT PK | Anmeldungs-ID |
| schueler_id | INT FK | Zugehöriger Lernender |
| sprachniveau_id | INT FK | Sprachniveau |
| anmeldedatum | DATE | Anmeldedatum |
| startdatum | DATE | Unterrichtsbeginn |
| enddatum | DATE NULL | Unterrichtsende |
| vereinbarter_preis | NUMERIC(12,2) | Kursgebühr |
| status | VARCHAR(20) | AKTIV, ABGESCHLOSSEN, ABGEBROCHEN |
| erstellt_von | INT FK | Zuständiger Mitarbeiter |

**Beispiel:**

Ein Lernender absolviert zuerst A1 und anschließend A2.

Beide Anmeldungen bleiben gespeichert.


### 2.5 Lehrkraft-Zuordnungen (`lehrkraft_zuordnungen`)

Bestimmt, für welche Lernenden eine Lehrkraft Noten eintragen darf.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | INT PK | Zuordnungs-ID |
| lehrkraft_id | INT FK | Benutzer mit Rolle LEHRKRAFT |
| anmeldung_id | INT FK | Zugeordnete Anmeldung |
| zugewiesen_am | DATE | Datum der Zuordnung |
| aktiv | BOOLEAN | Zuordnung aktiv |


### 2.6 Unterrichtstage (`unterrichtstage`)

Speichert Unterrichtstermine nach Datum und Sprachniveau.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | INT PK | Unterrichtstag-ID |
| sprachniveau_id | INT FK | Sprachniveau |
| datum | DATE | Unterrichtsdatum |
| beginn | TIME | Unterrichtsbeginn |
| ende | TIME | Unterrichtsende |
| bemerkung | TEXT NULL | Zusätzliche Informationen |


### 2.7 Anwesenheiten (`anwesenheiten`)

Speichert die tägliche Anwesenheitskontrolle.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | INT PK | Anwesenheits-ID |
| unterrichtstag_id | INT FK | Unterrichtstag |
| anmeldung_id | INT FK | Anmeldung des Lernenden |
| status | VARCHAR(20) | ANWESEND, ABWESEND, ENTSCHULDIGT, VERSPAETET |
| verspaetung_minuten | INT | Verspätungsdauer |
| entschuldigungsgrund | TEXT NULL | Grund der Entschuldigung |
| bemerkung | TEXT NULL | Sonstige Bemerkung |
| erfasst_von | INT FK | Sekretärin oder Leiter |
| erfasst_am | TIMESTAMP | Erfassungszeitpunkt |
| aktualisiert_am | TIMESTAMP | Letzte Änderung |

**Beispiel:**

| Lernender | Status | Verspätung |
|---|---|---|
| Marie | ANWESEND | 0 Minuten |
| Paul | VERSPAETET | 25 Minuten |
| Sarah | ENTSCHULDIGT | 0 Minuten |
| Jean | ABWESEND | 0 Minuten |


### 2.8 Prüfungen (`pruefungen`)

Speichert Tests und Prüfungen.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | INT PK | Prüfungs-ID |
| sprachniveau_id | INT FK | Sprachniveau |
| titel | VARCHAR(150) | Prüfungsname |
| pruefungstyp | VARCHAR(50) | TEST, ZWISCHENPRUEFUNG, ABSCHLUSSPRUEFUNG |
| fachbereich | VARCHAR(50) | Hören, Lesen, Schreiben, Sprechen usw. |
| pruefungsdatum | DATE | Prüfungsdatum |
| maximalpunkte | NUMERIC(6,2) | Maximale Punktzahl |
| erstellt_von | INT FK | Verantwortlicher Benutzer |
| erstellt_am | TIMESTAMP | Erstellungsdatum |


### 2.9 Noten (`noten`)

Speichert Prüfungsergebnisse der Lernenden.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | INT PK | Noten-ID |
| pruefung_id | INT FK | Zugehörige Prüfung |
| anmeldung_id | INT FK | Anmeldung des Lernenden |
| erreichte_punkte | NUMERIC(6,2) | Erzielte Punkte |
| bemerkung | TEXT NULL | Kommentar |
| eingetragen_von | INT FK | Lehrkraft, Sekretärin oder Leiter |
| eingetragen_am | TIMESTAMP | Erfassungsdatum |
| aktualisiert_am | TIMESTAMP | Letzte Änderung |


### 2.10 Zahlungspläne (`zahlungsplaene`)

Speichert Zahlungsvereinbarungen einer Anmeldung.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | INT PK | Zahlungsplan-ID |
| anmeldung_id | INT FK | Zugehörige Anmeldung |
| gesamtbetrag | NUMERIC(12,2) | Gesamte Kursgebühr |
| anzahl_tranchen | INT | Anzahl der Zahlungsraten |
| erstellt_von | INT FK | Mitarbeiter |
| erstellt_am | TIMESTAMP | Erstellungsdatum |


### 2.11 Tranchen (`tranchen`)

Speichert die einzelnen vereinbarten Zahlungsraten.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | INT PK | Tranche-ID |
| zahlungsplan_id | INT FK | Zugehöriger Zahlungsplan |
| nummer | INT | Nummer der Tranche |
| betrag | NUMERIC(12,2) | Vereinbarter Betrag |
| faellig_am | DATE | Fälligkeitsdatum |
| bemerkung | TEXT NULL | Zusätzliche Informationen |

**Beispiel:**

| Tranche | Betrag | Fälligkeit |
|---|---|---|
| 1 | 50.000 FCFA | 01.12.2026 |
| 2 | 50.000 FCFA | 01.01.2027 |
| 3 | 50.000 FCFA | 01.02.2027 |


### 2.12 Zahlungen (`zahlungen`)

Speichert tatsächliche Zahlungen und Teilzahlungen.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | INT PK | Zahlungs-ID |
| tranche_id | INT FK | Zugehörige Tranche |
| betrag | NUMERIC(12,2) | Gezahlter Betrag |
| zahlungsdatum | DATE | Zahlungsdatum |
| zahlungsart | VARCHAR(30) | BAR, MOBILE_MONEY, UEBERWEISUNG |
| referenz | VARCHAR(100) NULL | Zahlungsreferenz |
| belegnummer | VARCHAR(50) UNIQUE | Eindeutige Belegnummer |
| bemerkung | TEXT NULL | Zusätzliche Informationen |
| erfasst_von | INT FK | Mitarbeiter |
| erfasst_am | TIMESTAMP | Erfassungsdatum |

**Beispiel:**

Ein Lernender muss 50.000 FCFA bezahlen.

- Erste Teilzahlung: 30.000 FCFA
- Zweite Teilzahlung: 20.000 FCFA
- Insgesamt bezahlt: 50.000 FCFA
- Offener Betrag: 0 FCFA


### 2.13 Zahlungskorrekturen (`zahlungs_korrekturen`)

Speichert nachvollziehbare Korrekturen von Zahlungen.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | INT PK | Korrektur-ID |
| zahlung_id | INT FK | Betroffene Zahlung |
| korrektur_betrag | NUMERIC(12,2) | Korrekturbetrag |
| grund | TEXT | Grund der Korrektur |
| erstellt_von | INT FK | Berechtigter Benutzer |
| erstellt_am | TIMESTAMP | Zeitpunkt |


### 2.14 Audit-Logs (`audit_logs`)

Speichert wichtige Änderungen und Verwaltungsaktivitäten.

| Attribut | Datentyp | Beschreibung |
|---|---|---|
| id | BIGINT PK | Protokoll-ID |
| benutzer_id | INT FK | Verantwortlicher Benutzer |
| aktion | VARCHAR(100) | Ausgeführte Aktion |
| tabelle | VARCHAR(100) | Betroffene Tabelle |
| datensatz_id | INT | Betroffener Datensatz |
| alte_werte | JSONB NULL | Vorherige relevante Werte |
| neue_werte | JSONB NULL | Neue relevante Werte |
| zeitpunkt | TIMESTAMP | Zeitpunkt |


---

## 3. Tabellenbeziehungen

### Benutzer und Lernende

- `benutzer` 1:N `schueler`
- `sprachniveaus` 1:N `schueler`
- `schueler` 1:N `anmeldungen`
- `sprachniveaus` 1:N `anmeldungen`

### Lehrkräfte

- `benutzer` 1:N `lehrkraft_zuordnungen`
- `anmeldungen` 1:N `lehrkraft_zuordnungen`

### Anwesenheiten

- `sprachniveaus` 1:N `unterrichtstage`
- `unterrichtstage` 1:N `anwesenheiten`
- `anmeldungen` 1:N `anwesenheiten`

### Prüfungen und Noten

- `sprachniveaus` 1:N `pruefungen`
- `pruefungen` 1:N `noten`
- `anmeldungen` 1:N `noten`

### Zahlungen

- `anmeldungen` 1:0..1 `zahlungsplaene`
- `zahlungsplaene` 1:N `tranchen`
- `tranchen` 1:N `zahlungen`
- `zahlungen` 1:N `zahlungs_korrekturen`

### Protokollierung

- `benutzer` 1:N `audit_logs`


---

## 4. Wichtige Geschäftsregeln

### Lernendenverwaltung

1. Jeder Lernende besitzt eine eindeutige Schülernummer.
2. Jeder Lernende besitzt ein aktuelles Sprachniveau.
3. Lernende können nach Name, Nummer und Niveau gesucht werden.
4. Leiter und Sekretärin dürfen Lernendendaten bearbeiten.
5. Lernende können archiviert werden.
6. Frühere Anmeldungen bleiben bei Niveauwechsel erhalten.

### Anwesenheitsverwaltung

1. Die Sekretärin erfasst die tägliche Anwesenheit.
2. Der Leiter darf Anwesenheiten einsehen und bearbeiten.
3. Mögliche Status sind ANWESEND, ABWESEND, ENTSCHULDIGT und VERSPAETET.
4. Verspätungen werden in Minuten gespeichert.
5. Pro Lernenden und Unterrichtstermin darf nur ein Anwesenheitseintrag existieren.

### Notenverwaltung

1. Leiter und Sekretärin dürfen Noten eintragen und bearbeiten.
2. Lehrkräfte dürfen nur Noten ihrer zugewiesenen Lernenden verwalten.
3. Prüfungspunkte dürfen die Maximalpunktzahl nicht überschreiten.
4. Änderungen an Noten werden protokolliert.

### Zahlungsverwaltung

1. Jede Anmeldung besitzt eine vereinbarte Kursgebühr.
2. Kursgebühren können in Tranchen bezahlt werden.
3. Die Summe der Tranchen muss der vereinbarten Kursgebühr entsprechen.
4. Eine Tranche kann mehrere Teilzahlungen enthalten.
5. Offene Beträge werden automatisch berechnet.
6. Überfällige Tranchen werden gekennzeichnet.
7. Bestätigte Zahlungen dürfen nicht unbemerkt geändert oder gelöscht werden.
8. Zahlungskorrekturen müssen nachvollziehbar sein.

### Sicherheit

1. Benutzer besitzen unterschiedliche Zugriffsrechte.
2. Passwörter werden sicher gehasht gespeichert.
3. Zugriffsrechte werden im Backend überprüft.
4. Wichtige Verwaltungsaktionen werden protokolliert.
5. Sensible Daten werden geschützt.


---

## 5. Implementierungsreihenfolge

### Phase 1 – Benutzerverwaltung

- `benutzer`
- Login und Logout
- Rollenverwaltung

### Phase 2 – Lernendenverwaltung

- `sprachniveaus`
- `schueler`
- `anmeldungen`
- Lernende registrieren, suchen und bearbeiten
- Lernende nach A1, A2, B1 usw. filtern

### Phase 3 – Anwesenheit

- `unterrichtstage`
- `anwesenheiten`
- Tägliche Anwesenheitskontrolle
- Verspätungen und Fehlzeiten

### Phase 4 – Noten

- `lehrkraft_zuordnungen`
- `pruefungen`
- `noten`
- Prüfungsergebnisse erfassen

### Phase 5 – Zahlungsverwaltung

- `zahlungsplaene`
- `tranchen`
- `zahlungen`
- Teilzahlungen und offene Beträge

### Phase 6 – Sicherheit und Kontrolle

- `zahlungs_korrekturen`
- `audit_logs`
- Nachvollziehbare Änderungen

### Phase 7 – Dashboard

- Gesamtzahl der Lernenden
- Lernendenzahlen pro Sprachniveau
- Einnahmen
- Offene Kursgebühren
- Überfällige Tranchen
- Anwesenheitsstatistiken
- Prüfungsergebnisse


---

## 6. Projektziel

GESTIVA soll die papierbasierte Verwaltung einer bestehenden Sprachschule digitalisieren.

Der Leiter erhält auch aus dem Ausland einen Überblick über:

- Lernende
- Sprachniveaus
- Anwesenheiten
- Verspätungen
- Prüfungsergebnisse
- Einnahmen
- Offene Kursgebühren

Die Sekretärin übernimmt die tägliche Lernenden-, Anwesenheits-, Noten- und Zahlungsverwaltung.

Lehrkräfte verwalten ausschließlich Noten ihrer zugewiesenen Lernenden.

**GESTIVA Version 1.0 wird zunächst für eine einzige Sprachschule entwickelt.**
