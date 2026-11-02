## 1. Ziel der Roadmap

Diese Roadmap definiert den vollständigen Entwicklungsprozess von Body Progress v1.0.

Das Projekt wird in aufeinander aufbauende Milestones unterteilt. Jeder Milestone besitzt ein konkretes Entwicklungsziel, einen definierten Funktionsumfang, Lernziele, technische Schwerpunkte, erwartete Ergebnisse und eine Definition of Done.

Die Roadmap dient als zentrale Orientierung während der Entwicklung. Sie soll sicherstellen, dass das Projekt strukturiert umgesetzt wird und jederzeit nachvollziehbar bleibt, welche Ziele bereits erreicht wurden und welche noch ausstehen.

### Entwicklungsprinzipien

- **Eigenständige Entwicklung:** Die Implementierung erfolgt eigenständig. Externe Unterstützung dient primär dem Verständnis, der Recherche und der Fehleranalyse.
- **Projektbasiertes Lernen:** Neue technische Konzepte werden möglichst direkt im Projekt angewendet.
- **Schrittweise Komplexität:** Neue Funktionen bauen auf bereits vorhandenen Grundlagen auf.
- **Nachvollziehbarkeit:** Entscheidungen, technische Erkenntnisse und Probleme werden dokumentiert.
- **Qualität vor Geschwindigkeit:** Funktionierende und verständliche Lösungen haben Vorrang vor möglichst schneller Umsetzung.
- **Abgeschlossene Milestones:** Ein Milestone gilt erst dann als abgeschlossen, wenn seine Definition of Done erfüllt ist.

---

## 2. Übersicht

| Milestone | Bezeichnung | Schwerpunkt |
|---|---|---|
| M0 | Project Planning | Planung und Dokumentation |
| M1 | Project Foundation | Entwicklungsumgebung und Grundstruktur |
| M2 | Backend & Database | API, Datenbank und Authentifizierung |
| M3 | Measurement Management | Messungen und Profilverwaltung |
| M4 | Dashboard | Zentrale Fortschrittsübersicht |
| M5 | Progress & Statistics | Statistiken und Verlaufsdiagramme |
| M6 | Daily Goals & Year Overview | Tagesziele und Jahresübersicht |
| M7 | Milestones & Progress Photos | Meilensteine und Fortschrittsfotos |
| M8 | PWA & User Experience | Installation, Responsiveness und Benutzerfreundlichkeit |
| M9 | Testing & Release | Qualitätssicherung und Veröffentlichung |

---

# 3. Milestones

## M0 – Project Planning

**Status:** Abgeschlossen

### Ziel
Das Projekt vollständig planen und eine verbindliche Grundlage für die Entwicklung schaffen.

### Umfang
- Projektidee und Zielsetzung definieren
- Funktionale und nichtfunktionale Anforderungen festlegen
- UI/UX-Konzept erstellen
- Architektur und Technologie-Stack festlegen
- Datenmodell entwerfen
- API-Konzept definieren
- Entwicklungsroadmap erstellen
- GitHub Repository und Wiki einrichten
- Glossar und Entwicklungsprozess dokumentieren

### Lernziele
- Anforderungen strukturiert formulieren
- Technische Entscheidungen nachvollziehbar treffen
- Ein Datenmodell konzeptionell entwerfen
- Architekturentscheidungen verstehen
- Ein Softwareprojekt eigenständig planen und dokumentieren

### Ergebnisse
- Project Requirements
- UI/UX Design
- Architecture
- Data Model
- API Reference
- Development Roadmap
- GitHub Repository und Wiki

### Definition of Done
- Alle wesentlichen Anforderungen sind dokumentiert.
- UI/UX und Architektur sind ausreichend definiert.
- Datenmodell und API-Konzept sind abgestimmt.
- Die Entwicklungsroadmap ist vollständig.
- Das Repository und die Projektdokumentation sind eingerichtet.

---

## M1 – Project Foundation

### Ziel
Eine funktionierende Entwicklungsumgebung aufbauen und die grundlegende Struktur von Frontend und Backend einrichten.

### Umfang

**Frontend**
- React, TypeScript und Vite einrichten
- Grundlegende Projektstruktur erstellen
- React Router integrieren
- Globale Layoutstruktur vorbereiten
- Navigationskonzept umsetzen
- Designsystem und zentrale Styles einrichten

