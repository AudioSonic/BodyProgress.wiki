# 04 – Data Model

## 1. Overview

Das Data Model beschreibt die Struktur der Daten, die Body Progress dauerhaft speichern und verarbeiten muss.

Die Anwendung verwendet PostgreSQL als relationale Datenbank. Entity Framework Core übernimmt die Abbildung zwischen den C#-Objekten und den Datenbanktabellen.

Das Datenmodell soll möglichst einfach gehalten werden. Es werden nur Entitäten angelegt, die für die Funktionalität der Anwendung tatsächlich benötigt werden.

### Data Model Principles

| Prinzip | Beschreibung |
|---|---|
| Simplicity | Möglichst wenige und verständliche Entitäten |
| Data Integrity | Konsistente und nachvollziehbare Daten |
| Relationships | Klare Beziehungen zwischen zusammengehörigen Daten |
| Persistence | Dauerhafte Speicherung aller relevanten Informationen |
| Maintainability | Einfach erweiterbare Datenstruktur |

## 2. Entity Overview

Für Version 1.0 sind folgende Hauptentitäten vorgesehen:

| Entity | Beschreibung |
|---|---|
| UserProfile | Persönliche Grundeinstellungen |
| Measurement | Körpermessungen |
| DailyGoal | Tägliche Zielerfüllung |
| ProgressPhoto | Fortschrittsfotos |
| MilestoneCompletion | Dauerhaft gespeicherter Erreichungsstatus von Milestones |

Die Definitionen der Challenge und der Gewichtsmilestones werden zunächst als feste Konfiguration in der Anwendung hinterlegt.

Nicht jede Information benötigt deshalb eine eigene Datenbankentität.

## 3. Entities

### 3.1 UserProfile

Speichert die persönlichen Grundeinstellungen der Anwendung.

Da Body Progress als Single-User-Anwendung entwickelt wird, existiert zunächst nur ein persönliches Profil.

| Property | Data Type | Description |
|---|---|---|
| Id | int | Primary Key |
| Height | decimal | Körpergröße in cm |
| CreatedAt | DateTime | Erstellungsdatum |
| UpdatedAt | DateTime | Letzte Änderung |

Die Körpergröße wird für die BMI-Berechnung benötigt.

Weitere persönliche Einstellungen können bei Bedarf ergänzt werden.

Die Authentifizierungsinformationen werden getrennt von diesem fachlichen Profil behandelt.

### 3.2 Measurement

Speichert die regelmäßig erfassten Körpermessungen.

Eine Messung bildet den körperlichen Zustand zu einem bestimmten Zeitpunkt ab.

| Property | Data Type | Description |
|---|---|---|
| Id | int | Primary Key |
| Date | DateOnly | Messdatum |
| Weight | decimal | Körpergewicht in kg |
| BodyFat | decimal | Körperfettanteil in % |
| Waist | decimal? | Bauchumfang in cm |
| Chest | decimal? | Brustumfang in cm |
| Biceps | decimal? | Bizepsumfang in cm |
| Hips | decimal? | Hüftumfang in cm |
| Thigh | decimal? | Oberschenkelumfang in cm |
| CreatedAt | DateTime | Erstellungsdatum |
| UpdatedAt | DateTime | Letzte Änderung |

**Besonderheiten:**

- Gewicht und KFA sind Pflichtfelder.
- Körpermaße können optional erfasst werden.
- Jede Messung besitzt ein eigenes Datum.
- Mehrere Messungen sind auch innerhalb einer Woche möglich.
- Bestehende Messungen können bearbeitet und gelöscht werden.

Der BMI wird nicht als eigenständiger Datenbankwert gespeichert.

Er wird anhand des aktuellen Messgewichts und der hinterlegten Körpergröße berechnet.

Formel:

BMI = Gewicht (kg) / Körpergröße (m)²

Da die Körpergröße als feste persönliche Einstellung behandelt wird, kann der BMI auch für historische Messungen jederzeit erneut berechnet werden.

### 3.3 DailyGoal

Speichert die tägliche Erfüllung der drei festgelegten Ziele.

| Property | Data Type | Description |
|---|---|---|
| Id | int | Primary Key |
| Date | DateOnly | Zugehöriger Tag |
| StrengthTraining | bool | Kraftsport durchgeführt |
| Nutrition | bool | Kalorienziel eingehalten |
| Cardio | bool | Cardio durchgeführt |
| CreatedAt | DateTime | Erstellungsdatum |
| UpdatedAt | DateTime | Letzte Änderung |

**Besonderheiten:**

- Pro Kalendertag existiert maximal ein Datensatz.
- Die drei Ziele werden unabhängig voneinander gespeichert.
- Der Status kann jederzeit geändert werden.
- Änderungen werden dauerhaft gespeichert.

Ein Datensatz wird erst erstellt, wenn mindestens ein Tagesziel dokumentiert wird.

