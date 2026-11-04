## 1. Architecture Overview

Body Progress verwendet eine klassische Client-Server-Architektur.

Die Anwendung besteht aus vier Hauptkomponenten:

1. **Frontend:** React PWA mit TypeScript.
2. **Backend:** ASP.NET Core Web API.
3. **Database:** PostgreSQL mit Entity Framework Core.
4. **File Storage:** Cloud Object Storage für Fortschrittsfotos.

Die Kommunikation zwischen Frontend und Backend erfolgt über eine REST API. Das Backend übernimmt die Anwendungslogik sowie sämtliche Datenbank- und Dateizugriffe.

Die Architektur soll einfach, wartbar und für einen einzelnen Entwickler verständlich bleiben.

## 2. Technology Stack

### Frontend

| Technologie | Verwendung |
|---|---|
| React | UI-Entwicklung |
| TypeScript | Programmiersprache |
| Vite | Build Tool |
| CSS / CSS Modules | Styling |
| React Router | Navigation |
| Recharts | Diagramme |
| PWA / Service Worker | Installierbarkeit und Caching |

Das Frontend wird als Single Page Application entwickelt.

### Backend und Datenbank

| Technologie | Verwendung |
|---|---|
| C# | Programmiersprache |
| ASP.NET Core Web API | Backend und REST API |
| Entity Framework Core | Datenbankzugriff |
| Npgsql | PostgreSQL-Anbindung |
| PostgreSQL | Relationale Datenbank |
| EF Core Migrations | Datenbankänderungen |

### Development Tools

| Tool | Verwendung |
|---|---|
| Visual Studio Code | Code-Editor |
| Git | Versionsverwaltung |
| GitHub | Repository und Projektorganisation |
| GitHub Wiki | Dokumentation |
| Swagger / OpenAPI | API-Dokumentation und Tests |
| Browser DevTools | Frontend-Debugging |

## 3. Frontend Architecture

Das Frontend wird in übersichtliche, funktional getrennte Bereiche aufgeteilt:

- **Layout:** Navigation und allgemeiner Seitenaufbau.
- **Pages:** Die einzelnen Anwendungsansichten.
- **Components:** Wiederverwendbare UI-Elemente.
- **Features:** Funktionsspezifische Komponenten und Logik.
- **Services:** Kommunikation mit dem Backend.
- **Types:** TypeScript-Typdefinitionen.

Für das State Management werden zunächst React Hooks und Context verwendet (`useState`, `useEffect`, `useContext`). Ein zusätzliches Framework ist nicht vorgesehen.

Das Frontend übernimmt Darstellung, Benutzerinteraktionen, Formularvalidierung, Navigation und Diagrammvisualisierung. Die dauerhafte Datenspeicherung erfolgt ausschließlich über das Backend.

## 4. Backend Architecture

Das Backend wird als monolithische ASP.NET Core Web API entwickelt. Sämtliche Backend-Funktionen befinden sich innerhalb einer Anwendung.

Die grundlegende Struktur:

| Bereich | Verantwortung |
|---|---|
| Controllers | Verarbeitung von HTTP-Anfragen |
| DTOs | API-Datenübertragung |
| Models / Entities | Datenbankobjekte |
| Data | DbContext und Datenbankzugriff |
| Services | Ausgelagerte Anwendungslogik |

Die Architektur soll keine unnötigen Abstraktionen enthalten. Repository-Patterns, CQRS und komplexe Service-Layer werden nicht vorsorglich eingeführt.

### Request Flow

1. Das Frontend sendet eine HTTP-Anfrage.
2. Der Controller verarbeitet die Anfrage.
3. Die Daten werden validiert.
4. Die notwendige Anwendungslogik wird ausgeführt.
5. Entity Framework Core greift auf die Datenbank zu.
6. Das Backend liefert eine HTTP-Antwort zurück.
7. Das Frontend verarbeitet und visualisiert das Ergebnis.

### API Communication

Die Kommunikation erfolgt über eine REST API mit JSON als Austauschformat.

| Methode | Verwendung |
|---|---|
| GET | Daten abrufen |
| POST | Daten erstellen |
| PUT | Daten aktualisieren |
| DELETE | Daten löschen |

HTTP-Statuscodes werden entsprechend dem Ergebnis der Anfrage verwendet.

## 5. Database & File Storage

PostgreSQL speichert sämtliche strukturierten Anwendungsdaten, darunter Benutzerinformationen, Körpermessungen, tägliche Ziele, Foto-Metadaten und Anwendungseinstellungen.

Entity Framework Core übernimmt den Datenbankzugriff und die Verwaltung von Datenbankänderungen über Migrations.

Die Datenbank gewährleistet grundlegende Datenintegrität durch Primär- und Fremdschlüssel, eindeutige Einschränkungen sowie geeignete Datentypen.