**Backend**
- ASP.NET Core Web API erstellen
- Projektstruktur einrichten
- Swagger/OpenAPI integrieren
- Konfiguration und Logging vorbereiten
- Dependency Injection kennenlernen und einsetzen
- Frontend und Backend miteinander verbinden

**Entwicklungsprozess**
- Git-Workflow etablieren
- Branches und Commits sinnvoll verwenden
- README und Entwicklungsdokumentation vorbereiten

### Lernziele
- React-Projektstruktur verstehen
- TypeScript im Projekt anwenden
- ASP.NET-Core-Projektstruktur verstehen
- Dependency Injection und Konfiguration verstehen
- HTTP-Kommunikation zwischen Frontend und Backend verstehen
- Git und GitHub eigenständig nutzen
- Entwicklungsprobleme systematisch analysieren

### Technische Schwerpunkte
React, TypeScript, Vite, React Router, ASP.NET Core, REST, Dependency Injection, Middleware, Logging, Git.

### Ergebnisse
- Startfähiges React-Frontend
- Startfähiges ASP.NET-Core-Backend
- Grundlegende Navigation
- Funktionierende Verbindung zwischen Frontend und Backend
- Dokumentierter Entwicklungsworkflow

### Definition of Done
- Frontend und Backend lassen sich lokal starten.
- Beide Anwendungen besitzen eine nachvollziehbare Grundstruktur.
- Das Frontend kann erfolgreich mit dem Backend kommunizieren.
- Die Navigation funktioniert.
- Das Projekt ist unter Git versioniert.
- Die Entwicklungsumgebung ist dokumentiert.

---

## M2 – Backend & Database

### Ziel
Eine funktionsfähige Backend-Grundlage mit Datenbank, API-Struktur und Authentifizierung entwickeln.

### Umfang

**Datenbank**
- PostgreSQL einrichten
- Entity Framework Core integrieren
- Datenmodell als Entities umsetzen
- DbContext konfigurieren
- Datenbankmigrationen erstellen
- Beziehungen und Constraints definieren

**API**
- REST-Endpunkte strukturieren
- DTOs einsetzen
- CRUD-Grundlagen implementieren
- Eingabevalidierung einrichten
- Fehlerbehandlung und ProblemDetails integrieren
- Asynchrone Datenbankzugriffe verwenden

**Authentifizierung**
- Cookie Authentication einrichten
- Login und Logout implementieren
- Geschützte API-Endpunkte einrichten
- Benutzerprofil abrufen können

**Sicherheit**
- Zugangsdaten und Secrets schützen
- HTTPS konfigurieren
- Cookie-Einstellungen berücksichtigen
- CSRF-Schutz und CORS beziehungsweise Same-Origin-Konzept berücksichtigen

### Lernziele
- REST-APIs eigenständig entwickeln
- HTTP-Methoden und Statuscodes verstehen
- Entity Framework Core anwenden
- SQL-Grundlagen und relationale Datenbanken verstehen
- DTOs und Validierung einsetzen
- Authentifizierung und Autorisierung verstehen
- Sicherheitsgrundlagen für Webanwendungen kennenlernen

### Technische Schwerpunkte
ASP.NET Core Web API, PostgreSQL, EF Core, LINQ, SQL, DTOs, Cookie Authentication, ProblemDetails, HTTP.

### Ergebnisse
- Funktionierende Datenbank
- Umgesetztes Datenmodell
- API-Grundstruktur
- Login- und Logout-Funktion
- Geschützte API-Endpunkte
- Swagger-Dokumentation

### Definition of Done
- Die Anwendung kann eine Verbindung zur Datenbank herstellen.
- Alle vorgesehenen Entities und Beziehungen sind umgesetzt.
- Migrationen funktionieren.
- Die Authentifizierung funktioniert.
- Geschützte Endpunkte sind nur nach erfolgreicher Anmeldung erreichbar.
- API-Eingaben werden serverseitig validiert.
- Fehler werden nachvollziehbar zurückgegeben.

---

## M3 – Measurement Management

### Ziel
Die zentrale Funktion von Body Progress entwickeln: Körpermessungen erfassen, verwalten und dauerhaft speichern.

### Umfang

**Profilverwaltung**
- Körpergröße hinterlegen
- Profilinformationen abrufen und bearbeiten

**Messungsverwaltung**
- Neue Messung erstellen
- Bestehende Messung bearbeiten
- Messung löschen
- Messungen chronologisch auflisten
- Messungen nach Zeitraum filtern

