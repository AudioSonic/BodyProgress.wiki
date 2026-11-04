## 1. Overview

Die REST API bildet die Kommunikationsschnittstelle zwischen React-Frontend und ASP.NET Core Backend.

Sie ermöglicht das Abrufen, Erstellen, Aktualisieren und Löschen von Anwendungsdaten. Das Backend übernimmt Validierung, Geschäftslogik sowie sämtliche Zugriffe auf PostgreSQL und Cloud Object Storage.

**Grundprinzipien:**
- REST-basierte Ressourcenstruktur
- JSON als Standardformat
- Einheitliche Namensgebung und Antwortformate
- Serverseitige Validierung
- Geschützte Endpunkte
- Möglichst einfache API-Struktur

## 2. API Configuration

**Base URL (lokale Entwicklung):**

```text
https://localhost:7001/api
```

Die tatsächliche Adresse wird bei der Einrichtung des Backends festgelegt.

**Datenformate:**
- JSON für reguläre API-Anfragen und Antworten.
- `multipart/form-data` für Datei-Uploads.

**Naming Conventions:**
- Ressourcen im Plural.
- URLs in kebab-case.
- JSON-Eigenschaften in camelCase.
- Eindeutige IDs zur Identifikation einzelner Ressourcen.

## 3. HTTP Methods & Status Codes

| Method | Verwendung |
|---|---|
| GET | Daten abrufen |
| POST | Ressourcen erstellen |
| PUT | Ressourcen aktualisieren |
| DELETE | Ressourcen löschen |

| Status | Bedeutung |
|---|---|
| 200 | Anfrage erfolgreich |
| 201 | Ressource erstellt |
| 204 | Erfolgreich ohne Rückgabedaten |
| 400 | Ungültige Anfrage oder Validierungsfehler |
| 401 | Nicht authentifiziert |
| 403 | Zugriff nicht erlaubt |
| 404 | Ressource nicht gefunden |
| 409 | Konflikt mit bestehendem Datensatz |
| 500 | Unerwarteter Serverfehler |

## 4. API Endpoints

### 4.1 Authentication

Verwaltet Anmeldung und Authentifizierungsstatus. Eine öffentliche Registrierung ist nicht vorgesehen.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/login` | Anmelden |
| POST | `/api/auth/logout` | Abmelden |
| GET | `/api/auth/me` | Authentifizierungsstatus abrufen |

Die Anwendung verwendet serverseitige Cookie-Authentifizierung. Die Cookies werden sicher konfiguriert (HttpOnly, Secure, SameSite).

### 4.2 Dashboard

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/dashboard` | Dashboard-Daten abrufen |

Der Endpunkt liefert eine zusammengefasste Übersicht:
- Aktuelle Messung und BMI
- KFA- und Gewichtsfortschritt
- Nächster Milestone
- Tägliche Ziele des aktuellen Tages

Die Daten werden im Backend aus den vorhandenen Anwendungsdaten zusammengestellt.

### 4.3 Measurements

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/measurements` | Alle Messungen abrufen |
| GET | `/api/measurements/{id}` | Einzelne Messung abrufen |
| POST | `/api/measurements` | Messung erstellen |
| PUT | `/api/measurements/{id}` | Messung aktualisieren |
| DELETE | `/api/measurements/{id}` | Messung löschen |

**Query Parameters für GET:**

| Parameter | Beschreibung |
|---|---|
| from | Startdatum |
| to | Enddatum |

Ohne Filter werden alle Messungen chronologisch zurückgegeben.

Gewicht und KFA sind Pflichtfelder. Körperumfänge sind optional. Der BMI wird serverseitig anhand der hinterlegten Körpergröße berechnet und in der Antwort mitgeliefert.

### 4.4 Daily Goals

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/daily-goals` | Alle Tagesziele abrufen |
| GET | `/api/daily-goals/{date}` | Tagesziele eines Datums abrufen |
| PUT | `/api/daily-goals/{date}` | Tagesziele erstellen oder aktualisieren |

Der PUT-Endpunkt verwendet das Upsert-Prinzip:
- Existiert noch kein Datensatz, wird er erstellt.
- Existiert bereits ein Datensatz, wird er aktualisiert.

Pro Datum darf nur ein Datensatz existieren. Bei fehlendem Datensatz liefert GET eine entsprechende leere beziehungsweise nicht vorhandene Tagesinformation.

### 4.5 Milestones

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/milestones` | Alle Milestones abrufen |
| GET | `/api/milestones/{key}` | Einzelnen Milestone abrufen |

Die Milestone-Definitionen sind fest im Backend hinterlegt.

Die API liefert Kennung, Bezeichnung, Zielgewicht, Beschreibung, geschätztes Erreichungsdatum und aktuellen Status.

Ein Milestone gilt als erreicht, wenn mindestens drei beliebige Messungen das jeweilige Zielgewicht erreichen oder unterschreiten. Der Status wird dauerhaft über `MilestoneCompletion` gespeichert.

Ein manuelles Abhaken von Milestones ist nicht vorgesehen.

### 4.6 Progress Photos

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/measurements/{measurementId}/photos` | Fotos einer Messung abrufen |
| POST | `/api/measurements/{measurementId}/photos` | Foto hochladen |
| DELETE | `/api/photos/{id}` | Foto löschen |
| GET | `/api/photos/{id}/file` | Bilddatei abrufen |

