# 05 – API Reference

## 1. Overview

Die REST API bildet die zentrale Kommunikationsschnittstelle zwischen dem React-Frontend und dem ASP.NET Core Backend.

Das Frontend verwendet die API, um Anwendungsdaten abzurufen, neue Daten zu speichern und bestehende Daten zu aktualisieren oder zu löschen.

Das Backend übernimmt die Verarbeitung der Anfragen, die Validierung der Daten und die Kommunikation mit PostgreSQL sowie dem Cloud Object Storage.

### API Principles

| Prinzip | Beschreibung |
|---|---|
| REST | Ressourcenorientierte API-Struktur |
| JSON | Standardisiertes Austauschformat |
| HTTP | Verwendung der üblichen HTTP-Methoden |
| Consistency | Einheitliche Namensgebung und Antwortformate |
| Validation | Serverseitige Validierung aller Eingaben |
| Security | Geschützte Endpunkte und authentifizierter Zugriff |
| Simplicity | Möglichst wenige und verständliche Endpunkte |

## 2. API Configuration

### Base URL

Die API wird unter einer zentralen Basisadresse bereitgestellt.

Beispiel für die lokale Entwicklungsumgebung:

```text
https://localhost:7001/api
```

Die tatsächliche Adresse wird bei der Einrichtung des Backends festgelegt.

### Data Format

Die API verwendet JSON als Standardformat für den Datenaustausch.

HTTP-Header:

```http
Content-Type: application/json
Accept: application/json
```

Für Datei-Uploads wird `multipart/form-data` verwendet.

### Naming Conventions

- Ressourcen werden im Plural benannt.
- URLs verwenden kebab-case, sofern mehrere Wörter notwendig sind.
- JSON-Eigenschaften verwenden camelCase.
- HTTP-Methoden bestimmen die Art der Operation.
- IDs werden als eindeutige Ressourcenkennungen verwendet.

Beispiele:

```text
GET    /api/measurements
GET    /api/measurements/12
POST   /api/measurements
PUT    /api/measurements/12
DELETE /api/measurements/12
```

## 3. HTTP Methods & Status Codes

### HTTP Methods

| Method | Verwendung |
|---|---|
| GET | Daten abrufen |
| POST | Neue Ressourcen erstellen |
| PUT | Bestehende Ressourcen aktualisieren |
| DELETE | Ressourcen löschen |

### HTTP Status Codes

| Status | Bedeutung | Verwendung |
|---|---|---|
| 200 | OK | Anfrage erfolgreich |
| 201 | Created | Ressource erfolgreich erstellt |
| 204 | No Content | Erfolgreich ohne Rückgabedaten |
| 400 | Bad Request | Ungültige Anfrage oder Validierungsfehler |
| 401 | Unauthorized | Benutzer nicht authentifiziert |
| 403 | Forbidden | Zugriff nicht erlaubt |
| 404 | Not Found | Ressource nicht gefunden |
| 409 | Conflict | Konflikt mit bestehendem Datensatz |
| 500 | Internal Server Error | Unerwarteter Serverfehler |

## 4. API Endpoints

Die Endpunkte werden nach den funktionalen Bereichen der Anwendung gruppiert.

### 4.1 Authentication

Verwaltet die Anmeldung und den Authentifizierungsstatus.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/login` | Benutzer anmelden |
| POST | `/api/auth/logout` | Benutzer abmelden |
| GET | `/api/auth/me` | Aktuellen Authentifizierungsstatus abrufen |

Die Anwendung besitzt keine öffentliche Registrierung.

Die konkrete Authentifizierungsmethode wird während der technischen Implementierungsplanung festgelegt.

### 4.2 Dashboard

Stellt die für das Dashboard benötigten Informationen bereit.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/dashboard` | Aktuelle Dashboard-Daten abrufen |

Der Dashboard-Endpunkt liefert eine Zusammenfassung der wichtigsten Informationen:

- Aktuelle Messung.
- Aktueller BMI.
- KFA-Fortschritt.
- Gewichtsfortschritt.
- Nächster Milestone.
- Tägliche Ziele des aktuellen Tages.

Die Daten werden aus den vorhandenen Anwendungsdaten zusammengestellt.

Die Berechnung der Fortschrittsanzeigen erfolgt anhand der festgelegten Challenge-Konfiguration.

### 4.3 Measurements