**Messdaten**
- Datum
- Gewicht
- Körperfettanteil
- Bauchumfang
- Brustumfang
- Bizepsumfang
- Hüftumfang
- Oberschenkelumfang

**Berechnungen**
- BMI automatisch berechnen
- Berechnung auf Basis der Körpergröße und des Gewichts

**Validierung**
- Pflichtfelder prüfen
- Wertebereiche validieren
- Datumsangaben überprüfen
- Doppelte beziehungsweise unzulässige Einträge berücksichtigen

### Lernziele
- CRUD-Funktionen vollständig umsetzen
- Frontend-Formulare entwickeln
- Daten zwischen Frontend und Backend übertragen
- API-Fehler behandeln
- Daten validieren
- Komponenten sinnvoll strukturieren
- Wiederverwendbare UI-Elemente entwickeln

### Technische Schwerpunkte
React Forms, TypeScript, REST-API, EF Core, DTOs, Validierung, State Management, HTTP-Kommunikation.

### Ergebnisse
- Profilverwaltung
- Messungsübersicht
- Formular für neue Messungen
- Bearbeiten und Löschen von Messungen
- Automatische BMI-Berechnung

### Definition of Done
- Messungen können vollständig erstellt, angezeigt, bearbeitet und gelöscht werden.
- Alle Daten werden dauerhaft in der Datenbank gespeichert.
- Die Messungsliste wird chronologisch dargestellt.
- BMI wird korrekt berechnet.
- Pflichtfelder und Wertebereiche werden validiert.
- Fehler und erfolgreiche Aktionen werden verständlich kommuniziert.

---

## M4 – Dashboard

### Ziel
Eine zentrale Übersicht entwickeln, die den aktuellen Stand der Challenge auf einen Blick darstellt.

### Umfang
- Aktuellsten Messdatensatz abrufen
- Aktuellen KFA anzeigen
- KFA-Fortschritt als Progress Ring darstellen
- Gewichtsfortschritt als sekundäre Progress Bar darstellen
- BMI anzeigen
- Weitere Körperwerte anzeigen
- Tagesziele anzeigen
- Nächsten Meilenstein anzeigen
- Letzte Messung anzeigen
- Verknüpfung zur neuen Messung bereitstellen

**Backend**
- Dashboard-Aggregat-Endpunkt implementieren
- Relevante Daten für das Dashboard zusammenführen

### Lernziele
- Mehrere Datenquellen sinnvoll zusammenführen
- Aggregierte API-Endpunkte entwickeln
- Berechnete Werte darstellen
- Datenabhängige UI-Komponenten entwickeln
- Lade-, Leer- und Fehlerzustände berücksichtigen

### Technische Schwerpunkte
React Components, Hooks, API-Aggregation, Datenberechnung, Conditional Rendering, CSS.

### Ergebnisse
- Vollständig funktionsfähiges Dashboard
- KFA-Progress Ring
- Gewichts-Progress Bar
- Übersicht der Körperwerte
- Anzeige der Tagesziele und des nächsten Meilensteins

### Definition of Done
- Das Dashboard zeigt die aktuellsten verfügbaren Daten.
- Der KFA-Fortschritt wird korrekt zwischen Ausgangswert und Zielwert berechnet.
- Der Gewichtsfortschritt wird korrekt dargestellt.
- Fehlende Messungen werden sinnvoll behandelt.
- Alle Dashboard-Informationen werden über die vorgesehene API geladen.

---

## M5 – Progress & Statistics

### Ziel
Eine Verlaufsübersicht entwickeln, mit der sich die körperliche Entwicklung über verschiedene Zeiträume analysieren lässt.

### Umfang
- Verlauf für Gewicht anzeigen
- Verlauf für KFA anzeigen
- Verlauf für BMI anzeigen
- Verlauf für Bauch-, Brust-, Bizeps-, Hüft- und Oberschenkelumfang anzeigen
- Zeitraum auswählen:
  - 1 Monat
  - 3 Monate
  - 6 Monate
  - 1 Jahr
  - Gesamter Zeitraum
- Liniendiagramme darstellen
- Einzelne Messpunkte auswählen
- Tooltip mit Messwert und Datum anzeigen
- Zugehörige Messungsliste darstellen

### Lernziele
- Daten für Visualisierungen aufbereiten
- Diagrammbibliotheken integrieren
- Dynamische Diagramme entwickeln
- Daten filtern und sortieren
- Interaktive UI-Komponenten umsetzen
- Mit unterschiedlichen Datenmengen umgehen

