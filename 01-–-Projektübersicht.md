# 01 – Project Requirements

## 1. Projektbeschreibung

Body Progress ist eine persönliche, mobile-first Progressive Web App zur Dokumentation und Analyse der körperlichen Entwicklung während einer einjährigen Abnehm-Challenge.

Das Hauptziel ist, den Körperfettanteil bis zum **01.11.2027 auf unter 20 %** zu reduzieren.

## 2. Projektziele

- **Fortschritt:** Körperliche Veränderungen messbar dokumentieren.
- **Transparenz:** Entwicklung anhand von Statistiken visualisieren.
- **Motivation:** Fortschritte und Milestones sichtbar machen.
- **Disziplin:** Tägliche Gewohnheiten verfolgen.
- **Dokumentation:** Veränderungen über 365 Tage nachvollziehen.
- **Verfügbarkeit:** Daten geräteübergreifend abrufen.

## 3. Funktionale Anforderungen

### 3.1 Dashboard
- Aktuelles Gewicht, KFA und BMI anzeigen.
- KFA-Fortschritt zum festen Challenge-Ziel visualisieren.
- Gewichtsfortschritt und nächsten Milestone anzeigen.
- Tägliche Ziele abhaken und bearbeiten.
- Letzte Messung anzeigen.
- Neue Messungen erstellen.

### 3.2 Messungen
Erfassung und Verwaltung folgender Werte:

| Messwert | Einheit |
|---|---|
| Gewicht | kg |
| Körperfettanteil | % |
| BMI | Automatisch berechnet |
| Bauch, Brust, Bizeps | cm |
| Hüfte, Oberschenkel | cm |

Messungen besitzen ein Datum und können erstellt, bearbeitet und gelöscht werden. Die BMI-Berechnung basiert auf der hinterlegten Körpergröße. Zusätzliche Messungen außerhalb des wöchentlichen Rhythmus sind erlaubt.

### 3.3 Fortschritt & Statistiken
Grafische Darstellung folgender Werte:
- Gewicht und KFA
- BMI
- Bauch-, Brust-, Bizeps-, Hüft- und Oberschenkelumfang

Diagramme bieten unterschiedliche Zeiträume, nachvollziehbare Messpunkte und Zugriff auf die zugrunde liegenden Messwerte.

### 3.4 Milestones
- Vordefinierte Gewichtsmilestones mit Zielgewicht, Beschreibung und geschätztem Datum.
- Automatische Erkennung nach drei beliebigen Messungen mit erreichtem oder unterschrittenem Zielgewicht.
- Erreichte Milestones bleiben dauerhaft abgeschlossen.
- Das KFA-Endziel ist unabhängig von den Gewichtsmilestones.

### 3.5 Fortschrittsfotos
Pro Messung können vier optionale Fotos gespeichert werden:
- Gesicht frontal und seitlich.
- Ganzkörper frontal und seitlich.

Fotos werden Messungen zugeordnet, chronologisch sortiert und können einzeln betrachtet werden.

### 3.6 Tägliche Ziele
Drei unabhängig erfassbare Ziele:
- **Kraftsport:** Krafttraining durchgeführt.
- **Ernährung:** Kalorienziel eingehalten.
- **Cardio:** Cardio durchgeführt.

Ziele können jederzeit geändert werden. Änderungen werden dauerhaft gespeichert.

### 3.7 Jahresübersicht
Interaktive Übersicht des gesamten Challenge-Zeitraums mit einem Tagesfeld pro Kalendertag.

| Farbe | Bedeutung |
|---|---|
| Grün | Alle drei Ziele erreicht |
| Gelb | Ein oder zwei Ziele erreicht |
| Rot | Kein Ziel erreicht |
| Neutral | Vergangener Tag ohne Eintrag |
| Grau | Zukunft |

Die Übersicht reicht vom 01.11.2026 bis zum 31.10.2027. Durch Auswahl eines Tages werden dessen Ziele angezeigt.

### 3.8 Authentication
- Persönlicher Login.
- Zugriff ausschließlich durch den autorisierten Benutzer.
- Keine öffentliche Registrierung.
- Keine Rollen- oder Rechteverwaltung.

## 4. Nichtfunktionale Anforderungen

| Bereich | Anforderung |
|---|---|
| Responsive Design | Optimiert für Smartphone, Tablet und Desktop |
| PWA | Installierbarkeit auf unterstützten Geräten |
| Offline | Grundlegendes Caching statischer Inhalte |
| Datenpersistenz | Dauerhafte zentrale Speicherung |
| Verfügbarkeit | Geräteübergreifender Datenzugriff |
| Sicherheit | HTTPS und geschützte API-Endpunkte |
| Datenschutz | Geschützte Messdaten und Fotos |
| Benutzerfreundlichkeit | Einfache und intuitive Bedienung |
| Wartbarkeit | Verständlicher, übersichtlicher Code |
| Zuverlässigkeit | Backups und nachvollziehbare Fehlerbehandlung |

## 5. Projekteinschränkungen

Für Version 1.0 gelten folgende Einschränkungen:

- Single-User-Anwendung.
- Festes Challenge-Ziel und fester Zeitraum.
- Keine komplexen Prognoseberechnungen.
- Keine automatische Körperdatenerfassung.
- Keine vollständige Offline-Synchronisierung.
- Keine externen Fitnessgeräte-Integrationen.
- Keine Ernährungsplanung.

## 6. Out of Scope – Version 1.0

Folgende Funktionen sind nicht Bestandteil des ersten Releases:

- Kalorienzähler und Ernährungstagebuch.
- Rezeptverwaltung.
- Trainingsplanverwaltung.
- KI-gestützte Empfehlungen.
- Smartwatch-Integration.
- Community- und Social-Funktionen.
- Mehrere Benutzerkonten.
- Automatische Körperanalyse anhand von Fotos.