Verwaltet sämtliche Körpermessungen.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/measurements` | Alle Messungen abrufen |
| GET | `/api/measurements/{id}` | Einzelne Messung abrufen |
| POST | `/api/measurements` | Neue Messung erstellen |
| PUT | `/api/measurements/{id}` | Messung aktualisieren |
| DELETE | `/api/measurements/{id}` | Messung löschen |

#### Query Parameters

Der GET-Endpunkt unterstützt optionale Filter:

| Parameter | Description | Example |
|---|---|---|
| from | Startdatum | `2026-11-01` |
| to | Enddatum | `2027-01-31` |

Beispiel:

```http
GET /api/measurements?from=2026-11-01&to=2027-01-31
```

Ohne Filter werden sämtliche Messungen chronologisch zurückgegeben.

#### Example Request – Create Measurement

```json
{
  "date": "2026-11-01",
  "weight": 110.0,
  "bodyFat": 36.0,
  "waist": 118.0,
  "chest": 112.0,
  "biceps": 38.0,
  "hips": 115.0,
  "thigh": 65.0
}
```

#### Example Response

```json
{
  "id": 1,
  "date": "2026-11-01",
  "weight": 110.0,
  "bodyFat": 36.0,
  "bmi": 36.3,
  "waist": 118.0,
  "chest": 112.0,
  "biceps": 38.0,
  "hips": 115.0,
  "thigh": 65.0
}
```

Der BMI wird vom Backend anhand der hinterlegten Körpergröße berechnet und in der Antwort mitgeliefert.

### 4.4 Daily Goals

Verwaltet die täglichen Ziele.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/daily-goals` | Alle Daily Goals abrufen |
| GET | `/api/daily-goals/{date}` | Daily Goals eines bestimmten Tages abrufen |
| PUT | `/api/daily-goals/{date}` | Daily Goals eines Tages erstellen oder aktualisieren |

#### Example Request

```http
PUT /api/daily-goals/2026-11-01
```

```json
{
  "strengthTraining": true,
  "nutrition": true,
  "cardio": false
}
```

#### Example Response

```json
{
  "id": 1,
  "date": "2026-11-01",
  "strengthTraining": true,
  "nutrition": true,
  "cardio": false
}
```

Der PUT-Endpunkt arbeitet nach dem Upsert-Prinzip:

- Existiert noch kein Datensatz für das Datum, wird ein neuer erstellt.
- Existiert bereits ein Datensatz, wird dieser aktualisiert.

Dadurch können die täglichen Ziele mehrfach geändert werden, ohne doppelte Datensätze zu erzeugen.

Existiert für ein Datum kein Datensatz, gibt die API bei einem GET eine entsprechende leere beziehungsweise nicht vorhandene Tagesinformation zurück.

### 4.5 Milestones

Stellt die vordefinierten Gewichtsmilestones und deren Erreichungsstatus bereit.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/milestones` | Alle Milestones abrufen |
| GET | `/api/milestones/{key}` | Einzelnen Milestone abrufen |

Die Milestone-Definitionen sind zunächst fest im Backend hinterlegt.

Die API liefert unter anderem:

- Milestone-Kennung.
- Bezeichnung.
- Zielgewicht.
- Beschreibung.
- Geschätztes Erreichungsdatum.
- Erreichungsstatus.
- Erreichungsdatum, falls bereits abgeschlossen.

Die Erkennung eines erreichten Milestones basiert auf mindestens drei beliebigen Messungen, bei denen das Zielgewicht erreicht oder unterschritten wurde.

Die dauerhafte Speicherung des Erreichungsstatus erfolgt über die MilestoneCompletion-Entität.

Es gibt keinen direkten Endpunkt zum manuellen Abhaken eines Milestones.

### 4.6 Progress Photos

Verwaltet die Fortschrittsfotos.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/measurements/{measurementId}/photos` | Fotos einer Messung abrufen |
| POST | `/api/measurements/{measurementId}/photos` | Foto hochladen |
| DELETE | `/api/photos/{id}` | Foto löschen |
| GET | `/api/photos/{id}/file` | Bilddatei abrufen |

#### Photo Upload

Der Upload erfolgt über `multipart/form-data`.

Übermittelte Informationen:

| Field | Description |
|---|---|
| file | Bilddatei |
| photoType | Perspektive des Fotos |

Beispiel für Photo Types:

```text
FaceFront
FaceSide
BodyFront
BodySide
```

Die Bilddatei wird im Cloud Object Storage gespeichert.

Die dazugehörigen Metadaten werden in PostgreSQL hinterlegt.

#### Photo Response

```json
{
  "id": 1,
  "measurementId": 1,
  "photoType": "BodyFront",
  "storageKey": "measurements/1/body-front.jpg"
}
```

Die tatsächliche Bilddatei wird ausschließlich über einen geschützten Zugriff bereitgestellt.

### 4.7 User Profile

