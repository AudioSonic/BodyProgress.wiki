# 03 – Architecture

## 1. Architecture Overview

Body Progress verwendet eine klassische Client-Server-Architektur.

Das Frontend wird mit React entwickelt und kommuniziert über eine REST API mit einem ASP.NET Core Backend. Das Backend verarbeitet Anfragen, verwaltet die Geschäftslogik und greift auf eine zentrale PostgreSQL-Datenbank zu.

Für die Speicherung von Fortschrittsfotos wird ein separater Cloud-Dateispeicher verwendet.

Die Architektur soll einfach, wartbar und für einen einzelnen Entwickler verständlich bleiben.

### Architecture Principles

| Prinzip | Beschreibung |
|---|---|
| Simplicity | Möglichst einfache und nachvollziehbare Architektur |
| Separation of Concerns | Frontend, Backend und Datenbank haben klar getrennte Aufgaben |
| Maintainability | Verständlicher und wartbarer Quellcode |
| Scalability | Erweiterungen sollen ohne grundlegende Architekturänderungen möglich sein |
| Security | Persönliche Daten und Fotos müssen geschützt sein |
| Reliability | Daten müssen dauerhaft und zuverlässig gespeichert werden |

## 2. System Architecture

### 2.1 High-Level Architecture

Die Anwendung besteht aus vier Hauptkomponenten:

1. **Frontend:** React Progressive Web App.
2. **Backend:** ASP.NET Core Web API.
3. **Database:** PostgreSQL.
4. **File Storage:** Cloud Object Storage für Fortschrittsfotos.

### Architecture Diagram

```mermaid
flowchart TD
    U[User]
    FE[React PWA]
    API[ASP.NET Core Web API]
    DB[(PostgreSQL)]
    FS[Cloud Object Storage]

    U <--> FE
    FE <-->|HTTPS / REST API| API
    API <--> DB
    API <--> FS
```

### 2.2 Component Responsibilities

**Frontend – React PWA**

Das Frontend ist für die Darstellung und Interaktion mit dem Benutzer verantwortlich.

Aufgaben:
- Darstellung aller Anwendungsbereiche.
- Navigation zwischen den Ansichten.
- Erfassung und Validierung von Benutzereingaben.
- Darstellung von Diagrammen und Statistiken.
- Kommunikation mit der REST API.
- Verwaltung des lokalen UI-Zustands.
- Bereitstellung der PWA-Funktionalität.

Das Frontend enthält keine direkte Datenbankverbindung.

**Backend – ASP.NET Core Web API**

Das Backend stellt die zentrale Schnittstelle zwischen Frontend, Datenbank und Dateispeicher dar.

Aufgaben:
- Bereitstellung der REST API.
- Verarbeitung eingehender Anfragen.
- Validierung übermittelter Daten.
- Umsetzung der Anwendungslogik.
- Berechnung abgeleiteter Werte, soweit serverseitig erforderlich.
- Datenbankzugriff über Entity Framework Core.
- Verwaltung der Authentifizierung und Autorisierung.
- Verwaltung der Fortschrittsfotos.

Das Backend ist die zentrale Instanz für die dauerhafte Speicherung und Verarbeitung der Anwendungsdaten.

**Database – PostgreSQL**

PostgreSQL speichert sämtliche strukturierten Anwendungsdaten.

Dazu gehören:
- Benutzerinformationen.
- Körpermessungen.
- Tägliche Ziele.
- Milestone-Daten, sofern später erforderlich.
- Informationen zu Fortschrittsfotos.
- Persönliche Anwendungseinstellungen.

Die Datenbank wird zentral gehostet und ist nicht an ein bestimmtes Endgerät gebunden.

**File Storage – Cloud Object Storage**

Der Dateispeicher übernimmt die Speicherung von Bilddateien.

Dazu gehören:
- Gesicht frontal.
- Gesicht seitlich.
- Ganzkörper frontal.
- Ganzkörper seitlich.

Die eigentlichen Bilddateien werden nicht direkt in PostgreSQL gespeichert.

Stattdessen enthält die Datenbank die notwendigen Metadaten und Speicherreferenzen zu den jeweiligen Bildern.

Der Dateispeicher muss private Zugriffe unterstützen. Fotos dürfen nicht ohne entsprechende Berechtigung öffentlich erreichbar sein.

