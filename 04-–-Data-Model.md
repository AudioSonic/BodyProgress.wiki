# 04 – Data Model

## 1. Overview

Body Progress verwendet PostgreSQL als relationale Datenbank. Entity Framework Core übernimmt die Abbildung zwischen C#-Objekten und Datenbanktabellen.

Das Datenmodell soll möglichst einfach bleiben und nur tatsächlich benötigte Entitäten enthalten.

## 2. Entity Overview

Für Version 1.0 sind fünf Hauptentitäten vorgesehen:

| Entity | Beschreibung |
|---|---|
| UserProfile | Persönliche Grundeinstellungen |
| Measurement | Körpermessungen |
| DailyGoal | Tägliche Zielerfüllung |
| ProgressPhoto | Fortschrittsfotos |
| MilestoneCompletion | Dauerhafter Erreichungsstatus von Milestones |

Challenge-Einstellungen und Milestone-Definitionen werden zunächst fest im Code hinterlegt.

## 3. Entities

### 3.1 UserProfile

Speichert die persönlichen Grundeinstellungen. Es existiert zunächst nur ein Profil.

| Property | Data Type | Description |
|---|---|---|
| Id | int | Primary Key |
| Height | decimal | Körpergröße in cm |
| CreatedAt | DateTime | Erstellungsdatum |
| UpdatedAt | DateTime | Letzte Änderung |

Die Körpergröße wird zur BMI-Berechnung benötigt. Authentifizierungsinformationen werden getrennt behandelt.

### 3.2 Measurement

Speichert die regelmäßig erfassten Körpermessungen.

| Property | Data Type | Description |
|---|---|---|
| Id | int | Primary Key |
| Date | DateOnly | Messdatum |
| Weight | decimal | Gewicht in kg |
| BodyFat | decimal | KFA in % |
| Waist | decimal? | Bauchumfang in cm |
| Chest | decimal? | Brustumfang in cm |
| Biceps | decimal? | Bizepsumfang in cm |
| Hips | decimal? | Hüftumfang in cm |
| Thigh | decimal? | Oberschenkelumfang in cm |
| CreatedAt | DateTime | Erstellungsdatum |
| UpdatedAt | DateTime | Letzte Änderung |

**Regeln:**
- Gewicht und KFA sind Pflichtfelder.
- Körperumfänge sind optional.
- Mehrere Messungen pro Woche sind erlaubt.
- Messungen können bearbeitet und gelöscht werden.

Der BMI wird nicht gespeichert, sondern dynamisch anhand des Messgewichts und der hinterlegten Körpergröße berechnet:

\[
BMI = \frac{Gewicht\ (kg)}{Körpergröße\ (m)^2}
\]

### 3.3 DailyGoal

Speichert die tägliche Erfüllung der drei Ziele.

| Property | Data Type | Description |
|---|---|---|
| Id | int | Primary Key |
| Date | DateOnly | Zugehöriger Tag |
| StrengthTraining | bool | Kraftsport |
| Nutrition | bool | Kalorienziel eingehalten |
| Cardio | bool | Cardio |
| CreatedAt | DateTime | Erstellungsdatum |
| UpdatedAt | DateTime | Letzte Änderung |

**Regeln:**
- Maximal ein Datensatz pro Kalendertag.
- Die drei Ziele werden unabhängig voneinander gespeichert.
- Änderungen sind jederzeit möglich.
- Ein Datensatz wird erst erstellt, wenn mindestens ein Ziel dokumentiert wird.
- Tage ohne Datensatz bleiben neutral.

Der Tagesstatus wird aus den drei Boolean-Werten abgeleitet:

| Bedingung | Status |
|---|---|
| 3 Ziele erfüllt | Grün |
| 1–2 Ziele erfüllt | Gelb |
| 0 Ziele erfüllt | Rot |
| Kein Datensatz | Neutral |
| Zukunft | Grau |

Der Status selbst wird nicht in der Datenbank gespeichert.

### 3.4 ProgressPhoto

Speichert die Metadaten zu den Fortschrittsfotos. Die Bilddateien liegen im privaten Cloud Object Storage.

| Property | Data Type | Description |
|---|---|---|
| Id | int | Primary Key |
| MeasurementId | int | Foreign Key zur Messung |
| PhotoType | Enum | Art der Aufnahme |
| StorageKey | string | Speicherreferenz |
| CreatedAt | DateTime | Erstellungsdatum |

**Photo Types:**

| Value | Description |
|---|---|
| FaceFront | Gesicht frontal |
| FaceSide | Gesicht seitlich |
| BodyFront | Ganzkörper frontal |
| BodySide | Ganzkörper seitlich |

**Regeln:**
- Fotos sind optional.
- Jedes Foto gehört zu genau einer Messung.
- Pro Messung ist jede Perspektive höchstens einmal erlaubt.
- Maximal vier Fotos pro Messung.
- Der Zugriff auf gespeicherte Dateien muss geschützt sein.

### 3.5 MilestoneCompletion

Speichert den dauerhaften Erreichungsstatus eines Gewichtsmilestones.

| Property | Data Type | Description |
|---|---|---|
| Id | int | Primary Key |
| MilestoneKey | string | Eindeutige Kennung |
| CompletedAt | DateTime | Zeitpunkt der erstmaligen Erreichung |

Die eigentlichen Milestone-Definitionen werden fest im Code hinterlegt.