Fortschrittsfotos werden nicht direkt in PostgreSQL gespeichert. Stattdessen werden sie in einem privaten Cloud Object Storage abgelegt. Die Datenbank enthält die zugehörigen Metadaten und Speicherreferenzen.

Der konkrete Cloud-Anbieter wird später festgelegt.

## 6. Authentication & Security

Body Progress ist eine persönliche Single-User-Anwendung.

- Persönlicher Login ohne öffentliche Registrierung.
- Zugriff auf geschützte Ressourcen ausschließlich für authentifizierte Benutzer.
- HTTPS für externe Kommunikation.
- Sichere Verwaltung von Zugangsdaten und Secrets.
- Serverseitige Validierung aller eingehenden Daten.
- Geschützte Zugriffe auf Fotos und persönliche Messdaten.
- Keine Zugangsdaten oder Secrets im GitHub Repository.

Das Backend ist für die Zugriffskontrolle verantwortlich. Es darf nicht allein darauf vertraut werden, dass das Frontend geschützte Inhalte ausblendet.

## 7. PWA & Offline Strategy

Body Progress wird als Progressive Web App bereitgestellt.

Vorgesehene Funktionen:
- Installierbarkeit auf unterstützten Geräten.
- Web App Manifest und Service Worker.
- Eigenes App-Icon und Startbildschirm.
- Caching statischer Frontend-Ressourcen.
- Responsive Darstellung.

Die Offline-Unterstützung bleibt bewusst einfach. Statische Ressourcen können lokal zwischengespeichert werden. Das Erfassen und Ändern von Daten benötigt eine aktive Internetverbindung.

Eine Offline-Datenerfassung mit anschließender Synchronisierung ist nicht vorgesehen.

## 8. Data Availability & Deployment

Alle persönlichen Daten werden zentral gespeichert und sind nach erfolgreicher Authentifizierung geräteübergreifend verfügbar.

Die geplante Hosting-Struktur:

| Komponente | Hosting |
|---|---|
| React PWA | Static Web Hosting |
| ASP.NET Core API | Server Hosting |
| PostgreSQL | Managed Database oder eigener Server |
| Fotos | Cloud Object Storage |

Frontend, Backend, Datenbank und Dateispeicher werden unabhängig voneinander verwaltet.

Die produktive Datenbank und die gespeicherten Fotos müssen regelmäßig gesichert werden. Konkrete Backup-Intervalle und Wiederherstellungsverfahren werden während der Deployment-Planung festgelegt.

## 9. Architectural Constraints

Für Version 1.0 gelten folgende Einschränkungen:

- React Single Page Application.
- ASP.NET Core als monolithisches Backend.
- REST API mit JSON.
- PostgreSQL als zentrale Datenbank.
- Entity Framework Core als ORM.
- Externer Dateispeicher für Fotos.
- Single-User-Anwendung.
- Kein Microservice-Ansatz.
- Keine komplexen Repository- oder CQRS-Architekturen.
- Kein zusätzliches globales State-Management-Framework.
- Keine vollständige Offline-Datensynchronisierung.

Die Architektur soll spätere Erweiterungen ermöglichen, ohne die Grundstruktur verändern zu müssen. Denkbare Erweiterungen sind zusätzliche Statistiken, Fotovergleiche oder externe Fitnessintegrationen. Sie gehören nicht zum Umfang von Version 1.0.

## 10. Architecture Decisions Summary

| Bereich | Entscheidung |
|---|---|
| Architektur | Client-Server |
| Frontend | React + TypeScript + Vite |
| Frontend-Typ | SPA / PWA |
| Backend | ASP.NET Core Web API |
| Backend-Struktur | Monolith |
| Kommunikation | REST API / JSON |
| ORM | Entity Framework Core |
| Datenbank | PostgreSQL |
| Dateispeicher | Cloud Object Storage |
| Authentifizierung | Persönlicher Login |
| State Management | React Hooks / Context |
| Deployment | Zentrales Hosting |
| Offline | Basic Caching |

## 11. Definition of Done

Das Architekturkonzept gilt als abgeschlossen, wenn:

- Die Systemarchitektur und Verantwortlichkeiten definiert sind.
- Der Technologiestack festgelegt ist.
- Frontend- und Backend-Struktur beschrieben sind.
- Datenbank- und Dateispeicherstrategie definiert sind.
- REST-Kommunikation dokumentiert ist.
- Authentifizierung und Sicherheitsanforderungen berücksichtigt sind.
- PWA- und Offline-Strategie festgelegt sind.
- Die grundlegende Deployment- und Backup-Strategie dokumentiert ist.
- Alle Architekturentscheidungen nachvollziehbar festgehalten sind.

**Status: Architecture – Entwurf zur Abstimmung.**