Existiert für einen vergangenen Tag kein Datensatz, gilt dieser als nicht bewertet und wird in der Jahresübersicht neutral dargestellt.

Die Statusfarbe wird aus den drei Boolean-Werten abgeleitet:

| Bedingung | Status |
|---|---|
| 3 Ziele erfüllt | Grün |
| 1–2 Ziele erfüllt | Gelb |
| 0 Ziele erfüllt | Rot |
| Kein Datensatz | Neutral |
| Zukunft | Grau |

Der Status wird nicht separat in der Datenbank gespeichert, da er jederzeit aus den vorhandenen Informationen berechnet werden kann.

### 3.4 ProgressPhoto

Speichert die Informationen zu den hochgeladenen Fortschrittsfotos.

Die eigentlichen Bilddateien werden außerhalb der PostgreSQL-Datenbank im Cloud Object Storage abgelegt.

| Property | Data Type | Description |
|---|---|---|
| Id | int | Primary Key |
| MeasurementId | int | Foreign Key zur Measurement-Entität |
| PhotoType | string / Enum | Art der Aufnahme |
| StorageKey | string | Referenz auf die gespeicherte Bilddatei |
| CreatedAt | DateTime | Erstellungsdatum |

#### Photo Types

Für die Eigenschaft PhotoType werden vier feste Werte verwendet:

| Value | Description |
|---|---|
| FaceFront | Gesicht frontal |
| FaceSide | Gesicht seitlich |
| BodyFront | Ganzkörper frontal |
| BodySide | Ganzkörper seitlich |

**Besonderheiten:**

- Fotos sind optional.
- Jede Aufnahme gehört zu genau einer Messung.
- Pro Messung können maximal vier Fotos gespeichert werden.
- Jede Perspektive kann höchstens einmal pro Messung vorhanden sein.
- Fotos werden anhand ihrer zugehörigen Messung chronologisch dargestellt.
- Die tatsächlichen Bilddateien werden nicht direkt in PostgreSQL gespeichert.

Die StorageKey-Eigenschaft enthält eine eindeutige Referenz auf die jeweilige Datei im Cloud-Speicher.

Der Zugriff auf die Dateien muss geschützt erfolgen.

### 3.5 MilestoneCompletion

Speichert den dauerhaften Erreichungsstatus eines Gewichtsmilestones.

Die eigentlichen Milestone-Definitionen werden zunächst fest im Code hinterlegt.

Eine separate Datenbanktabelle für sämtliche Milestone-Definitionen ist deshalb nicht notwendig.

| Property | Data Type | Description |
|---|---|---|
| Id | int | Primary Key |
| MilestoneKey | string | Eindeutige Kennung des Milestones |
| CompletedAt | DateTime | Zeitpunkt der erstmaligen Erreichung |

**Besonderheiten:**

- Milestones werden anhand vordefinierter Gewichtswerte definiert.
- Die Erkennung basiert auf drei beliebigen Messungen, bei denen das Zielgewicht erreicht oder unterschritten wurde.
- Sobald ein Milestone erreicht wurde, wird sein Status dauerhaft gespeichert.
- Ein bereits erreichter Milestone bleibt auch dann erreicht, wenn spätere Änderungen an Messungen erfolgen.

Die MilestoneCompletion-Entität speichert ausschließlich den Erreichungsstatus, nicht die eigentliche Definition des Milestones.

## 4. Entity Relationships

Die Beziehungen zwischen den Entitäten sind bewusst einfach gehalten.

### Relationship Overview

| Relationship | Type | Description |
|---|---|---|
| UserProfile → Measurement | 1:N | Ein Profil besitzt mehrere Messungen |
| Measurement → ProgressPhoto | 1:N | Eine Messung kann mehrere Fotos besitzen |

DailyGoal ist über das Datum einem Kalendertag zugeordnet.

MilestoneCompletion speichert den Status eines vordefinierten Milestones.

### Entity Relationship Diagram

```mermaid
erDiagram
    UserProfile ||--o{ Measurement : has
    Measurement ||--o{ ProgressPhoto : contains

    UserProfile {
        int Id PK
        decimal Height
        datetime CreatedAt
        datetime UpdatedAt
    }

    Measurement {
        int Id PK
        date Date
        decimal Weight
        decimal BodyFat
        decimal Waist
        decimal Chest
        decimal Biceps
        decimal Hips
        decimal Thigh
    }

    DailyGoal {
        int Id PK
        date Date
        boolean StrengthTraining
        boolean Nutrition
        boolean Cardio
    }

    ProgressPhoto {
        int Id PK
        int MeasurementId FK
        string PhotoType
        string StorageKey
    }

    MilestoneCompletion {
        int Id PK
        string MilestoneKey
        datetime CompletedAt
    }
```

## 5. Data Types & Conventions

Für die Datenbank und das Backend gelten folgende grundlegende Konventionen:

### Primary Keys

Alle Hauptentitäten verwenden einen eindeutigen Primary Key.