### Technische Schwerpunkte
Recharts, Datenfilterung, Array-Methoden, React State, TypeScript, API-Abfragen.

### Ergebnisse
- Verlaufsseite
- Interaktive Diagramme
- Zeitraumfilter
- Messungsliste

### Definition of Done
- Alle vorgesehenen Messwerte können ausgewählt werden.
- Diagramme zeigen die korrekten Messdaten.
- Zeiträume können gewechselt werden.
- Messpunkte zeigen Datum und Wert.
- Fehlende Daten werden sinnvoll dargestellt.

---

## M6 – Daily Goals & Year Overview

### Ziel
Die täglichen Aktivitäten dokumentieren und den Fortschritt über die gesamte 365-Tage-Challenge visualisieren.

### Umfang

**Tagesziele**
- Krafttraining dokumentieren
- Ernährung dokumentieren
- Cardio dokumentieren
- Tagesziele nachträglich bearbeiten
- Tagesziele dauerhaft speichern
- Pro Datum maximal einen Tagesdatensatz führen
- Nur dann einen Datensatz anlegen, wenn mindestens ein Ziel dokumentiert wird

**Jahresübersicht**
- 365-Tage-Übersicht erstellen
- Tage nach Monaten gruppieren
- Tagesstatus farblich darstellen:
  - Grün: Alle drei Ziele erreicht
  - Gelb: Ein oder zwei Ziele erreicht
  - Rot: Kein Ziel erreicht, sofern ein Tagesdatensatz existiert
  - Neutral: Vergangener Tag ohne Eintrag
  - Grau: Zukunft
- Vergangenen Tag auswählen
- Zugehörige Tagesziele anzeigen

### Lernziele
- Datumsbasierte Datenmodelle umsetzen
- Kalenderlogik verstehen
- Daten nach Datum gruppieren
- Komplexere UI-Visualisierungen entwickeln
- Daten nachträglich bearbeiten
- Zustände aus mehreren Einzelwerten ableiten

### Technische Schwerpunkte
DateOnly, Datumsverarbeitung, React State, Datenaggregation, CSS Grid, API-Upsert.

### Ergebnisse
- Tageszielverwaltung
- Jahresübersicht
- Interaktive Tagesdetails
- Farbliche Statusdarstellung

### Definition of Done
- Alle drei Tagesziele können dokumentiert und bearbeitet werden.
- Tagesdaten werden dauerhaft gespeichert.
- Für jedes Datum existiert höchstens ein Datensatz.
- Die Jahresübersicht umfasst den vollständigen Challenge-Zeitraum.
- Die Statusfarben entsprechen den festgelegten Regeln.
- Vergangene Tage ohne Eintrag bleiben neutral.

---

## M7 – Milestones & Progress Photos

### Ziel
Die langfristige Motivation durch messbare Zwischenziele und visuelle Fortschrittsdokumentation unterstützen.

### Umfang

**Milestones**
- Vordefinierte Gewichtsmeilensteine hinterlegen
- Fortschritt zu jedem Meilenstein anzeigen
- Meilenstein automatisch erkennen
- Erreichen eines Meilensteins anhand von drei beliebigen qualifizierenden Messungen bestätigen
- Erreichte Meilensteine dauerhaft speichern
- Vertikale Timeline darstellen

**Progress Photos**
- Fotos einer Messung zuordnen
- Vier optionale Perspektiven unterstützen:
  - Gesicht frontal
  - Gesicht seitlich
  - Körper frontal
  - Körper seitlich
- Fotos nach Messdatum gruppieren
- Gewicht und KFA zum jeweiligen Fotodatum anzeigen
- Fotos privat speichern
- Fotos anzeigen und löschen

**Photo Alignment Guide**
- Kamera-Overlay integrieren
- SVG-Silhouetten für die vier Perspektiven bereitstellen
- Overlay standardmäßig aktivieren
- Transparenz einstellbar machen
- Overlay deaktivierbar machen
- Overlay nicht in das gespeicherte Foto einbrennen

**Backend**
- Foto-Upload über die ASP.NET-Core-API
- Serverseitige Validierung
- Speicherung in Cloud Object Storage
- Private Zugriffsrechte sicherstellen

### Lernziele
- Datei-Uploads umsetzen
- Multipart-Requests verstehen
- Dateien sicher speichern und abrufen
- Cloud Object Storage integrieren
- Beziehungen zwischen Datenbankeinträgen und Dateien verwalten
- SVG und Kamera-Overlays einsetzen
- Geschäftslogik für automatische Statusänderungen entwickeln

