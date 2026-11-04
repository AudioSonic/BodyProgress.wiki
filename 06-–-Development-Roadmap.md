## 1. Ziel der Roadmap

Diese Roadmap definiert den Entwicklungsprozess von Body Progress v1.0. Das Projekt wird in aufeinander aufbauende Milestones unterteilt. Jeder Milestone besitzt ein konkretes Ziel, einen definierten Umfang, Lernziele und eine Definition of Done.

**Entwicklungsprinzipien:**
- Eigenständige Implementierung und Problemlösung.
- Projektbasiertes Lernen durch praktische Anwendung.
- Schrittweise Steigerung der technischen Komplexität.
- Dokumentation wichtiger Erkenntnisse und Entscheidungen.
- Qualität und Verständlichkeit vor Geschwindigkeit.
- Ein Milestone gilt erst nach Erfüllung seiner Definition of Done als abgeschlossen.

## 2. Milestone Overview

| Milestone | Bezeichnung | Schwerpunkt |
|---|---|---|
| M0 | Project Planning | Planung und Dokumentation |
| M1 | Project Foundation | Entwicklungsumgebung und Grundstruktur |
| M2 | Backend & Database | API, Datenbank und Authentifizierung |
| M3 | Measurement Management | Messungen und Profilverwaltung |
| M4 | Dashboard | Zentrale Fortschrittsübersicht |
| M5 | Progress & Statistics | Statistiken und Diagramme |
| M6 | Daily Goals & Year Overview | Tagesziele und Jahresübersicht |
| M7 | Milestones & Progress Photos | Meilensteine und Fortschrittsfotos |
| M8 | PWA & User Experience | Installation und Benutzerfreundlichkeit |
| M9 | Testing & Release | Qualitätssicherung und Veröffentlichung |

## 3. Milestones

### M0 – Project Planning

<badge color="warning">In Bearbeitung</badge>

**Ziel:** Eine vollständige und nachvollziehbare Planungsgrundlage für die Entwicklung schaffen.

**Umfang:**
- Projektziele und Anforderungen definieren.
- UI/UX-Konzept erstellen.
- Architektur und Technologie-Stack festlegen.
- Datenmodell und API-Konzept entwerfen.
- Entwicklungsroadmap erstellen.
- GitHub Repository und Wiki einrichten.
- Entwicklungsprozess und Glossar dokumentieren.

**Lernziele:** Anforderungen formulieren, Architekturentscheidungen treffen, Datenmodelle entwerfen und ein Softwareprojekt eigenständig planen.

**Ergebnisse:** Abgestimmte Projektdokumentation, Entwicklungsroadmap und eingerichtetes Repository.

**Definition of Done:**
- Anforderungen und UI/UX sind dokumentiert.
- Architektur, Datenmodell und API sind abgestimmt.
- Alle Milestones sind definiert.
- Repository und Wiki sind eingerichtet.
- Der Entwicklungsprozess ist dokumentiert.

### M1 – Project Foundation

**Ziel:** Eine funktionierende Entwicklungsumgebung sowie die grundlegende Frontend- und Backend-Struktur aufbauen.

**Umfang:**
- React, TypeScript und Vite einrichten.
- React Router und grundlegendes Layout integrieren.
- Navigation und zentrale Styles vorbereiten.
- ASP.NET Core Web API erstellen.
- Swagger, Konfiguration, Logging und Dependency Injection einrichten.
- Frontend und Backend verbinden.
- Git-Workflow und Entwicklungsdokumentation etablieren.

**Lernziele:** Projektstrukturen, TypeScript, ASP.NET Core, Dependency Injection, HTTP-Kommunikation und Git verstehen.

**Ergebnisse:** Startfähiges Frontend und Backend, funktionierende Navigation und API-Verbindung.

**Definition of Done:**
- Frontend und Backend starten lokal.
- Beide Projekte besitzen eine nachvollziehbare Struktur.
- Die Kommunikation zwischen Frontend und Backend funktioniert.
- Navigation und Git-Workflow sind eingerichtet.

### M2 – Backend & Database

**Ziel:** Eine funktionsfähige Backend-Grundlage mit Datenbank, API und Authentifizierung entwickeln.