**Regeln:**
- Die Erkennung basiert auf drei beliebigen Messungen, bei denen das jeweilige Zielgewicht erreicht oder unterschritten wurde.
- Jeder Milestone kann nur einmal als erreicht gespeichert werden.
- Ein erreichter Milestone bleibt dauerhaft abgeschlossen, auch wenn spätere Messungen geändert oder gelöscht werden.

## 4. Entity Relationships

Die Beziehungen sind bewusst einfach gehalten:

| Relationship | Type | Description |
|---|---|---|
| UserProfile → Measurement | 1:N | Ein Profil besitzt mehrere Messungen |
| Measurement → ProgressPhoto | 1:N | Eine Messung besitzt mehrere Fotos |

DailyGoal wird über das Datum einem Kalendertag zugeordnet. MilestoneCompletion speichert den Status eines vordefinierten Milestones.

## 5. Data Types & Conventions

- **Primary Keys:** Integer-IDs.
- **Foreign Keys:** Verknüpfung zusammengehöriger Datensätze.
- **Decimal:** Für numerische Körpermessungen.
- **DateOnly:** Für reine Kalendertage wie Messdatum und Tagesziele.
- **DateTime:** Für Zeitpunkte wie CreatedAt und UpdatedAt, serverseitig in UTC.
- **Nullable Properties:** Für optionale Messwerte.

## 6. Data Integrity & Validation

Das Backend und die Datenbank müssen folgende Regeln sicherstellen:

**Measurement**
- Gewicht muss größer als 0 sein.
- KFA muss innerhalb eines gültigen Wertebereichs liegen.
- Körpermaße dürfen keine negativen Werte enthalten.
- Gewicht und KFA sind Pflichtfelder.

**DailyGoal**
- Pro Datum darf nur ein Datensatz existieren.
- Zielwerte sind Boolean-Werte.
- Änderungen dürfen keine Duplikate erzeugen.

**ProgressPhoto**
- Jede Aufnahme muss einer existierenden Messung zugeordnet sein.
- Nur die vier definierten Fotoarten sind erlaubt.
- Jede Fotoart darf pro Messung nur einmal vorkommen.

**MilestoneCompletion**
- Jeder MilestoneKey muss eindeutig sein.
- Ein Milestone kann nur einmal als erreicht gespeichert werden.
- Der Erreichungszeitpunkt bleibt dauerhaft erhalten.

## 7. Static Configuration

Folgende Werte werden für Version 1.0 fest im Code definiert:

| Configuration | Value |
|---|---|
| Challenge Start | 01.11.2026 |
| Challenge End | 31.10.2027 |
| KFA Target | Unter 20 % |
| Target Weight | 86 kg |
| Measurement Frequency | Weekly |
| Milestones | Vordefinierte Gewichtsetappen |
| Daily Goals | Kraftsport, Ernährung, Cardio |

Die Challenge-Konfiguration ist nicht durch den Benutzer veränderbar.

Milestone-Definitionen enthalten eine eindeutige Kennung, Bezeichnung, Zielgewicht, Beschreibung und ein ungefähres Erreichungsdatum. Der tatsächliche Erreichungsstatus wird separat gespeichert.

## 8. Data Persistence Strategy

- Strukturierte Daten werden zentral in PostgreSQL gespeichert.
- Fotos werden im Cloud Object Storage abgelegt.
- Die Datenbank speichert die zugehörigen Bildreferenzen.
- Sämtliche Lese- und Schreibzugriffe erfolgen über das Backend.
- Das Frontend kommuniziert ausschließlich über die REST API.

Alle Daten sind dadurch geräteübergreifend verfügbar.

## 9. Out of Scope – Version 1.0

- Mehrere Benutzerprofile
- Trainingspläne und Trainingseinheiten
- Ernährungstagebücher
- Lebensmittel und Rezepte
- Kalorienhistorie
- Smartwatch-Daten
- Automatische Fotoanalyse
- KI-generierte Empfehlungen
- Komplexe Aktivitäts- und Gesundheitsdaten

## 10. Data Model Decisions Summary

| Bereich | Entscheidung |
|---|---|
| Database | PostgreSQL |
| ORM | Entity Framework Core |
| Primary Keys | Integer |
| User Management | Single User |
| Measurements | Eigene Entität |
| Daily Goals | Eigene Entität |
| Progress Photos | Eigene Entität |
| Milestones | Statische Definitionen |
| Milestone Status | Separate Persistenz |
| BMI | Dynamisch berechnet |
| Challenge Settings | Statische Konfiguration |
| Image Storage | Cloud Object Storage |
| Dates | DateOnly / DateTime UTC |
| Optional Measurements | Nullable Properties |

## 11. Definition of Done

Das Datenmodell gilt als abgeschlossen, wenn:

- Alle benötigten Entitäten und Attribute definiert sind.
- Datentypen und Beziehungen festgelegt sind.
- Pflichtfelder und optionale Eigenschaften dokumentiert sind.
- Primary Keys und Foreign Keys definiert sind.
- Datenintegrität und Validierungsregeln feststehen.
- Die Fotospeicherung berücksichtigt ist.
- Statische Konfiguration von persistenten Daten abgegrenzt ist.
- Das Entity Relationship Diagram vollständig ist.

**Status: Data Model – Entwurf zur Abstimmung.**