Der konkrete Cloud-Anbieter wird zu einem späteren Zeitpunkt festgelegt.

## 3. Technology Stack

Folgende Technologien sind für Version 1.0 vorgesehen:

### 3.1 Frontend

| Technologie | Verwendung |
|---|---|
| React | UI-Entwicklung |
| TypeScript | Programmiersprache |
| Vite | Entwicklungsumgebung und Build Tool |
| CSS Modules / CSS | Styling |
| Recharts | Diagramme |
| React Router | Navigation |
| PWA / Service Worker | Installierbarkeit und Caching |

Das Frontend wird als Single Page Application (SPA) entwickelt.

Die Navigation zwischen den verschiedenen Ansichten erfolgt clientseitig.

### 3.2 Backend

| Technologie | Verwendung |
|---|---|
| C# | Programmiersprache |
| ASP.NET Core Web API | Backend und REST API |
| Entity Framework Core | Datenbankzugriff |
| Npgsql | PostgreSQL-Anbindung |
| ASP.NET Core Authentication | Authentifizierung und Zugriffsschutz |

Das Backend wird als eigenständige ASP.NET Core Anwendung entwickelt.

### 3.3 Database

| Technologie | Verwendung |
|---|---|
| PostgreSQL | Relationale Datenbank |
| Entity Framework Core | ORM |
| EF Core Migrations | Verwaltung von Datenbankänderungen |

### 3.4 Development Tools

| Tool | Verwendung |
|---|---|
| Visual Studio Code | Code-Editor |
| Git | Versionsverwaltung |
| GitHub | Repository und Projektorganisation |
| GitHub Wiki | Projektdokumentation |
| Swagger / OpenAPI | API-Dokumentation und Tests |
| Browser DevTools | Frontend-Debugging |

## 4. Frontend Architecture

Das Frontend wird mit React und TypeScript entwickelt.

Die Struktur soll übersichtlich bleiben und sich an den einzelnen Funktionsbereichen der Anwendung orientieren.

### 4.1 Component Structure

Die Benutzeroberfläche wird aus wiederverwendbaren Komponenten zusammengesetzt.

Grundlegende Komponentenbereiche:

- **Layout:** Navigation, Sidebar, Bottom Navigation und allgemeiner Seitenaufbau.
- **Pages:** Die einzelnen Anwendungsansichten.
- **Components:** Wiederverwendbare UI-Elemente.
- **Features:** Funktionsspezifische Komponenten und Logik.
- **Services:** Kommunikation mit dem Backend.
- **Types:** TypeScript-Typdefinitionen.

### 4.2 State Management

Für Version 1.0 wird zunächst das integrierte React State Management verwendet.

Dazu gehören:
- useState
- useEffect
- useContext

Ein zusätzliches State-Management-Framework ist zunächst nicht vorgesehen.

Serverdaten werden über API-Aufrufe geladen und bei Bedarf aktualisiert.

### 4.3 Frontend Responsibilities

Das Frontend ist verantwortlich für:
- Darstellung der Daten.
- Benutzerinteraktionen.
- Formularvalidierung.
- Navigation.
- Diagrammvisualisierung.
- Anzeige von Ladezuständen und Fehlermeldungen.

Die eigentliche Datenpersistenz erfolgt ausschließlich über das Backend.

## 5. Backend Architecture

Das Backend wird als monolithische ASP.NET Core Web API entwickelt.

Das bedeutet, dass sämtliche Backend-Funktionen innerhalb einer Anwendung liegen.

Es werden keine Microservices oder separat betriebenen Backend-Anwendungen benötigt.

### 5.1 Architectural Structure

Das Backend verwendet eine einfache, logisch getrennte Struktur.

| Bereich | Verantwortung |
|---|---|
| Controllers | Verarbeitung von HTTP-Anfragen |
| DTOs | Definition der Daten, die über die API übertragen werden |
| Models / Entities | Abbildung der Datenbankobjekte |
| Data | Datenbankzugriff und DbContext |
| Services | Anwendungslogik, wenn diese ausgelagert werden muss |

Die Struktur soll keine unnötigen Abstraktionen enthalten.

Insbesondere werden zusätzliche Interfaces, Repository-Patterns oder komplexe Service-Layer nicht vorsorglich eingeführt.