**Umfang:**
- PostgreSQL und Entity Framework Core einrichten.
- Entities, DbContext, Beziehungen und Migrationen umsetzen.
- REST-Endpunkte und DTOs erstellen.
- Validierung und ProblemDetails integrieren.
- Asynchrone Datenbankzugriffe verwenden.
- Cookie Authentication mit Login und Logout implementieren.
- Geschützte Endpunkte und Benutzerprofilzugriff einrichten.
- HTTPS, sichere Cookies, CSRF-Schutz und CORS beziehungsweise Same-Origin berücksichtigen.

**Lernziele:** REST-APIs, SQL, relationale Datenbanken, EF Core, DTOs, Validierung und Authentifizierung verstehen.

**Ergebnisse:** Funktionierende Datenbank, umgesetztes Datenmodell, API-Grundstruktur und geschützte Endpunkte.

**Definition of Done:**
- Datenbankverbindung und Migrationen funktionieren.
- Entities und Beziehungen sind umgesetzt.
- Login und Logout funktionieren.
- Geschützte Endpunkte sind abgesichert.
- Eingaben werden serverseitig validiert.
- Fehler werden nachvollziehbar zurückgegeben.

### M3 – Measurement Management

**Ziel:** Körpermessungen und persönliche Grundeinstellungen vollständig verwalten können.

**Umfang:**
- Profilverwaltung und Körpergröße.
- Messungen erstellen, anzeigen, bearbeiten und löschen.
- Messungen chronologisch auflisten und nach Zeitraum filtern.
- Gewicht, KFA und optionale Körperumfänge erfassen.
- BMI automatisch berechnen.
- Eingaben und Wertebereiche validieren.

**Lernziele:** CRUD-Funktionen, React-Formulare, API-Kommunikation, Validierung und Komponentenstruktur.

**Ergebnisse:** Profilverwaltung, Messungsübersicht und vollständige Messungsverwaltung.

**Definition of Done:**
- Messungen können vollständig verwaltet werden.
- Daten werden dauerhaft gespeichert.
- Messungen werden chronologisch angezeigt.
- BMI wird korrekt berechnet.
- Validierung und Fehlermeldungen funktionieren.

### M4 – Dashboard

**Ziel:** Eine zentrale Übersicht über den aktuellen Stand der Challenge entwickeln.

**Umfang:**
- Aktuelle Messung und Körperwerte anzeigen.
- KFA-Fortschritt als Progress Ring darstellen.
- Gewichtsfortschritt als Progress Bar darstellen.
- BMI anzeigen.
- Tagesziele und nächsten Milestone anzeigen.
- Letzte Messung darstellen.
- Verknüpfung zur neuen Messung bereitstellen.
- Aggregierten Dashboard-Endpunkt implementieren.

**Lernziele:** API-Aggregation, Datenberechnung, dynamische UI-Komponenten sowie Lade-, Leer- und Fehlerzustände.

**Ergebnisse:** Vollständig funktionsfähiges Dashboard mit Fortschrittsanzeigen.

**Definition of Done:**
- Aktuelle Daten werden korrekt angezeigt.
- KFA- und Gewichtsfortschritt werden korrekt berechnet.
- Fehlende Messungen werden sinnvoll behandelt.
- Dashboard-Daten werden über den vorgesehenen API-Endpunkt geladen.

### M5 – Progress & Statistics

**Ziel:** Die körperliche Entwicklung über verschiedene Zeiträume visualisieren.

**Umfang:**
- Diagramme für Gewicht, KFA, BMI und alle fünf Körperumfänge.
- Auswahl verschiedener Zeiträume: 1 Monat, 3 Monate, 6 Monate, 1 Jahr und gesamter Zeitraum.
- Interaktive Messpunkte mit Datum und Wert.
- Zugehörige Messungsliste anzeigen.

**Lernziele:** Datenvisualisierung, Recharts, Datenfilterung, Sortierung und interaktive Komponenten.

**Ergebnisse:** Verlaufsseite mit Diagrammen, Zeitraumfiltern und Messungsliste.

**Definition of Done:**
- Alle vorgesehenen Messwerte sind auswählbar.
- Diagramme zeigen korrekte Daten.
- Zeiträume können gewechselt werden.
- Messpunkte zeigen Datum und Wert.
- Fehlende Daten werden sinnvoll dargestellt.

### M6 – Daily Goals & Year Overview

**Ziel:** Tägliche Aktivitäten dokumentieren und den Fortschritt über die gesamte Challenge visualisieren.