Der Upload erfolgt über `multipart/form-data` mit folgenden Feldern:

| Field | Beschreibung |
|---|---|
| file | Bilddatei |
| photoType | Perspektive des Fotos |

Erlaubte Fotoarten: `FaceFront`, `FaceSide`, `BodyFront`, `BodySide`.

Die Bilddateien werden im privaten Cloud Object Storage gespeichert. PostgreSQL enthält die zugehörigen Metadaten und Speicherreferenzen. Der Dateiabruf erfolgt ausschließlich geschützt.

### 4.7 User Profile

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/profile` | Persönliches Profil abrufen |
| PUT | `/api/profile` | Persönliche Einstellungen aktualisieren |

Das Profil enthält unter anderem die Körpergröße, die für die BMI-Berechnung benötigt wird.

## 5. Request & Response Structure

Alle JSON-Eigenschaften verwenden camelCase.

Erfolgreiche GET- und POST-Anfragen liefern direkt das jeweilige Objekt oder eine Liste von Objekten zurück. Eine zusätzliche verschachtelte Standardstruktur wie `data`, `result` oder `payload` wird nicht verwendet.

**Error Responses:**

Für Fehler wird das standardisierte ASP.NET-Core-Format `ProblemDetails` verwendet.

Bei Validierungsfehlern können zusätzliche Informationen zu betroffenen Feldern zurückgegeben werden. Interne oder sensible Informationen dürfen nicht offengelegt werden.

## 6. Validation Rules

Alle eingehenden Daten werden serverseitig validiert.

**Measurements**
- Gewicht muss größer als 0 sein.
- KFA muss innerhalb eines gültigen Wertebereichs liegen.
- Messdatum muss gültig sein.
- Optionale Körpermaße dürfen nicht negativ sein.
- Pflichtfelder müssen vorhanden sein.

**Daily Goals**
- Gültiges Datum.
- Boolean-Werte für alle drei Ziele.
- Maximal ein Datensatz pro Datum.

**Progress Photos**
- Nur unterstützte Bildformate.
- Begrenzte Dateigröße.
- Nur die vier definierten Fotoarten.
- Zugehörige Messung muss existieren.
- Jede Perspektive darf pro Messung nur einmal vorhanden sein.

**User Profile**
- Körpergröße muss größer als 0 sein.
- Eingabe muss innerhalb eines sinnvollen Wertebereichs liegen.

## 7. Authentication & Authorization

Alle fachlichen API-Endpunkte sind geschützt. Ausnahmen sind ausschließlich die für die Anmeldung erforderlichen Endpunkte.

Die Authentifizierung erfolgt über serverseitige Cookies. Die Zugriffskontrolle wird im Backend durchgesetzt.

Bei Cookie-Authentifizierung müssen außerdem CSRF-Schutz sowie die passende CORS- und SameSite-Konfiguration berücksichtigt werden.

## 8. API Documentation & Testing

Die API wird über Swagger/OpenAPI dokumentiert.

Swagger dient während der Entwicklung zum:
- Einsehen vorhandener Endpunkte
- Prüfen von HTTP-Methoden und Parametern
- Nachvollziehen von Request- und Response-Modellen
- Ausführen von Beispielanfragen
- Untersuchen von API-Antworten und Fehlern

## 9. API Endpoints Summary

| Bereich | Method | Endpoint |
|---|---|---|
| Auth | POST | `/api/auth/login` |
| Auth | POST | `/api/auth/logout` |
| Auth | GET | `/api/auth/me` |
| Dashboard | GET | `/api/dashboard` |
| Measurements | GET | `/api/measurements` |
| Measurements | GET | `/api/measurements/{id}` |
| Measurements | POST | `/api/measurements` |
| Measurements | PUT | `/api/measurements/{id}` |
| Measurements | DELETE | `/api/measurements/{id}` |
| Daily Goals | GET | `/api/daily-goals` |
| Daily Goals | GET | `/api/daily-goals/{date}` |
| Daily Goals | PUT | `/api/daily-goals/{date}` |
| Milestones | GET | `/api/milestones` |
| Milestones | GET | `/api/milestones/{key}` |
| Photos | GET | `/api/measurements/{measurementId}/photos` |
| Photos | POST | `/api/measurements/{measurementId}/photos` |
| Photos | GET | `/api/photos/{id}/file` |
| Photos | DELETE | `/api/photos/{id}` |
| Profile | GET | `/api/profile` |
| Profile | PUT | `/api/profile` |

## 10. Out of Scope – API Version 1.0

- Öffentliche Registrierung und mehrere Benutzerkonten
- Rollen- und Rechteverwaltung
- Externe API- und Smartwatch-Integrationen
- KI-gestützte Analysen und Fotoanalyse
- Vollständige Offline-Synchronisierung
- Echtzeitkommunikation über WebSockets

## 11. Definition of Done

Die API Reference gilt als abgeschlossen, wenn:

- Alle benötigten API-Bereiche und Endpunkte definiert sind.
- HTTP-Methoden und Statuscodes festgelegt sind.
- Request- und Response-Formate beschrieben sind.
- Validierungsregeln dokumentiert sind.
- Authentifizierung und Autorisierung berücksichtigt sind.
- Datei-Upload und -Abruf spezifiziert sind.
- Swagger/OpenAPI vorgesehen ist.
- Die API-Struktur mit dem Data Model übereinstimmt.

**Status: API Reference – Entwurf zur Abstimmung.**