### 5.2 Request Flow

Eine typische Anfrage durchläuft folgende Schritte:

1. Das Frontend sendet eine HTTP-Anfrage.
2. Der zuständige Controller empfängt die Anfrage.
3. Die übermittelten Daten werden validiert.
4. Die notwendige Anwendungslogik wird ausgeführt.
5. Entity Framework Core greift auf die Datenbank zu.
6. Das Backend erstellt eine passende HTTP-Antwort.
7. Das Frontend verarbeitet und visualisiert das Ergebnis.

### 5.3 API Communication

Die Kommunikation zwischen Frontend und Backend erfolgt über eine REST API.

Verwendete HTTP-Methoden:

| Methode | Verwendung |
|---|---|
| GET | Daten abrufen |
| POST | Neue Daten erstellen |
| PUT | Bestehende Daten aktualisieren |
| DELETE | Daten löschen |

Die API verwendet JSON als standardisiertes Austauschformat.

HTTP-Statuscodes werden entsprechend dem Ergebnis einer Anfrage verwendet.

## 6. Database Architecture

PostgreSQL übernimmt die dauerhafte Speicherung aller strukturierten Daten.

Entity Framework Core wird als Object Relational Mapper (ORM) verwendet.

### 6.1 Data Management

- Das Backend ist für sämtliche Datenbankzugriffe verantwortlich.
- Das Frontend greift niemals direkt auf PostgreSQL zu.
- Datenbankänderungen werden über EF Core Migrations verwaltet.
- Relationale Beziehungen werden über Entity Framework Core abgebildet.
- Daten werden dauerhaft und zentral gespeichert.

### 6.2 Data Integrity

Die Datenbank soll grundlegende Datenintegrität gewährleisten.

Dazu gehören:
- Primärschlüssel.
- Fremdschlüssel.
- Eindeutige Einschränkungen, wo erforderlich.
- Geeignete Datentypen.
- Pflichtfelder und optionale Felder.

Die konkreten Entitäten und Beziehungen werden in **04 – Data Model** definiert.

## 7. Authentication & Security

Body Progress ist eine persönliche Single-User-Anwendung.

Trotzdem müssen sämtliche persönlichen Daten geschützt werden.

### 7.1 Authentication

- Die Anwendung besitzt einen persönlichen Login.
- Es gibt keine öffentliche Registrierung.
- Nur der autorisierte Benutzer darf auf die Anwendungsdaten zugreifen.
- Authentifizierungsinformationen werden sicher verarbeitet.

Die konkrete Implementierung der Authentifizierung wird während der technischen Planung festgelegt.

### 7.2 Authorization

Das Backend muss sicherstellen, dass ausschließlich authentifizierte Anfragen auf geschützte Ressourcen zugreifen können.

Auch bei einer Single-User-Anwendung darf nicht allein darauf vertraut werden, dass das Frontend bestimmte Funktionen oder Daten ausblendet.

### 7.3 Security Requirements

- HTTPS für die gesamte externe Kommunikation.
- Sichere Verwaltung von Zugangsdaten und Secrets.
- Keine Zugangsdaten im öffentlichen GitHub Repository.
- Serverseitige Validierung aller eingehenden Daten.
- Geschützte Foto- und Dateizugriffe.
- Keine öffentlich zugänglichen persönlichen Messdaten.

## 8. PWA Architecture

Body Progress wird als Progressive Web App bereitgestellt.

Dadurch kann die Anwendung auf unterstützten Geräten installiert und ähnlich einer nativen Anwendung verwendet werden.

### 8.1 PWA Features

- Installierbarkeit.
- Web App Manifest.
- Service Worker.
- Caching statischer Ressourcen.
- App-Icon und eigener Startbildschirm.
- Responsive Darstellung.

### 8.2 Offline Strategy

Version 1.0 unterstützt ausschließlich grundlegende Offline-Funktionalität.

Folgende Inhalte können lokal zwischengespeichert werden:
- Statische Frontend-Ressourcen.
- Stylesheets.
- JavaScript-Dateien.
- App-Icons und weitere statische Inhalte.

Die Erfassung und Speicherung neuer Messungen sowie Änderungen an täglichen Zielen benötigen eine aktive Internetverbindung.

Eine automatische Synchronisierung offline erfasster Daten ist nicht vorgesehen.