**Umfang:**
- Kraftsport, Ernährung und Cardio erfassen.
- Tagesziele nachträglich bearbeiten.
- Maximal einen Datensatz pro Datum speichern.
- Nur bei mindestens einem dokumentierten Ziel einen Datensatz erstellen.
- 365-Tage-Übersicht mit Monatsgruppierung umsetzen.
- Tagesstatus farblich darstellen.
- Vergangene Tage auswählen und Tagesdetails anzeigen.

**Statusregeln:**
- Grün: Alle drei Ziele erreicht.
- Gelb: Ein oder zwei Ziele erreicht.
- Rot: Kein Ziel erreicht, sofern ein Datensatz existiert.
- Neutral: Vergangener Tag ohne Eintrag.
- Grau: Zukunft.

**Lernziele:** Datumsverarbeitung, Kalenderlogik, Datenaggregation, CSS Grid und API-Upsert.

**Ergebnisse:** Tageszielverwaltung und interaktive Jahresübersicht.

**Definition of Done:**
- Tagesziele können erfasst und bearbeitet werden.
- Pro Datum existiert höchstens ein Datensatz.
- Die Jahresübersicht umfasst den gesamten Challenge-Zeitraum.
- Statusfarben entsprechen den festgelegten Regeln.
- Vergangene Tage ohne Eintrag bleiben neutral.

### M7 – Milestones & Progress Photos

**Ziel:** Zwischenziele und visuelle Fortschrittsdokumentation integrieren.

**Umfang:**

**Milestones**
- Vordefinierte Gewichtsetappen anzeigen.
- Fortschritt und Status visualisieren.
- Erkennung anhand von drei beliebigen qualifizierenden Messungen.
- Erreichte Milestones dauerhaft speichern.
- Vertikale Timeline umsetzen.

**Progress Photos**
- Vier optionale Fotoperspektiven unterstützen.
- Fotos einer Messung zuordnen.
- Nach Messdatum gruppieren.
- Gewicht und KFA zum Fotodatum anzeigen.
- Fotos privat speichern, anzeigen und löschen.

**Photo Alignment Guide**
- SVG-Silhouetten für alle vier Perspektiven.
- Kamera-Overlay standardmäßig aktivieren.
- Transparenz anpassen und Overlay deaktivieren können.
- Overlay nicht in das gespeicherte Foto einbrennen.

**Backend**
- Foto-Upload über die API.
- Serverseitige Validierung.
- Speicherung im Cloud Object Storage.
- Geschützte Zugriffsrechte.

**Lernziele:** Datei-Uploads, Multipart-Requests, Cloud Storage, SVG, Camera API und Geschäftslogik.

**Ergebnisse:** Milestone-Timeline, Foto-Galerie, Upload-Funktion und Alignment Guide.

**Definition of Done:**
- Milestones werden korrekt erkannt und dauerhaft gespeichert.
- Alle vier Fotoperspektiven können optional gespeichert werden.
- Fotos sind der richtigen Messung zugeordnet.
- Fotos sind nur authentifiziert zugänglich.
- Der Alignment Guide funktioniert für alle Perspektiven.

### M8 – PWA & User Experience

**Ziel:** Body Progress als installierbare, responsive Webanwendung bereitstellen.

**Umfang:**
- Web App Manifest und Service Worker einrichten.
- Installierbarkeit und App-Icons konfigurieren.
- Statische Ressourcen cachen.
- Smartphone-, Tablet- und Desktop-Layouts optimieren.
- Mobile Bottom Navigation und Desktop Sidebar umsetzen.
- Lade-, Fehler- und Erfolgszustände vereinheitlichen.
- Formulare, Touch-Bedienung und Accessibility verbessern.
- Verständliche Offline-Hinweise integrieren.

**Lernziele:** PWA, Service Worker, Caching, Responsive Design und Accessibility.

**Ergebnisse:** Installierbare PWA mit responsiver Oberfläche und grundlegender Offline-Unterstützung.

**Definition of Done:**
- Anwendung kann auf unterstützten Geräten installiert werden.
- Statische Ressourcen werden korrekt gecacht.
- Offline-Zustände werden verständlich dargestellt.
- Änderungen an Messungen und Tageszielen benötigen eine Internetverbindung.
- Alle Ansichten sind auf Smartphone, Tablet und Desktop bedienbar.