Verwaltet die persönlichen Grundeinstellungen.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/profile` | Persönliches Profil abrufen |
| PUT | `/api/profile` | Persönliche Einstellungen aktualisieren |

#### Example Response

```json
{
  "id": 1,
  "height": 174.0
}
```

Die Körpergröße wird unter anderem für die BMI-Berechnung benötigt.

## 5. Request & Response Structure

### 5.1 Request Structure

Alle JSON-Anfragen verwenden einheitliche Eigenschaftsnamen in camelCase.

Beispiel:

```json
{
  "date": "2026-11-01",
  "weight": 110.0,
  "bodyFat": 36.0
}
```

### 5.2 Response Structure

Erfolgreiche GET- und POST-Anfragen liefern die angeforderten beziehungsweise erstellten Daten zurück.

Die API verwendet keine zusätzliche verschachtelte Standardstruktur wie `data`, `result` oder `payload`.

Die Antworten enthalten direkt das jeweilige Objekt oder eine Liste von Objekten.

### 5.3 Error Responses

Fehler werden in einem einheitlichen Format zurückgegeben.

Für Version 1.0 wird das standardisierte ASP.NET-Core-Format `ProblemDetails` verwendet.

Beispiel:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110",
  "title": "Validation Error",
  "status": 400,
  "detail": "The measurement contains invalid values."
}
```

Bei Validierungsfehlern können zusätzliche Informationen zu den betroffenen Feldern zurückgegeben werden.

Fehlermeldungen dürfen keine sensiblen internen Informationen enthalten.

## 6. Validation Rules

Alle eingehenden Daten müssen serverseitig validiert werden.

Die wichtigsten Regeln:

### Measurements

- Gewicht muss größer als 0 sein.
- KFA muss innerhalb eines gültigen Wertebereichs liegen.
- Messdatum muss gültig sein.
- Optionale Körpermaße dürfen nicht negativ sein.
- Pflichtfelder müssen vorhanden sein.

### Daily Goals

- Das Datum muss gültig sein.
- Alle drei Ziele müssen Boolean-Werte enthalten.
- Pro Datum darf nur ein Datensatz existieren.

### Progress Photos

- Nur unterstützte Bildformate sind erlaubt.
- Die Dateigröße muss begrenzt sein.
- Die Fotoart muss einem der vier definierten Werte entsprechen.
- Die zugehörige Messung muss existieren.
- Pro Messung darf jede Perspektive nur einmal vorhanden sein.

### User Profile

- Die Körpergröße muss größer als 0 sein.
- Die Eingabe muss innerhalb eines sinnvollen Wertebereichs liegen.

## 7. Authentication & Authorization

Alle fachlichen API-Endpunkte sind geschützt.

Ausnahmen sind ausschließlich die Endpunkte, die für die Anmeldung benötigt werden.

Nach erfolgreicher Authentifizierung kann der Benutzer auf seine persönlichen Daten zugreifen.

Die konkrete Übertragung und Speicherung der Authentifizierungsinformationen wird im Rahmen der Backend-Implementierung festgelegt.

## 8. API Documentation & Testing

Die API wird mit Swagger beziehungsweise OpenAPI dokumentiert.

Dadurch können Entwickler:

- Vorhandene Endpunkte einsehen.
- HTTP-Methoden überprüfen.
- Parameter und Datenmodelle nachvollziehen.
- Beispielanfragen ausführen.
- API-Antworten untersuchen.
- Fehler während der Entwicklung analysieren.

Swagger dient während der Entwicklung als zentrale Oberfläche zum Testen der REST API.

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

Folgende Funktionen sind nicht Bestandteil der ersten API-Version:

- Öffentliche Registrierung.
- Mehrere Benutzerkonten.
- Rollen- und Rechteverwaltung.
- Externe API-Integrationen.
- Smartwatch-Schnittstellen.
- KI-gestützte Analysen.
- Automatische Fotoanalyse.
- Vollständige Offline-Synchronisierung.
- Echtzeitkommunikation über WebSockets.

## 11. Definition of Done

Die API Reference gilt als abgeschlossen, wenn:

- Alle benötigten API-Bereiche definiert sind.
- Alle vorgesehenen Endpunkte dokumentiert sind.
- HTTP-Methoden festgelegt sind.
- Request- und Response-Formate beschrieben sind.
- Die wichtigsten Statuscodes definiert sind.
- Validierungsregeln dokumentiert sind.
- Authentifizierung und Autorisierung berücksichtigt sind.
- Der Datei-Upload und -Abruf berücksichtigt sind.
- Die API-Dokumentation mit Swagger/OpenAPI vorgesehen ist.
- Die API-Struktur mit dem Data Model übereinstimmt.

**Status: API Reference – Entwurf zur Abstimmung.**