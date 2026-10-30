# 01 Projektanforderungen

Body Progress ist eine persönliche, mobile-first Progressive Web App zur Dokumentation und Analyse der eigenen körperlichen Entwicklung während einer einjährigen Abnehm-Challenge.

Die Anwendung ermöglicht es, regelmäßig Körpermessungen zu erfassen, Fortschritte anhand von Diagrammen zu analysieren, tägliche Ziele zu verfolgen und körperliche Veränderungen fotografisch festzuhalten.

Das primäre Ziel ist es, den Körperfettanteil bis zum 01.11.2027 auf unter 20 % zu reduzieren.

# 02 Projektziele

**Fortschritt**: Körperliche Veränderungen messbar dokumentieren  
**Transparenz**: Entwicklung anhand von Statistiken visualisieren  
**Motivation**: Fortschritte und Etappenziele sichtbar machen  
**Disziplin**: Tägliche Gewohnheiten dokumentieren  
**Langzeitdokumentation**: Veränderungen über 365 Tage nachvollziehen  
**Verfügbarkeit**: Daten geräteübergreifend abrufen können  

# 03 Funktionale Anforderungen

Ich würde die funktionalen Anforderungen nach den sechs Hauptansichten gruppieren.

## Dashboard
Das Dashboard dient als zentrale Übersichtsseite.
- Anzeige des aktuellen Körpergewichts.
- Anzeige des aktuellen Körperfettanteils.
- Anzeige des aktuellen BMI.
- Anzeige des Fortschritts zum festgelegten KFA-Ziel.
- Anzeige des nächsten Gewichtsmilestones.
- Anzeige der täglichen Ziele.
- Möglichkeit, tägliche Ziele abzuhaken und den Status zu ändern.
- Anzeige der letzten Messung.
- Möglichkeit, eine neue Messung zu erstellen.

## Messungen
Die Anwendung muss die Erfassung und Verwaltung von Körpermessungen ermöglichen.

Folgende Werte müssen erfasst werden können:
Gewicht: kg
Körperfettanteil: %
BMI: automatisch berechnet
Bauch: cm
Brust: cm
Bizeps: cm
Hüfte: cm
Oberschenkel: cm

Zusätzliche Anforderungen:
- Messungen müssen ein Datum besitzen.
- Messungen müssen gespeichert werden.
- Bestehende Messungen müssen bearbeitet werden können.
- Messungen müssen gelöscht werden können.
- Der BMI wird automatisch anhand der Körpergröße berechnet.
- Zusätzliche Messungen außerhalb des wöchentlichen Rhythmus sind erlaubt.

## Fortschritt und Statistiken
Die Anwendung muss die Entwicklung der Körperwerte grafisch darstellen.

Folgende Diagramme sind erforderlich:
1. Gewichtsverlauf
2. KFA-Verlauf
3. BMI-Verlauf
4. Bauchumfang
5. Brustumfang
6. Bizepsumfang
7. Hüftumfang
8. Oberschenkelumfang

Weitere Anforderungen:
- Diagramme müssen zeitlich sortiert sein.
- Messpunkte müssen nachvollziehbar sein.
- Unterschiedliche Zeiträume sollen auswählbar sein.
- Die zugrunde liegenden Messwerte sollen einsehbar sein.

## Meilensteine
Die Anwendung muss eine Übersicht vordefinierter Gewichtsmilestones bereitstellen.
- Milestones werden vorab definiert.
- Jeder Milestone besitzt ein Zielgewicht.
- Jeder Milestone besitzt eine Beschreibung.
- Eine ungefähre zeitliche Einordnung kann hinterlegt werden.
- Ein Milestone wird automatisch als erreicht markiert, sobald das Zielgewicht bei drei Messungen erreicht oder unterschritten wurde.
- Bereits erreichte Milestones bleiben dauerhaft als erreicht gekennzeichnet.
Das eigentliche KFA-Endziel ist unabhängig von den Gewichtsmilestones.