### M9 – Testing & Release

**Ziel:** Die Anwendung umfassend prüfen, absichern und als Version 1.0 veröffentlichen.

**Umfang:**

**Testing**
- Unit Tests für wichtige Geschäftslogik.
- Backend-Integrationstests.
- Frontend-Komponententests.
- Tests zentraler Benutzerabläufe.
- Validierungs-, Fehler- und Responsive-Tests.
- Authentifizierungs- und Zugriffsschutztests.

**Sicherheit**
- Zugriffsrechte, Cookies und CSRF-Schutz prüfen.
- API-Validierung und Fotozugriffe überprüfen.
- Secrets und Produktionskonfiguration absichern.

**Deployment**
- Frontend und Backend hosten.
- PostgreSQL und Cloud Object Storage produktiv einrichten.
- HTTPS aktivieren.
- Backups und Wiederherstellung einrichten und prüfen.

**Dokumentation**
- README und Deployment-Anleitung vervollständigen.
- Architektur und technische Entscheidungen aktualisieren.
- Bekannte Einschränkungen dokumentieren.
- Release Notes erstellen.

**Lernziele:** Testing, Fehleranalyse, CI/CD, Deployment, Sicherheit und Backups.

**Ergebnisse:** Getestete Anwendung, produktive Hosting-Umgebung, Backups und vollständige Dokumentation.

**Definition of Done:**
- Zentrale Funktionen sind getestet.
- Kritische Fehler sind behoben.
- Authentifizierung und Datenzugriffe sind abgesichert.
- Anwendung läuft produktiv über HTTPS.
- Datenbank und Fotos werden zuverlässig gespeichert.
- Backups und Wiederherstellung sind geprüft.
- Dokumentation ist vollständig.
- Body Progress v1.0 ist veröffentlicht.

## 4. Projektabschluss – Version 1.0

Body Progress v1.0 gilt als abgeschlossen, wenn alle Milestones M0 bis M9 abgeschlossen sind und die Anwendung produktiv genutzt werden kann.

**Release-Funktionsumfang:**
- Persönlicher Login und Profilverwaltung.
- Körpermessungen inklusive BMI-Berechnung.
- Dashboard mit KFA- und Gewichtsfortschritt.
- Verlaufsdiagramme und Statistiken.
- Tägliche Ziele und 365-Tage-Jahresübersicht.
- Automatische Gewichtsmilestones.
- Private Fortschrittsfotos und Photo Alignment Guide.
- Installierbare, responsive PWA.
- Basis-Offline-Unterstützung.
- Zentrale und geräteübergreifende Datenspeicherung.
- Backups, Sicherheitsmaßnahmen und technische Dokumentation.

**Nicht Bestandteil von v1.0:**
- Mehrbenutzerverwaltung und öffentliche Registrierung.
- Soziale Funktionen.
- KI-gestützte Körperanalyse.
- Automatischer Fotovergleich.
- Offline-Dateneingabe mit Synchronisierung.
- Externe Fitness-Tracker.
- Native Android- oder iOS-App.

## 5. Entwicklungs- und Dokumentationsprozess

Vor Beginn eines Milestones werden dessen Umfang und Voraussetzungen geprüft. Anschließend werden konkrete GitHub Issues erstellt.

Jeder Milestone und seine Issues berücksichtigen:
- Objective und Scope
- Learning Goals
- Prerequisites
- Technical Concepts
- Deliverables
- Definition of Done

**Empfohlener Arbeitsablauf:**

1. Milestone und Umfang prüfen.
2. Benötigte Kenntnisse und Konzepte recherchieren.
3. Milestone in überschaubare Issues aufteilen.
4. Eigenständig eine Lösung planen.
5. Implementierung durchführen.
6. Tests und manuelle Prüfungen durchführen.
7. Erkenntnisse und Entscheidungen dokumentieren.
8. Definition of Done überprüfen.
9. Milestone abschließen.

### Grundsatz

Die Roadmap definiert Ziele und Rahmenbedingungen, nicht jeden einzelnen Implementierungsschritt. Die technische Umsetzung soll eigenständig erarbeitet werden. Entscheidungen dürfen angepasst werden, wenn sich während der Entwicklung bessere Lösungen ergeben. Wesentliche Änderungen werden nachvollziehbar dokumentiert.