Für Version 1.0 werden einfache Integer-IDs verwendet.

### Foreign Keys

Zusammengehörige Datensätze werden über Foreign Keys miteinander verbunden.

Beispielsweise verweist eine ProgressPhoto über MeasurementId auf die zugehörige Messung.

### Decimal Values

Körpermessungen werden als Decimal gespeichert, um unnötige Rundungsfehler bei numerischen Werten zu vermeiden.

### Dates

Für reine Kalendertage wie Messdatum und Datum täglicher Ziele wird DateOnly verwendet.

Zeitpunkte wie CreatedAt und UpdatedAt werden als DateTime gespeichert und serverseitig einheitlich in UTC verwaltet.

### Nullable Properties

Optionale Werte werden entsprechend als nullable Properties definiert.

Beispielsweise können Körpermaße bei einer Messung fehlen, ohne dass die gesamte Messung ungültig wird.

## 6. Data Integrity & Validation

Die Datenbank und das Backend müssen grundlegende Datenintegrität sicherstellen.

### Measurement

- Gewicht muss größer als 0 sein.
- KFA muss innerhalb eines gültigen Wertebereichs liegen.
- Körpermaße dürfen keine negativen Werte enthalten.
- Messdatum muss gültig sein.
- Gewicht und KFA dürfen nicht fehlen.

### DailyGoal

- Pro Datum darf nur ein Datensatz existieren.
- Die drei Zielwerte müssen Boolean-Werte sein.
- Änderungen an einem bestehenden Datensatz dürfen keine Duplikate erzeugen.

### ProgressPhoto

- Jede Aufnahme muss einer existierenden Messung zugeordnet sein.
- Es dürfen ausschließlich die vier definierten Fotoarten verwendet werden.
- Pro Messung darf jede Fotoart höchstens einmal vorkommen.
- Die gespeicherte Datei muss über eine gültige Speicherreferenz erreichbar sein.

### MilestoneCompletion

- Jeder MilestoneKey muss eindeutig sein.
- Ein Milestone kann nur einmal als erreicht gespeichert werden.
- Der Erreichungszeitpunkt wird dauerhaft dokumentiert.

## 7. Static Configuration

Nicht alle Informationen müssen in der Datenbank gespeichert werden.

Folgende Werte werden für Version 1.0 zunächst fest im Code definiert:

| Configuration | Value |
|---|---|
| Challenge Start | 01.11.2026 |
| Challenge End | 31.10.2027 |
| KFA Target | Unter 20 % |
| Target Weight | 86 kg |
| Measurement Frequency | Weekly |
| Milestones | Vordefinierte Gewichtsetappen |
| Daily Goals | Kraftsport, Ernährung, Cardio |

Die Challenge-Konfiguration wird nicht durch den Benutzer verändert.

Die Milestone-Definitionen enthalten unter anderem:

- Eindeutige Kennung.
- Bezeichnung.
- Zielgewicht.
- Beschreibung.
- Ungefähres Erreichungsdatum.

Der tatsächliche Erreichungsstatus wird separat über MilestoneCompletion gespeichert.

## 8. Data Persistence Strategy

Alle strukturierten Anwendungsdaten werden zentral in PostgreSQL gespeichert.

Fortschrittsfotos werden im Cloud Object Storage abgelegt.

Die Datenbank enthält die entsprechenden Referenzen zu den gespeicherten Bilddateien.

Das Backend ist für sämtliche Lese- und Schreibzugriffe verantwortlich.

Das Frontend kommuniziert ausschließlich über die REST API mit dem Backend.

Dadurch bleiben sämtliche Daten unabhängig vom verwendeten Endgerät verfügbar.

## 9. Out of Scope – Data Model Version 1.0

Folgende Datenstrukturen sind nicht Bestandteil der ersten Version:

- Mehrere Benutzerprofile.
- Trainingspläne und Trainingseinheiten.
- Ernährungstagebücher.
- Lebensmittel und Rezepte.
- Kalorienhistorie.
- Smartwatch-Daten.
- Automatisch analysierte Fotodaten.
- KI-generierte Empfehlungen.
- Komplexe Aktivitäts- und Gesundheitsdaten.

Diese Bereiche können bei Bedarf in späteren Versionen ergänzt werden.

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

- Alle benötigten Entitäten definiert sind.
- Alle Attribute und Datentypen dokumentiert sind.
- Die Beziehungen zwischen den Entitäten festgelegt sind.
- Primary Keys und Foreign Keys definiert sind.
- Optionale und verpflichtende Eigenschaften festgelegt sind.
- Die Regeln zur Datenintegrität dokumentiert sind.
- Die Speicherung von Fotos berücksichtigt wurde.
- Die Challenge-Konfiguration von persistenten Daten abgegrenzt ist.
- Das Entity Relationship Diagram vollständig ist.

**Status: Data Model – Entwurf zur Abstimmung.**