## Fortschrittsfotos
Die Anwendung muss die Speicherung persönlicher Fortschrittsfotos ermöglichen.

Pro Messung können vier Fotos hinzugefügt werden:
- Gesicht Frontal
- Gesicht Seitlich
- Ganzkörper Frontal
- Ganzkörper Seitlich

Weitere Anforderungen:
- Fotos sind einer Messung zugeordnet.
- Fotos werden nach Datum sortiert.
- Fotos können einzeln betrachtet werden.
- Fotos verschiedener Messzeitpunkte können miteinander verglichen werden.
- Das Hochladen von Fotos ist optional.

## Tägliche Ziele
Die Anwendung muss drei tägliche Ziele bereitstellen:
Kraftsport: Krafttraining durchgeführt
Ernährung: Ernährungsvorgaben eingehalten
Cardio: Cardioeinheit durchgeführt

Weitere Anforderungen:
- Ziele können einzeln abgehakt werden.
- Der Status kann jederzeit korrigiert werden.
- Änderungen werden dauerhaft gespeichert.
- Jeder Tag besitzt einen eigenen Datensatz.

## Jahresübersicht
Die Anwendung muss eine Jahresübersicht mit 365 Tagesfeldern bereitstellen.
Grün: Alle drei Ziele erreicht
Gelb: Ein oder zwei Ziele erreicht
Rot: Kein Ziel erreicht
Grau: Tag liegt in der Zukunft

Weitere Anforderungen:
- Jeder Tag entspricht genau einem Kästchen.
- Bereits vergangene Tage werden anhand der gespeicherten Tagesziele dargestellt.
- Die Übersicht beginnt am 01.11.2026.
- Die Übersicht endet am 31.10.2027.
- Ein Klick auf einen Tag zeigt dessen Tagesziele.

## Authentication & User Management
- Die Anwendung besitzt einen persönlichen Login.
- Nur der autorisierte Benutzer darf auf seine Daten zugreifen.
- Eine Registrierung durch weitere Benutzer ist nicht erforderlich.
- Die Anwendung benötigt keine Rollen- oder Rechteverwaltung.
- Projektbeschreibung, Vision, Scope und Anforderungen

# 04 Nicht funktionale Anforderungen
Diese Anforderungen beschreiben Qualitätsmerkmale der Anwendung.

**Responsive Design**: Optimiert für Smartphones, Tablets und Desktop  
**PWA**: Installierbarkeit auf unterstützten Geräten  
**Offline**: Grundlegendes Caching statischer Inhalte  
**Datenpersistenz**: Daten bleiben dauerhaft gespeichert  
**Synchronisierung**: Daten sind auf verschiedenen Geräten verfügbar  
**Sicherheit**: Geschützte Kommunikation über HTTPS  
**Datenschutz**: Persönliche Daten und Fotos sind geschützt  
**Benutzerfreundlichkeit**: Einfache und intuitive Bedienung  
**Wartbarkeit**: Verständlicher und übersichtlicher Quellcode  
**Zuverlässigkeit**: Regelmäßige Backups und nachvollziehbare Fehlerbehandlung  

# 05 Projekteinschränkungen
Folgende Einschränkungen gelten für die erste Version:
- Single-User-Anwendung.
- Ein festes Challenge-Ziel.
- Ein festgelegter Challenge-Zeitraum.
- Keine komplexen Prognoseberechnungen.
- Keine automatische Erfassung von Körperdaten.
- Keine vollständige Offline-Datensynchronisierung.
- Keine Integration externer Fitnessgeräte.
- Keine Ernährungsplanung.

# 06 Out of Scope
Folgende Funktionen sind ausdrücklich nicht Bestandteil von Version 1.0:
- Kalorienzähler und Ernährungstagebuch.
- Rezeptverwaltung.
- Trainingsplanverwaltung.
- KI-gestützte Empfehlungen.
- Smartwatch-Integration.
- Community und soziale Funktionen.
- Mehrere Benutzerkonten.
- Automatische Körperanalyse anhand von Fotos.