### Technische Schwerpunkte
File Uploads, Multipart/Form-Data, Cloud Storage, SVG, Camera API, Geschäftslogik, Datenbankbeziehungen.

### Ergebnisse
- Milestone-Verwaltung
- Timeline
- Fortschrittsfoto-Galerie
- Foto-Upload und -Löschung
- Photo Alignment Guide

### Definition of Done
- Meilensteine werden anhand der festgelegten Regeln erkannt.
- Drei beliebige qualifizierende Messungen reichen zur Bestätigung.
- Erreichte Meilensteine bleiben dauerhaft abgeschlossen.
- Alle vier Fotoperspektiven können optional gespeichert werden.
- Fotos sind der richtigen Messung zugeordnet.
- Fotos sind ausschließlich nach erfolgreicher Authentifizierung zugänglich.
- Das Kamera-Overlay funktioniert für alle vier Perspektiven.

---

## M8 – PWA & User Experience

### Ziel
Body Progress als installierbare, responsive Webanwendung bereitstellen und die allgemeine Benutzerfreundlichkeit vervollständigen.

### Umfang

**Progressive Web App**
- Web App Manifest erstellen
- Service Worker einrichten
- Installierbarkeit ermöglichen
- App-Icons und Startbildschirm konfigurieren
- Statische Ressourcen cachen
- Offline-Grundfunktionen bereitstellen

**Responsive Design**
- Smartphone optimieren
- Tablet optimieren
- Desktop-Layout umsetzen
- Mobile Bottom Navigation
- Desktop Sidebar

**Benutzerfreundlichkeit**
- Einheitliche Ladezustände
- Einheitliche Fehleranzeigen
- Erfolgs- und Bestätigungsmeldungen
- Formulare und Eingaben optimieren
- Touch-Bedienung verbessern
- Accessibility-Grundlagen berücksichtigen

**Offline-Verhalten**
- App-Grundstruktur und statische Ressourcen offline verfügbar machen
- Messungen und Tagesziele nur bei bestehender Internetverbindung bearbeiten
- Verständliche Offline-Hinweise anzeigen

### Lernziele
- PWA-Grundlagen verstehen
- Service Worker und Caching verstehen
- Responsive Layouts entwickeln
- Mobile-first Design anwenden
- Accessibility-Grundlagen berücksichtigen
- Lade- und Fehlerzustände konsistent gestalten

### Technische Schwerpunkte
PWA, Web App Manifest, Service Worker, Cache API, CSS Media Queries, Responsive Design, Accessibility.

### Ergebnisse
- Installierbare PWA
- Responsive Benutzeroberfläche
- Offline-Grundfunktionen
- Einheitliches UX-Verhalten

### Definition of Done
- Die Anwendung kann auf unterstützten Geräten installiert werden.
- Die statischen Ressourcen werden wie vorgesehen gecacht.
- Die Anwendung zeigt bei fehlender Verbindung einen verständlichen Zustand.
- Messungen und Tagesziele können nicht fälschlich als offline gespeichert erscheinen.
- Alle Ansichten sind auf Smartphone, Tablet und Desktop bedienbar.
- Die Navigation passt sich dem jeweiligen Gerät an.

---

## M9 – Testing & Release

### Ziel
Die Anwendung umfassend prüfen, absichern und als Version 1.0 produktiv veröffentlichen.

### Umfang

**Testing**
- Unit Tests für wichtige Geschäftslogik
- Integrationstests für Backend und API
- Frontend-Komponententests
- Tests für zentrale Benutzerabläufe
- Validierungs- und Fehlerfälle prüfen
- Responsive Verhalten prüfen
- Authentifizierung und Zugriffsschutz testen

**Sicherheit**
- Zugriffsrechte überprüfen
- Cookie- und CSRF-Schutz überprüfen
- API-Validierung prüfen
- Geheimnisse und Zugangsdaten absichern
- Fotozugriffe überprüfen
- Produktionskonfiguration kontrollieren

**Deployment**
- Hosting für Frontend und Backend einrichten
- PostgreSQL produktiv bereitstellen
- Cloud Object Storage konfigurieren
- HTTPS aktivieren
- Produktionsumgebung konfigurieren
- Datenbank-Backups einrichten

**Dokumentation**
- README vervollständigen
- Installations- und Deployment-Anleitung erstellen
- Architektur und technische Entscheidungen aktualisieren
- Bekannte Einschränkungen dokumentieren
- Release Notes erstellen