## 9. Data Availability & Persistence

Ein wichtiges Ziel von Body Progress ist die geräteübergreifende Verfügbarkeit aller persönlichen Daten.

Die Daten werden zentral gespeichert und sind nach erfolgreicher Authentifizierung von unterschiedlichen Geräten erreichbar.

Beispiel:

1. Eine Messung wird auf dem Smartphone erstellt.
2. Das Frontend sendet die Daten an das Backend.
3. Das Backend speichert die Messung in PostgreSQL.
4. Auf dem PC wird Body Progress geöffnet.
5. Die gespeicherte Messung wird über die API abgerufen und angezeigt.

Die Geräte benötigen keine direkte Verbindung zueinander.

### Backup Strategy

Die produktive Datenbank muss regelmäßig gesichert werden.

Auch die gespeicherten Fotos müssen in die Backup-Strategie einbezogen werden.

Konkrete Backup-Intervalle und Wiederherstellungsverfahren werden während der Deployment-Planung definiert.

## 10. Deployment Architecture

Die Anwendung wird zentral gehostet.

Die geplante Verteilung:

| Komponente | Hosting |
|---|---|
| React PWA | Static Web Hosting |
| ASP.NET Core API | Server Hosting |
| PostgreSQL | Managed Database oder eigener Datenbankserver |
| Fotos | Cloud Object Storage |

Die konkreten Hosting-Anbieter werden während der späteren Deployment-Planung ausgewählt.

Frontend, Backend, Datenbank und Dateispeicher müssen unabhängig voneinander aktualisiert und verwaltet werden können.

## 11. Architectural Constraints

Für Version 1.0 gelten folgende Architekturentscheidungen und Einschränkungen:

- Monolithisches ASP.NET Core Backend.
- React Single Page Application.
- REST API als Kommunikationsschnittstelle.
- PostgreSQL als zentrale Datenbank.
- Entity Framework Core als ORM.
- Externer Dateispeicher für Fotos.
- Single-User-Anwendung.
- Keine Microservices.
- Keine komplexen Repository- oder CQRS-Architekturen.
- Kein zusätzliches globales State-Management-Framework.
- Keine vollständige Offline-Datensynchronisierung.

## 12. Future Extensibility

Die Architektur soll spätere Erweiterungen ermöglichen, ohne die Grundstruktur der Anwendung grundlegend verändern zu müssen.

Denkbare zukünftige Erweiterungen:

- Weitere Statistikfunktionen.
- Fotovergleiche.
- Erweiterte Fortschrittsanalysen.
- Zusätzliche Messwerte.
- Weitere PWA-Funktionen.
- Integration externer Fitnessdaten.

Diese Funktionen gehören nicht zum Umfang von Version 1.0.

Die Architektur wird jedoch so gestaltet, dass sie bei Bedarf erweitert werden kann.

## 13. Architecture Decisions Summary

| Bereich | Entscheidung |
|---|---|
| Architecture | Client-Server |
| Frontend | React + TypeScript |
| Build Tool | Vite |
| Frontend Type | SPA / PWA |
| Backend | ASP.NET Core Web API |
| Backend Structure | Einfacher Monolith |
| Communication | REST API / JSON |
| ORM | Entity Framework Core |
| Database | PostgreSQL |
| File Storage | Cloud Object Storage |
| Authentication | Persönlicher Login |
| State Management | React Hooks / Context |
| Deployment | Zentrales Cloud-Hosting |
| Offline | Basic Caching |

## 14. Definition of Done

Das Architekturkonzept gilt als abgeschlossen, wenn:

- Die grundlegende Systemarchitektur definiert ist.
- Die Verantwortlichkeiten aller Hauptkomponenten dokumentiert sind.
- Der Technologiestack festgelegt ist.
- Die Frontend-Architektur beschrieben ist.
- Die Backend-Architektur beschrieben ist.
- Die Datenbankstrategie definiert ist.
- Die REST-Kommunikation festgelegt ist.
- Authentifizierung und Sicherheit berücksichtigt sind.
- Die PWA- und Offline-Strategie definiert ist.
- Die grundlegende Deployment-Strategie dokumentiert ist.
- Die Architekturentscheidungen nachvollziehbar dokumentiert sind.

**Status: Architecture – Entwurf zur Abstimmung.**