### Lernziele
- Unit- und Integrationstests schreiben
- Testfälle eigenständig definieren
- Fehler systematisch reproduzieren und beheben
- CI/CD-Grundlagen verstehen
- Anwendungen produktiv deployen
- Sicherheitsaspekte überprüfen
- Backups und Wiederherstellung verstehen
- Software-Releases planen

### Technische Schwerpunkte
xUnit, Integration Testing, Frontend Testing, GitHub Actions, CI/CD, Deployment, HTTPS, Logging, Backups.

### Ergebnisse
- Getestete Anwendung
- Produktive Hosting-Umgebung
- Eingerichtete Backups
- Vollständige technische Dokumentation
- Body Progress v1.0 Release

### Definition of Done
- Alle zentralen Funktionen sind getestet.
- Kritische Fehler sind behoben.
- Authentifizierung und Datenzugriffe sind abgesichert.
- Die Anwendung läuft produktiv über HTTPS.
- Datenbank und Fotos werden zuverlässig gespeichert.
- Backups sind eingerichtet und die Wiederherstellung wurde geprüft.
- Die Anwendung ist auf den vorgesehenen Geräten nutzbar.
- Die Dokumentation ist vollständig.
- Version 1.0 ist veröffentlicht.

---

## 4. Projektabschluss – Version 1.0

Body Progress v1.0 gilt als abgeschlossen, wenn sämtliche Milestones M0 bis M9 abgeschlossen sind und die Anwendung produktiv genutzt werden kann.

### Release-Funktionsumfang

- Persönlicher Login
- Profilverwaltung
- Körpermessungen erstellen, bearbeiten und löschen
- Automatische BMI-Berechnung
- Dashboard mit KFA- und Gewichtsfortschritt
- Verlaufsdiagramme und Statistiken
- Tägliche Ziele
- 365-Tage-Jahresübersicht
- Automatische Gewichtsmeilensteine
- Private Fortschrittsfotos
- Photo Alignment Guide
- Installierbare PWA
- Responsives Design
- Basis-Offline-Unterstützung
- Zentrale Datenspeicherung
- Zugriff von verschiedenen Geräten
- Backups und grundlegende Sicherheitsmaßnahmen
- Technische Dokumentation und Tests

### Nicht Bestandteil von v1.0

- Mehrbenutzerverwaltung
- Öffentliche Registrierung
- Soziale Funktionen
- KI-gestützte Körperanalyse
- Automatischer Fotovergleich
- Offline-Dateneingabe mit Synchronisierung
- Integration externer Fitness-Tracker
- Native Android- oder iOS-App

---

## 5. Entwicklungs- und Dokumentationsprozess

Für jeden Milestone werden vor Beginn konkrete GitHub Issues erstellt.

Jeder Milestone und seine Issues sollen folgende Informationen enthalten:

- **Objective:** Was soll erreicht werden?
- **Scope:** Welche Funktionen gehören dazu?
- **Learning Goals:** Was soll dabei gelernt werden?
- **Prerequisites:** Welche Voraussetzungen müssen erfüllt sein?
- **Technical Concepts:** Welche Technologien und Konzepte sind relevant?
- **Deliverables:** Welche Ergebnisse müssen vorliegen?
- **Definition of Done:** Wann gilt die Arbeit als abgeschlossen?

Während der Entwicklung werden wichtige Erkenntnisse und technische Entscheidungen im Wiki dokumentiert.

### Empfohlener Arbeitsablauf

1. Milestone und Umfang prüfen.
2. Benötigte Kenntnisse und technische Konzepte recherchieren.
3. Milestone in überschaubare Issues aufteilen.
4. Eigenständig eine Lösung planen.
5. Implementierung durchführen.
6. Tests und manuelle Prüfungen durchführen.
7. Ergebnisse dokumentieren.
8. Definition of Done überprüfen.
9. Milestone abschließen.

### Grundsatz

Die Roadmap definiert das Ziel und den Rahmen der Entwicklung. Sie schreibt nicht jeden einzelnen Implementierungsschritt vor.

Die konkrete technische Umsetzung soll während der Entwicklung eigenständig erarbeitet und bei Bedarf dokumentiert werden. Technische Entscheidungen dürfen angepasst werden, wenn sich im Entwicklungsprozess bessere Lösungen ergeben. Wesentliche Änderungen müssen nachvollziehbar festgehalten werden.